# flaresolverr for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for flaresolverr v3.5.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/FlareSolverr/FlareSolverr
Help / documentation: https://github.com/FlareSolverr/FlareSolverr
Source repository: https://github.com/fe2131-art/tos-flaresolverr
Publisher: fe2131-art

## Package contents

The submitted package (`flaresolverr-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `flaresolverr-fe2131art.lang`, `flaresolverr-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-flaresolverr#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-flaresolverr (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no update checks. The app only contacts URLs the caller specifies in POST /v1 requests; that is its function. Chromium itself may contact Google or browser-vendor services in the background; FlareSolverr does not configure or disable that. The bundled chromedriver is already in the image, so no driver download happens at runtime. The Prometheus exporter stays disabled, so only port 8191 is published. It runs as the stock non-root flaresolverr user. There is no authentication and no default password. Keep it on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no update checks. The app only contacts URLs the caller specifies in POST /v1 requests; that is its function. Chromium itself may contact Google or browser-vendor services in the background; FlareSolverr does not configure or disable that. The bundled chromedriver is already in the image, so no driver download happens at runtime. The Prometheus exporter stays disabled, so only port 8191 is published. It runs as the stock non-root flaresolverr user. There is no authentication and no default password. Keep it on a trusted LAN only and never expose it to the internet.
