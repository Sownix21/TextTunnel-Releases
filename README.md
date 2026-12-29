# TextTunnel

[فارسی](README.fa.md) · [Download the signed Android app](https://github.com/Sownix21/TextTunnel-Releases/releases/latest)

TextTunnel turns a file into encrypted text and turns that text back into the original file. For example, you can send a private photo through a service that accepts text files. The recipient needs TextTunnel, your password and any extra key you chose.

## Install

GitHub releases use a dedicated signing certificate. They cannot update a differently signed build in place. If you have an earlier build, protect your data and check that you can restore it before switching.

On Android 8.0 or later, open the latest release, expand **Assets** and download the file ending in **.apk**. The ZIP and TAR links are GitHub copies of these guides, not the app. Open the APK and follow Android's prompts. Install updates over the existing app. Do not uninstall it just to fix an update error: doing so can permanently remove access to your vault and locked files.

## Send a file

1. Open **Tunnel → Encode**. Enter a long, unique password. Keep a safe copy. There is no password reset.
2. Keep **Argon2id** and **Portable** selected for a normal transfer. Leave **Lock to this installation** off if someone else needs to open the file.
3. Choose a text style and part size, then tap **Choose a file → Encrypt file**. Keep the screen open.
4. Save or share **every part** before leaving Tunnel. Send the password through a different, trusted channel. Keep the original until the recipient checks the restored file.

## Restore a file

1. Open **Tunnel → Decode**. Enter the exact password and choose the matching extra key, if any.
2. For one file, use **One file** or paste the complete text, then tap **Decrypt and restore**. For several parts, tap **Import parts**. Import starts immediately. Select parts from one transfer in any order, up to 64 at a time. Enter the password again for each batch.
3. Save the restored file. If a check fails, confirm the password and key, then ask for complete, unchanged copies of all parts. A short preview cannot replace the original text.

## What happens to your file?

TextTunnel splits large files into manageable pieces and compresses the data. It turns your password into encryption keys using Argon2id or PBKDF2. AES-256-GCM encrypts the data, and an additional HMAC check helps detect changes. The app turns the encrypted bytes into words, sentences, JSON or Markdown. **The text style is a disguise, not a second lock.** It does not hide the fact that a message may be encoded.

The app checks each part and compares the size and digital fingerprint of the reassembled file with the original. Text can take much more space than the original file. Size targets are approximate. Leave enough free storage and avoid editing the text.

## Extra keys and privacy

- **Portable** normally requires only the password. **My key** and **Peer key** add a shared secret. If a recipient gives you their key through a secure channel, save it in **About → Trusted peers** and select **Peer key**. They select **My key** to open the file. The copy button in About copies the whole secret, not the short fingerprint.
- **Lock to this installation** is separate. Even the password and shared key cannot replace the original installation's Android Keystore key. Clearing app data, losing the device or reinstalling can prevent recovery.
- TextTunnel works offline. Temporary copies, including unencrypted data, may exist in private app storage. The vault protects locally saved copies, but is not a backup. File names, clipboard contents and anything you export may be visible to other apps or cloud providers you choose.

This repository distributes the Android app and user guides only. TextTunnel is closed source.
