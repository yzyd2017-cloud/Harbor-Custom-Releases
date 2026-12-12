# MASHHADIX Test — Signed Releases

**A World of Cinema · عالم من السينما**

This repository is the public release and update channel for **MASHHADIX Test**, the experimental edition of an independent desktop build based on the open-source Harbor project.

> **Unofficial project.** MASHHADIX is independently maintained and is not affiliated with, endorsed by, or supported by HarborCommunity, Stremio, or any other third party.

## Release status

**No MASHHADIX Test release has been published here yet.** When a release is available, it will appear on the [Releases page](../../releases).

The Test application is configured to use this repository's `latest.json` update manifest. The end-to-end update flow will be considered verified only after a signed release has been published and successfully tested from an installed Test build.

## What this repository is for

This is a **release-only repository**. It is intended to host signed application release artifacts and update metadata; it is not the source-code repository.

A published release may include:

| Artifact | Purpose |
| --- | --- |
| Application installer or platform package | Installs the corresponding MASHHADIX Test build. |
| Matching `.sig` file | Tauri updater signature used by the application to verify the update artifact. |
| `latest.json` | Update manifest containing the version, release notes, download URLs, and signatures expected by the updater. |
| Release notes | Describe the changes, fixes, and known limitations in that release. |

The exact artifact names and supported platforms may vary by release. Use the files attached to each GitHub Release rather than assuming a filename.

## Downloading MASHHADIX Test

1. Open the [Releases page](../../releases).
2. Choose a release explicitly marked **MASHHADIX Test**.
3. Download and run the installer or package provided with that release.
4. Review the release notes before installing a test build.

If the Releases page contains no release entries, there is currently no public build available from this repository.

## Updates and signature verification

- MASHHADIX Test is configured to check the update manifest hosted by this repository.
- The application uses a Tauri updater public key embedded in the Test build to verify update signatures.
- A missing or invalid signature should cause an update to be rejected.
- The Tauri updater signature is **not** the same as a Windows Authenticode code-signing certificate. Do not assume an installer has an Authenticode signature or that Windows SmartScreen warnings will never appear.
- The automatic update process must be validated with a published signed release before it is treated as operational.

**Never share or upload private signing keys.** Only the corresponding signed release artifacts and update manifest belong in this public repository. No maintainer should ask you to provide passwords, access tokens, API keys, or private signing keys.

## Test and Stable are separate channels

This repository is reserved for **MASHHADIX Test**.

The planned **MASHHADIX Stable** edition is intended to have its own application identity, signing key, update endpoint, and release channel. Stable builds must not consume Test releases, and Test builds must not consume Stable releases. Stable is not published or configured through this repository.

## Relationship to Harbor

MASHHADIX is an independent, customized build based on the open-source [Harbor project](https://github.com/HarborCommunity/Harbor). This repository does not publish official Harbor releases and does not replace Harbor's official update channel.

The source code for the custom build is maintained separately from this release-only repository. Changes from upstream Harbor are reviewed and tested before being selected for a MASHHADIX release; this repository is not an automatic mirror of Harbor releases.

## Licensing, trademarks, and warranty

- The underlying Harbor project is distributed under the MIT License. Its applicable license notice and attribution are retained in the source distribution.
- Bundled third-party libraries, components, and assets may have their own separate license terms. Those terms continue to apply.
- Harbor, Stremio, and other third-party names and trademarks belong to their respective owners. They are used only to identify the upstream project and compatible services.
- MASHHADIX is provided as an independent, unofficial build **"as is"**, without warranty of any kind, to the extent permitted by applicable law.
- You are responsible for complying with the laws and third-party terms that apply to your use of the application and any content or services accessed through it.
