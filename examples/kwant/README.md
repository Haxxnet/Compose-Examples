# References

- https://kwant.si
- https://github.com/alexsergivan/kwant
- https://kwant.si/docs/install

# Notes

kwant is an open-source (AGPL-3.0), self-hosted team of AI bots in one Rust binary. Bots hand work to each other, run on a schedule and ask before risky actions. It works with your own AI accounts or a local model.

kwant runs as the user with UID `10001`. Ensure proper permissions on the Docker data bind mount volume before the first start:

````
sudo mkdir -p /mnt/docker-volumes/kwnt
sudo chown -R 10001:10001 /mnt/docker-volumes/kwnt
````

The web UI listens on `127.0.0.1:8799`. Put a TLS reverse proxy in front of it and set `KWNT_ALLOWED_ORIGINS` to your HTTPS address.

Sign in with a one-time link (works once, for 15 minutes):

````
docker compose exec kwnt kwnt signin-link
````
