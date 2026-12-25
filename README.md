# layerling for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for layerling 1.211.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/henmedia/layerling
Help / documentation: https://github.com/henmedia/layerling
Source repository: https://github.com/fe2131-art/tos-layerling
Publisher: fe2131-art

## Package contents

The submitted package (`layerling-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `layerling-fe2131art.lang`, `layerling-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-layerling#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-layerling (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the server sends no telemetry and makes no external calls. When the start page is shown, the browser fetches release news from raw.githubusercontent.com and an update check from api.github.com (plain GETs, no personal data sent, GitHub, US); these cannot be turned off at runtime. It runs as a non-root user (1000:1000). There is no login: anyone who can reach it can read, write and delete shared designs, so keep it on a trusted LAN only. The web UI is plain HTTP (no TLS), so never expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the server sends no telemetry and makes no external calls. When the start page is shown, the browser fetches release news from raw.githubusercontent.com and an update check from api.github.com (plain GETs, no personal data sent, GitHub, US); these cannot be turned off at runtime. It runs as a non-root user (1000:1000). There is no login: anyone who can reach it can read, write and delete shared designs, so keep it on a trusted LAN only. The web UI is plain HTTP (no TLS), so never expose it directly to the internet.
