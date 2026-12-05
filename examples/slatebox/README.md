# References

- https://github.com/Slatebox/slatebox
- https://docs.slatebox.com/installation/install-with-docker/

# Notes

One image holds the app, the live relay and MongoDB; all data lives in `/data`.

Before the first start, replace `SLATEBOX_KEY_ENCRYPTION_KEY` with `openssl rand -base64 32` and keep that value with your backups. Set `SLATEBOX_URL` to the address people will open (for example `https://slatebox.example.com` behind your reverse proxy).

After the container is up, create the first administrator with a one-time link:

````
docker exec slatebox slatebox setup-link
````

Back up with `docker exec slatebox slatebox backup > slatebox-backup.gz`.
