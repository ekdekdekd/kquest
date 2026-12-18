# KINGDOM Quest API

The API is a Rails 8.1 application backed by PostgreSQL. From this directory:

```sh
bundle install
bin/rails db:prepare
bin/rails server
```

Configure `DATABASE_URL` for the primary database. Production cache, queue, and
cable connections use that URL by default; set `CACHE_DATABASE_URL`,
`QUEUE_DATABASE_URL`, or `CABLE_DATABASE_URL` only when those roles need
dedicated databases.

Launchpad detects the Rails API and SvelteKit web app as separate services,
runs `db:prepare` before starting the API, and routes `/api/` to Rails. Set the
production `WEB_APP_URL` and Google OAuth callback URL to the configured
application domain. Provider keys and mail/assets credentials belong in
Launchpad's encrypted production environment, not in the repository.
Register the exact callback URL
`https://<application-domain>/api/v1/auth/google_oauth2/callback` as an
authorized redirect URI in the Google OAuth client.

The Vercel deployment uses Vercel Services from the repository root: its
`frontend` service builds `apps/web`, its `backend` service builds this
directory's Dockerfile, and `/api/*` is routed to Rails on the same public
origin. Configure the
production environment variables listed in the root README, including a stable
`SECRET_KEY_BASE` and `WEB_APP_URL`. Leave the Vercel project's Root Directory
unset so it uses the repository root. Vercel Services and its Container
Runtime are Beta features.

Run the API suite with:

```sh
bin/rails test
```
