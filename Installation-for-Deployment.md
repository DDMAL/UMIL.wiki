UMIL requires Docker Engine with Compose V2. Ensure that the remote server has these installed.

SSH into the server. Run `ssh ddmal.stage.VIM` for the staging server and `ssh ddmal.prod.VIM` for the production server. You should have admin privileges on both servers.

After cloning the repository, set up a local `.env` file. Copy or rename the `.env.sample` file to `.env` and update it to include uncommented environment variables for database credentials `POSTGRES_USER` and `POSTGRES_PASSWORD`. Ensure that `POSTGRES_PASSWORD` is secure. Additionally, set `DJANGO_SECRET_KEY` with a secure secret key for Django.

Ensure that the `DEVELOPMENT` variable is set to "false", and that `HOST_NAME` is set to the host name where the UMIL instance will be served (for example, "umil.linkedmusic.ca" or "umil.staging.linkedmusic.ca").
Run the following commands:

```bash
docker compose build
docker compose up -d
```