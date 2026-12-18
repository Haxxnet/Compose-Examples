# References

- https://github.com/openathleteorg/openathlete
- https://docs.openathlete.org/docs/getting-started/self-hosting

# Notes

Fill in the three secrets in `.env` before the first start (`openssl rand -hex 32` for each) and set `APP_URL` to the address users open in their browser.

Then open the web interface and create your account. The first account is a regular one; there is no default admin.

Email, device connections (Garmin, COROS, Suunto, Polar, Strava) and AI features are optional and configured with additional environment variables, see the self-hosting guide.
