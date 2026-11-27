# Vasta Browser Extension — Download Convenience

> **Unofficial, third-party distribution. Not affiliated with or endorsed by Vasta or its maintainers.**

I am simply a user of [Vasta](https://github.com/ariedotme/vasta). I created this repository for my personal convenience, to download its browser extension without cloning the entire upstream repository. It is public so others can benefit from the same convenience.

## Download and install

Download the ZIP from the [latest release](../../releases/latest), optionally verify its SHA-256 checksum, and extract it into a permanent local directory. Open `edge://extensions` or `chrome://extensions`, enable Developer mode, choose **Load unpacked**, and select the directory containing `manifest.json`.

To update, replace the contents of the same directory with the new archive (remove obsolete files), then reload the extension in the browser. Do not delete the extension from the browser unless necessary. No automatic browser updates, CRX packages or store publication are provided.

## How it works

The workflow checks upstream's main branch every six hours (UTC), or on manual dispatch. It uses a shallow partial clone and sparse checkout, compares the Git tree SHA of `extensions/browser`, validates the manifest and referenced local files, and packages the unmodified extension files plus upstream licensing information. Releases identify the original manifest version and full tree SHA. Release notes record the exact source commit, changed files and permission changes relative to the previously published package. A SHA-256 checksum and source metadata accompany each ZIP.

No third-party GitHub Actions, build dependencies, custom access tokens or upstream release tracking are required. Intermediate upstream changes between checks may be skipped. Packages follow main, not a tested stable channel.

## Trust and supply-chain security

I am an additional third party between you and the upstream maintainers. As the owner of this repository, I could theoretically inject arbitrary code into the extension or modify the packaging workflow, whether intentionally or through a compromised account. A browser extension can have access to sensitive browsing information and credentials. Checksums published here only establish consistency with the published artifact, not its authenticity or safety. Automated manifest checks and permission comparisons are not security audits; malicious changes can occur without permission changes.

**Prefer controlling your own distribution:** fork this convenience repository, review its workflow, enable GitHub Actions in your fork, and manually run the workflow. Subsequent scheduled runs will use your own repository and release assets. Review upstream changes as well. You can also obtain the extension directly from the [upstream source](https://github.com/ariedotme/vasta/tree/main/extensions/browser).

## License and attribution

The extension belongs to the upstream Vasta project and its contributors. See the [upstream project](https://github.com/ariedotme/vasta), the exact source commit linked in each release, and the accompanying upstream license. This repository's automation is licensed under AGPL-3.0; see [LICENSE](LICENSE). The packages are provided without warranty or guarantees of compatibility, security or availability. Report extension bugs to upstream; packaging-specific issues belong here.
