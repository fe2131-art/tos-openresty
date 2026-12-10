# openresty for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for openresty 1.31.9.1-2-bookworm-fat,
packaged unmodified from the official upstream Docker image.
Official site: https://openresty.org/
Help / documentation: https://github.com/openresty/openresty
Publisher: fe2131-art

## Package contents

The submitted package (`openresty-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `openresty-fe2131art.lang`, `openresty-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the BSD-2-Clause licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no data to third-party APIs and no analytics or telemetry; reverse-proxy or Lua connections happen only if the administrator configures them in nginx.conf. Root-start exemption: the nginx master process must start as root to bind port 80, read the configuration and open the log files, and the wrapper seeds the TOS data folder on first start; worker processes run as the unprivileged www-data user.

## Licence

Upstream licence: BSD-2-Clause
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no data to third-party APIs and no analytics or telemetry; reverse-proxy or Lua connections happen only if the administrator configures them in nginx.conf.
