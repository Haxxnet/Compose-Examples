# References

- https://rex.debridmediamanager.com/
- https://github.com/debridmediamanager/rex
- https://notes.debridmediamanager.com/rex/

# Notes

rex is a media server that owns no files. It shows movies and shows to the Plex apps as a normal server and streams each file from its source when played: a debrid service, a Usenet provider or any web server. Nothing is downloaded first and nothing is scanned.

The optional `rex-addons` service brings public domain films from the Internet Archive about 10 minutes after the first start. Its settings page at `http://127.0.0.1:32410/` answers the Docker host only; from another computer use an SSH tunnel (`ssh -L 32410:127.0.0.1:32410 <host>`).

rex serves no Plex app until it is claimed. Claiming is at your own risk: rex is not made by Plex, so use a fresh free Plex account made for rex and share the server with your own account.

1. Signed in as that account, copy the `claim-...` token from https://www.plex.tv/claim (valid for about five minutes).
2. From a computer on your network: `curl -X POST "http://<host's LAN IP>:32400/myplex/claim?token=claim-xxxx"`
3. In app.plex.tv, as that account, share the server with your own account under Settings, Manage Library Access.

`http://<host's LAN IP>:32400/web` says whether rex is claimed. rex is source-available and free for noncommercial use; rex-addons is MIT licensed.
