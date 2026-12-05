# References

- https://github.com/shopnex-ai/shopnex
- https://shopnex.ai

# Notes

After spawning up the docker containers, the webshop will be available on http://127.0.0.1:3000.

You can access the admin dashboard at /admin. The first visit opens a setup wizard where you create the owner account. Do this right away, as anyone who reaches a fresh install can claim it.

Set `APP_URL` to the public address of your shop (for example `https://shop.example.com`) when it runs behind a reverse proxy. The secrets are generated on first start and kept in the `/data` volume.
