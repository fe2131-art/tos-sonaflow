# sonaflow for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for sonaflow 1.0.82,
packaged unmodified from the official upstream Docker image.
Official site: https://sonaflow.org
Help / documentation: https://github.com/SonaFlow-org/sonaflow
Source repository: https://github.com/fe2131-art/tos-sonaflow
Publisher: fe2131-art

## Package contents

The submitted package is released as `sonaflow_x86_64.tar.gz` and
`sonaflow_aarch64.tar.gz` (attached to this repository's Releases) and
submitted to the portal as `sonaflow-fe2131art_1.0.82_x86_64.tar.gz`
and `sonaflow-fe2131art_1.0.82_aarch64.tar.gz`; it contains exactly
four files at the root:
`config.ini`, `sonaflow-fe2131art.lang`, `sonaflow-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-sonaflow#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-sonaflow (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry, no update check and no analytics. The free edition works without any key; Pro is an optional add-on, and without a key it never contacts the license service. If you enter a Pro key it contacts license.paidtowallet.com about once a week (daily after expiry), sending the key, device ID, version and hostname; email is used only for activation and Pro pack download. On-demand AI features download a model only when enabled in Lab. It runs as a non-root user (1000:1000). The admin password is generated on first start and stored in the data folder; there is no default password. Plain HTTP, trusted LAN only.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry, no update check and no analytics. The free edition works without any key; Pro is an optional add-on, and without a key it never contacts the license service. If you enter a Pro key it contacts license.paidtowallet.com about once a week (daily after expiry), sending the key, device ID, version and hostname; email is used only for activation and Pro pack download. On-demand AI features download a model only when enabled in Lab. It runs as a non-root user (1000:1000). The admin password is generated on first start and stored in the data folder; there is no default password. Plain HTTP, trusted LAN only.
