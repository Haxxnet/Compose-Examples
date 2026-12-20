# References

- https://zurg.debridmediamanager.com/
- https://github.com/debridmediamanager/zurg-public
- https://notes.debridmediamanager.com/zurg/

# Notes

zurg serves a Real-Debrid library as a WebDAV folder. Before the first start, set `ZURG_TOKEN` (for example in an `.env` file next to the compose file) to your Real-Debrid API token from https://real-debrid.com/apitoken. It seeds `config.yml` on the first start; later changes go in `${DOCKER_VOLUME_STORAGE}/zurg/config/config.yml` or on the dashboard's Config page.

The optional `rclone` service mounts the library at `${DOCKER_VOLUME_STORAGE}/zurg/mount`. Mount that path into Plex, Jellyfin or Emby (with `:rslave` so a remount shows up) and add its `movies` and `shows` folders as libraries. Start the media server after the mount is up.

zurg is free, closed-source software ([license](https://github.com/debridmediamanager/zurg-public/blob/main/LICENSE)).
