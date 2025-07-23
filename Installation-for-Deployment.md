UMIL requires Docker Engine with Compose V2. Make sure the remote server has both installed.

To begin, SSH into the appropriate server:

* For the staging server, run: `ssh ddmal.stage.VIM`

* For the production server, run: `ssh ddmal.prod.VIM`

### Initial Server Setup

After cloning the repository, create a local `.env` file. You can do this by copying or renaming the `.env.sample` file:

```bash
cp .env.sample .env
```

Update the `.env` file by uncommenting and setting the required environment variables:

* `POSTGRES_USER` – the PostgreSQL username
* `POSTGRES_PASSWORD` – a strong password for the database (ensure this is secure)
* `DJANGO_SECRET_KEY` – a secure secret key for your Django application

Also, ensure the following:

* `DEVELOPMENT` is set to `false`
* `HOST_NAME` is set to the domain name where the UMIL instance will be hosted (e.g., `umil.linkedmusic.ca` or `umil.staging.linkedmusic.ca`)

Then run the following commands to build and start the containers:

```bash
docker compose build
docker compose up -d
```

### Subsequent Runs

If the server has already been set up, SSH into the server and run:

```bash
cd /virtual_instrument_museum/
```

To run Docker-related commands, you may need admin access.