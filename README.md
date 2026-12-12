# MASHHADIX Test — Signed Releases

**A World of Cinema · عالم من السينما**

This repository is the public release and update channel for **MASHHADIX Test**, an experimental, independently maintained desktop build based on the open-source Harbor project.

> **Independent and unofficial.** MASHHADIX is not the official Harbor application or the official Stremio application. It is not affiliated with, endorsed by, sponsored by, or supported by HarborCommunity, Stremio, or their respective owners.

## Release and legal status

**No MASHHADIX Test application release has been published in this repository.** There is currently no official download here.

A future release will not be published until the release package has been checked for applicable software licenses, required copyright notices and attributions, and any corresponding source code, build information, or relinking materials required by the licenses of included components. The release notes and accompanying notices must identify the components and versions actually included in that build.

This page is a project and release-channel notice. It is **not** a legal opinion, a complete end-user license agreement, a privacy policy, or a warranty that every third-party component has been cleared for distribution.

## What this repository contains

This is a **release-only repository**. It is intended to host MASHHADIX Test release artifacts and update metadata. It is not the source-code repository.

A future release may include:

| Artifact | Purpose |
| --- | --- |
| Installer or platform package | Installs the corresponding MASHHADIX Test build. |
| Matching `.sig` file | Tauri updater signature used to verify the update artifact. |
| `latest.json` | Update manifest containing release version, notes, download URLs, and signatures. |
| Version-specific notices and source links | Identify included third-party components, applicable license texts, attribution, and source/relink materials where required. |

The exact artifact names and supported platforms may vary by release. Use only the files attached to a release explicitly marked **MASHHADIX Test**.

## Downloading MASHHADIX Test

1. Open the [Releases page](../../releases).
2. Choose a release explicitly marked **MASHHADIX Test**.
3. Review its release notes and accompanying license notices.
4. Download and run the installer or package provided with that release.

If the Releases page contains no release entries, there is currently no public build available from this repository. Do not treat an unofficial copy hosted elsewhere as an authorized MASHHADIX release.

## Updates and signature verification

- The Test edition is configured to use this repository as its Tauri updater channel.
- The Test application embeds a public key used by the Tauri updater to verify signed update artifacts.
- A missing or invalid updater signature should cause the update to be rejected.
- A Tauri updater signature is **not** a Windows Authenticode code-signing certificate. It does not mean that Windows will show a verified publisher name or that SmartScreen warnings will never appear.
- The update process will not be described as operational until a signed release has been published and the update has been successfully tested from an installed Test build.

**Never share or upload private signing keys.** Only public release artifacts, signatures, manifests, and other non-secret release information belong in this repository. No maintainer should ask users to provide passwords, access tokens, API keys, or private signing keys.

## Test and Stable are separate channels

This repository is reserved for **MASHHADIX Test**.

MASHHADIX Stable is a planned, separate edition. It is not published or configured through this repository. Before a Stable release is offered, it is intended to have its own application identity, signing key, updater endpoint, and release channel. Test builds must not consume Stable releases, and Stable builds must not consume Test releases.

## Relationship to Harbor and Stremio

MASHHADIX is an independent modification based on the open-source [Harbor project](https://github.com/HarborCommunity/Harbor). The Harbor source-code license and notices must be preserved as required by their terms. The license for the Harbor source code does not, by itself, grant permission to use every third-party name, logo, artwork, database, or other asset that may be associated with Harbor or another service.

MASHHADIX is designed to work with the Stremio ecosystem and its add-on protocol. References to Stremio identify compatibility or interoperability only; they do not indicate approval, sponsorship, partnership, or affiliation. Stremio's names, logos, website materials, application interface, and other protected assets remain subject to their owners' rights and applicable terms. See the [Stremio Terms and Conditions](https://www.stremio.com/tos).

This repository does not publish official Harbor or Stremio releases and does not replace either project's update channel. Changes from upstream Harbor are reviewed and selected for MASHHADIX separately; this repository is not an automatic mirror of upstream releases.

## Software licenses and third-party components

The Harbor source project is distributed under the [MIT License](https://github.com/HarborCommunity/Harbor/blob/beta-branch/LICENSE). The MIT license requires preservation of its copyright and permission notices in copies or substantial portions of the software.

MASHHADIX may also contain or link to third-party libraries, binaries, fonts, media tools, and other components. **Those components do not automatically become MIT-licensed.** Each component remains subject to its own license and notices. Some licenses may impose additional conditions when binaries are distributed, including source-code availability, written offers, notices, or materials needed to relink a program.

For that reason:
- Do not assume that the whole installer is covered by one MIT license.
- Do not remove, replace, or misattribute upstream copyright notices.
- Do not assume that a link to an upstream repository alone satisfies every source-distribution obligation.
- Check the version-specific notices and source materials supplied with each release.

The exact component versions, binary provenance, license compatibility, and corresponding-source materials must be confirmed for the actual release build. This README does not claim that this verification is already complete.

## Media, add-ons, and third-party services

MASHHADIX is software; it is not a license or authorization to access, copy, stream, download, store, or redistribute any particular film, episode, music recording, live channel, subtitle, artwork, or other material.

The application may interoperate with third-party add-ons, metadata providers, streaming sources, debrid services, identity providers, and other external services. Those services are independent of MASHHADIX and may have their own terms, privacy policies, geographic restrictions, and rights requirements. Their presence or technical compatibility does not mean that MASHHADIX endorses them or that a particular item of content is authorized.

Users must ensure that their access and use of content comply with applicable copyright laws, the rights of the relevant owners, and the terms of the services they choose. A user-responsibility statement does not remove the maintainer's own legal obligations or authorize the distribution of infringing content.

## Privacy and personal data

**This repository does not currently provide a complete product privacy policy.** This README does not claim that all data stays on the device, that the application has no telemetry, or that no personal data is transmitted.

Before a public application release, the data flows of the exact build must be reviewed, including account functions, diagnostics and crash reports, update checks, analytics or telemetry if any, OAuth flows, third-party integrations, and any community or project-operated services. A separate privacy notice must accurately identify the responsible controller where applicable, the data collected, purposes and legal bases, required and optional data, recipients and processors, international transfers, retention and deletion, security measures, and how users can exercise their rights.

Do not rely on this page as a privacy notice for the application or for third-party services.

## Trademarks and attribution

Harbor, Stremio, and all other third-party names, logos, product marks, artwork, and assets belong to their respective owners. They are mentioned only to identify upstream software, interoperability, or third-party services. No ownership, endorsement, sponsorship, or license to use third-party branding is claimed by MASHHADIX.

The MASHHADIX name and visual identity identify this independent project. This page does not represent that the name has been registered as a trademark or cleared in every jurisdiction.

## Warranty and liability notice

MASHHADIX Test is an experimental, independently maintained build. It is provided on an **"as is"** and **"as available"** basis to the extent permitted by applicable law. No promise is made that the application will be uninterrupted, error-free, compatible with every third-party service, or suitable for a particular purpose.

Nothing on this page excludes or limits any right, remedy, obligation, or liability that cannot lawfully be excluded or limited. Any end-user license or additional terms supplied with a release must be read together with the applicable open-source and third-party licenses; those terms cannot take away rights that the applicable law makes mandatory.

## Reporting an issue

For an issue specific to a MASHHADIX Test release, use this repository's [Issues page](../../issues) and include the application version, operating system, and steps to reproduce. Do not post passwords, API keys, access tokens, private signing keys, personal data, or private account information in an issue.
