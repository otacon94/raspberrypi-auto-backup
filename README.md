# raspberrypi-auto-backup

Nightly, encrypted, incremental backup of a Raspberry Pi to Google Drive, with [restic](https://restic.net) and [rclone](https://rclone.org).

- **Encrypted before it leaves**: Drive only ever sees unreadable data.
- **Incremental**: after the first one, only the changes are uploaded.
- **Tidy**: it keeps the last two backups (`KEEP`) and drops the older ones.
- **Tells you when it fails**: optionally, with a message on Telegram or Slack.
- **Discreet**: on Drive it only sees the files it created (`drive.file` scope), and it can skip the night while a service is in use.

Tested on Raspberry Pi OS 12 (bookworm) with restic 0.14 and rclone 1.60. You need your own access to Google: the author's is for personal use only ([privacy policy](PRIVACY.md)).

## 1. Install

```bash
git clone https://github.com/otacon94/raspberrypi-auto-backup.git
cd raspberrypi-auto-backup
sudo ./install
```

## 2. The backup password

It encrypts everything: **without it the backup cannot be opened**. Keep a copy away from the Raspberry Pi, for example in a password manager.

```bash
sudo sh -c 'umask 077; printf "Password: "; stty -echo; read -r p; stty echo; echo; printf %s "$p" > /etc/pi-auto-backup/password'
```

## 3. Access to Google

rclone's default client is shared by everybody and is often blocked (`rate_limit_exceeded`), so create your own. It is free and needs no credit card.

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com).
2. **APIs & Services → Library → Google Drive API → Enable**.
3. **Google Auth Platform**: app name, email, **External** audience. **Branding** also asks for a home page and a privacy policy: two pages of a public repository will do. Leave the logo empty.
4. **Audience → Publish app**. While the app is in testing, access expires after 7 days.
5. **Clients → Create client → Desktop app**: it gives you an ID and a secret.

A service account does not work with a Gmail account: it has no storage of its own.

Consent is given in a browser. If the Raspberry Pi has no screen, connect from your computer and bring port 53682 along:

```bash
ssh -L 53682:127.0.0.1:53682 user@raspberrypi
sudo rclone --config /etc/pi-auto-backup/rclone.conf config
```

Create a new remote: name `drive`, type `drive`, the ID and secret from step 5, scope `drive.file`. Accept the rest, and open the link it prints in your computer's browser.

## 4. Settings

In `/etc/pi-auto-backup`, readable by root only:

| File | What it holds |
|---|---|
| `config` | the settings below |
| `excludes` | paths to leave out |
| `before-backup` | optional: consistent copies of your databases, from [`examples/before-backup`](examples/before-backup) |
| `password`, `rclone.conf` | secrets: never put them in a repository |

What you can set in `config`:

| Setting | Default | What it does |
|---|---|---|
| `TARGET` | `rclone:drive:raspberrypi-backup` | **where the backup goes**: the full path from the root of your Drive, after `rclone:drive:` |
| `SOURCES` | `"/ /boot/firmware"` | what to save; other disks are left out unless you list them |
| `KEEP` | `2` | how many backups to keep |
| `UPLOAD_LIMIT` | `5000` | upload speed in KiB per second, `0` for no limit |
| `SKIP_IF_ACTIVE` | none | services that make it skip the night while they are running |
| `BEFORE` | none | program to run first, such as `/etc/pi-auto-backup/before-backup` |
| `TELEGRAM_TOKEN`, `TELEGRAM_CHAT` | none | Telegram message when a backup fails |
| `SLACK_WEBHOOK` | none | Slack message when a backup fails |

### The folder on Drive

`TARGET` holds its full path from the root of your Drive, for example `rclone:drive:RaspberryPi/raspberrypi-backup`. The folders are created for you.

With the `drive.file` scope the app cannot see folders you made yourself: if a `RaspberryPi` is already there, Drive will show a second one with the same name. Let the app create it, then move your own files into it.

