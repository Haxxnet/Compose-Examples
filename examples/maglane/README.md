# References

- https://maglane.io
- https://github.com/maglane-io/maglane
- https://maglane.io/docs/getting-started/installation

# Notes

1. Edit `.env` and replace the default `PROXY_ENCRYPTION_KEY` and `DB_PASSWORD` values. Keep `PROXY_ENCRYPTION_KEY` unchanged across restarts and upgrades because stored proxy credentials in PostgreSQL depend on it.
2. Start PostgreSQL and run the explicit schema migration before the first launch:

````
docker compose up -d postgres
docker compose run --rm backend --migrate-only
docker compose up -d
````

3. Open `http://localhost:5050` and register your first account (it becomes the administrator in the default local setup).
4. Ports `20000-20100` (TCP and UDP) are exposed for rotating proxy listeners (HTTP, HTTPS, SOCKS4, SOCKS5, and QUIC/HTTP/3). Keep Redis private on `maglane-internal`—by default Redis stores hot proxy credentials in plaintext for throughput (`PROXY_QUEUE_ENCRYPT_CREDENTIALS=false`).
5. When exposing Maglane behind a reverse proxy such as Traefik, uncomment the `proxy` network and Traefik labels on `frontend` and update `CORS_ALLOWED_ORIGINS` in `.env` to match your public URL.
