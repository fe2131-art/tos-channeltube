# channeltube for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for channeltube 0.9.16,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/TheWicklowWolf/ChannelTube
Help / documentation: https://github.com/TheWicklowWolf/ChannelTube
Source repository: https://github.com/fe2131-art/tos-channeltube
Publisher: fe2131-art

## Package contents

The submitted package (`channeltube-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `channeltube-fe2131art.lang`, `channeltube-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-channeltube#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-channeltube (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: syncing fetches channel lists, thumbnails, subtitles and media from YouTube and its media servers, sending the channel links and video IDs you configure and, if you place one, your config/cookies.txt session cookies to YouTube. Downloads also query the SponsorBlock service (sponsor.ajay.app) with the video ID to remove sponsor segments. Optional Plex or Jellyfin library scans go only to the address and token you enter; both are empty by default and yt-dlp self-update is disabled. There is no telemetry or analytics. Root-start exemption: Root is used only at startup: the wrapper seeds an empty config/settings_config.json on first start and keeps it and an optional cookies.txt at mode 600, and the upstream entrypoint chowns the app folders to uid 1000, then drops privileges with su-exec; ChannelTube itself runs as 1000:1000, not root.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: syncing fetches channel lists, thumbnails, subtitles and media from YouTube and its media servers, sending the channel links and video IDs you configure and, if you place one, your config/cookies.txt session cookies to YouTube. Downloads also query the SponsorBlock service (sponsor.ajay.app) with the video ID to remove sponsor segments. Optional Plex or Jellyfin library scans go only to the address and token you enter; both are empty by default and yt-dlp self-update is disabled. There is no telemetry or analytics.