To change it later, move the backup first: `sudo rclone --config /etc/pi-auto-backup/rclone.conf moveto drive:old/path drive:new/path`

### A message when it fails

Telegram, Slack or both, in `config`:

- **Telegram**: create a bot with [@BotFather](https://t.me/BotFather) and put its token in `TELEGRAM_TOKEN`. Write anything to your bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates`: the number in `chat.id` is your `TELEGRAM_CHAT`.
- **Slack**: create an [incoming webhook](https://api.slack.com/messaging/webhooks) for the channel you want and put its address in `SLACK_WEBHOOK`.

Then try it: `sudo pi-auto-backup message`

You hear from it only when a backup fails or takes too long. If the Raspberry Pi is off or offline it cannot tell you, so look at the date of the last backup now and then.

## 5. First backup

```bash
sudo pi-auto-backup init
sudo systemctl start --no-block pi-auto-backup     # the first one is the longest
journalctl -fu pi-auto-backup
sudo systemctl enable --now pi-auto-backup.timer   # then, every night at 1:15
```

`/var/lib/pi-auto-backup/last-success` is updated by every good backup: check its date to notice when something is wrong.

## A flashable image (optional)

The backup above is made of files. `pi-image` also makes a whole disk image: write it to a new disk and the Raspberry Pi starts.

```bash
sudo systemctl start --no-block pi-image     # the first one, now
journalctl -fu pi-image
sudo systemctl enable --now pi-image.timer   # then, every night at 2:30
```

It copies the running system into an image sized on the real data, not on the disk, leaving out the same paths as `excludes`. It compresses and encrypts the image with the same password, keeps it in `IMAGE_DIR` and uploads it. Only when the checksum on Drive matches, it deletes the older ones from both places, for good and not through the trash. It needs `zstd`, `openssl`, `rsync`, `dosfstools`, free space for about twice the data, and a system that starts from `PARTUUID`, as Raspberry Pi OS does.

| Setting in `config` | Default | What it does |
|---|---|---|
| `IMAGE_TARGET` | `drive:raspberrypi-image` | folder on Drive |
| `IMAGE_DIR` | `/var/lib/pi-image` | folder on the Raspberry Pi: add it to `excludes` |
| `IMAGE_KEEP` | `2` | how many images to keep |
| `IMAGE_HOOK` | none | program that gets the mounted image as `$1`, to put consistent copies of the databases in it |
| `IMAGE_UPLOAD_LIMIT` | `0` | upload speed in KiB per second, `0` for no limit |

`last-success` in `IMAGE_DIR` is updated by every good image. If images are all you want, leave `pi-auto-backup.timer` off.

While a service in `SKIP_IF_ACTIVE` is running, the image waits for up to three hours.

To use one, decrypt it, then write the `.img.zst` with Raspberry Pi Imager (**Use custom**) to a disk larger than the image:

```bash
openssl enc -d -aes-256-ctr -pbkdf2 -iter 600000 -in NAME.img.zst.enc -out NAME.img.zst   # asks for the password
```

After the first start, `sudo raspi-config --expand-rootfs` and a reboot give it the whole disk. To get a single file back, decompress the image with `zstd -d` and mount its second partition on Linux: `sudo mount -o ro,loop,offset=$((1056768 * 512)) NAME.img /mnt`

## Restore

```bash
sudo pi-auto-backup restic snapshots
sudo pi-auto-backup restic ls latest /etc
sudo pi-auto-backup restic restore latest --target /tmp/restore --include /etc/fstab
```

For a new disk: install Raspberry Pi OS, repeat steps 1 to 3 with the same password (without `init`), then restore into a folder and copy what you need. `fstab` and `cmdline.txt` hold the identifiers of the old disk: do not copy them as they are. Try a restore now and then: a backup nobody has ever read back is only a hope.

## License

[MIT](LICENSE)
