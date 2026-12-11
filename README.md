# Harbor Custom Test: Downloads and Updates

This repository hosts downloads and signed software updates for **Harbor Custom Test**, an independent, customized build of a desktop client based on the open-source Harbor project.

> **Unofficial build.** Harbor Custom Test is not the official Harbor application. It is not affiliated with, endorsed by, or supported by HarborCommunity, Stremio, or any other third party.

## Current status

**No release is available yet.** There is nothing to download at this time. When the first release is published, it will appear under the [Releases](../../releases) section of this repository.

## What this repository contains

This repository holds release files only. It does not contain source code. Each future release is expected to include the following files:

| File | Purpose |
| --- | --- |
| `Harbor-Custom-Test_<version>_x64-setup.exe` | The Windows (64-bit) installer. |
| `Harbor-Custom-Test_<version>_x64-setup.exe.sig` | The Tauri updater signature for the installer. The app uses it to check that an update was produced by the holder of the signing key and was not altered. |
| `latest.json` | The update manifest. Harbor Custom Test reads it to learn whether a newer version exists, and where to download it. |
| `SHA256SUMS.txt` | SHA-256 checksums of the release files, so you can check that a download is complete and unmodified. |

## How to download

1. Open the [Releases](../../releases) page of this repository.
2. Download the installer (`...-setup.exe`) from the release you want.
3. Optionally, compare the file's SHA-256 checksum with the value in `SHA256SUMS.txt`. In PowerShell:

   ```powershell
   Get-FileHash .\Harbor-Custom-Test_<version>_x64-setup.exe -Algorithm SHA256
   ```

The checksum file is published next to the installer, so it detects damaged or incomplete downloads. It does not, by itself, prove who published the files. The `.sig` signature is checked by the app during an update.

## Security

- **Download only from this repository's Releases page.** Do not use copies from other websites, forums, file-sharing links, or messages.
- **Updates are verified.** When Harbor Custom Test downloads an update, it checks the update's signature against a public key built into the app. An update that fails this check is rejected.
- **Windows code signing.** The installer is signed with a Tauri updater key. That is separate from a Windows Authenticode certificate. Do not assume the installer carries an Authenticode certificate. Windows may show a SmartScreen or "unknown publisher" warning when you run it.
- **Never share secrets.** Nobody involved with this project will ask you for your passwords, API keys, tokens, or private signing keys. If someone does, do not send them.

## Licensing and trademarks

- Harbor Custom Test is an **independent build**. It is not the official Harbor project.
- It is based on the open-source [Harbor](https://github.com/HarborCommunity/Harbor) project, whose MIT license notice is respected and retained.
- The build also includes third-party libraries, components, and assets. Each of these is covered by **its own license**, which may differ from the MIT license. Not every bundled component shares the same license. Consult each component's own license terms.
- Harbor, Stremio, and any other names, logos, or trademarks mentioned here belong to their respective owners. They are used only to describe what this build is based on or works with. No claim of official status or endorsement is made.

## Important notices

- This is an unofficial, independently maintained build provided **"as is"**, without any warranty of any kind, express or implied.
- Use it at your own risk. The maintainer is not responsible for loss of data, loss of access to any service, or any other damage arising from its use.
- The app may connect to third-party services that you configure, such as metadata, rating, or streaming-related providers. Those services have their own terms and privacy policies, which are outside the control of this project.
- You are responsible for making sure that your use of the app and of any content you access complies with the laws and the terms of service that apply to you.
- This repository is not a support channel for the official Harbor project. Please do not report problems with this build to the official project.
