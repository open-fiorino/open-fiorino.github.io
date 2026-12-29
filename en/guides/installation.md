# How to install OpenFiorino

> Installing with Docker on a computer or a NAS server, from an empty folder to the first account.

Tried on version 0.1.0, 2026-12-28. Page: https://open-fiorino.github.io/en/guides/installation

## In short

Download the app, set your own database password and start everything with `docker compose up -d`. Then open `http://localhost:4400` and create the first account.

## What you need

- Docker with Docker Compose and 2 GB of free memory while it builds. Details are in the [requirements](https://open-fiorino.github.io/en/guides/requirements.md)
- Git and a terminal. On Windows, a WSL terminal

## Step by step

### Download and start

1. Download the app and go into its folder. Run all the next commands there.

   ```
   git clone https://github.com/the-attic-lab/open-fiorino openfiorino && cd openfiorino
   ```

2. Set your own database password. Do it before the first start, as the database remembers the one it was made with.

   ```
   grep -v '^POSTGRES_PASSWORD=' .env.example > .env && echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" >> .env
   ```

3. Start it. The first time the app is built, which may take a few minutes.

   ```
   docker compose up -d
   ```

4. Open `http://localhost:4400` on the same computer and click **Create account**. The password must have at least 12 characters.

5. Go on to the [first setup](https://open-fiorino.github.io/en/guides/first-setup.md).

### Open it in the home network

By default the app answers only on the computer it runs on.

1. Change two lines in the file `.env`. In the second one put the address of your server.

   ```
   OPENFIORINO_BIND=0.0.0.0
   PUBLIC_URL=http://nas.local:4400
   ```

2. Load the change and open that address on another device.

   ```
   docker compose up -d
   ```

> **This connection is not encrypted.** Do this only in a home network you trust, and do not forward this port on the router. For a phone and for access from outside, [Tailscale](https://open-fiorino.github.io/en/guides/access-from-a-phone.md) is better, and then you can skip this change.

### When the NAS has too little memory

Build an image with a version number on a stronger computer and move it. The NAS server then needs neither the code nor 2 GB of memory. There is no ready image to download yet.

1. On a computer with the same kind of processor and with Node 24, download the app and build the image. The command prints its name with the number.

   ```
   npm run image && docker save openfiorino:0.1.0 -o openfiorino.tar
   ```

2. Move `openfiorino.tar` to an empty folder on the NAS server and load it.

   ```
   docker load -i openfiorino.tar
   ```

3. In that folder save the file `compose.yml`.

   ```
   name: openfiorino
   services:
     app:
       image: openfiorino:0.1.0
       restart: unless-stopped
       depends_on:
         db:
           condition: service_healthy
       env_file: .env
       environment:
         DATABASE_URL: postgres://openfiorino:${POSTGRES_PASSWORD}@db:5432/openfiorino
       ports: ['127.0.0.1:4400:4400']
       read_only: true
       cap_drop: [ALL]
       security_opt: ['no-new-privileges:true']
       mem_limit: 800m
       volumes: ['backups:/backups']
     db:
       image: postgres:18-alpine
       restart: unless-stopped
       environment:
         POSTGRES_USER: openfiorino
         POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
         POSTGRES_DB: openfiorino
       volumes: ['db:/var/lib/postgresql']
       healthcheck:
         test: ['CMD', 'pg_isready', '-U', 'openfiorino', '-h', '127.0.0.1']
         interval: 5s
         retries: 30
   volumes:
     db:
     backups:
   ```

4. Beside it make the file `.env` and start the app.

   ```
   echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env && docker compose up -d
   ```

Here the port and access from the home network are changed in the line `ports`, not with `OPENFIORINO_PORT` and `OPENFIORINO_BIND`.

### Stop or remove it

| What you want to do               | Command                  | Data           |
| --------------------------------- | ------------------------ | -------------- |
| Stop for a while                  | `docker compose stop`    | stays          |
| Start again                       | `docker compose start`   | stays          |
| Remove the app, keep the database | `docker compose down`    | stays          |
| Remove everything                 | `docker compose down -v` | **is deleted** |

The last one also deletes the copies the app makes by itself. First save a [copy of the data](https://open-fiorino.github.io/en/guides/backup-and-updates.md) somewhere else.

## How to know it works

`docker compose ps` shows `healthy` beside `app` and `db`, and `http://localhost:4400` shows a page with the button "Create account".

## When something goes wrong

- **"port is already allocated"** Port 4400 is taken. Put another one in the file `.env`, for example `OPENFIORINO_PORT=4480`, and run `docker compose up -d` again.
- **Building ends with the word "Killed"** There was not enough memory. Free about 2 GB, or build the app on another computer, as in "When the NAS has too little memory".
- **"password authentication failed for user" in `docker compose logs app`** The database password changed after the first start, and the database remembers the old one. Put the earlier `POSTGRES_PASSWORD` back in `.env`.
- **"permission denied" on Docker commands** Your system account has no access to Docker. Use `sudo` or add the account to the `docker` group.
- **"Creating new accounts is turned off on this server."** This is how it should be. The first account closes sign-up; invite the next people with a link on the Household screen.

## Instructions for an agent

```text
Task: Install OpenFiorino in a new folder and get it to a working sign-in page.

The whole guide: https://open-fiorino.github.io/en/guides/installation.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- `docker compose version` works and shows version 2 or newer
- Docker has at least 2 GB of free memory for building
- Port 4400 is free and the folder `openfiorino` does not exist yet

Commands:
git clone https://github.com/the-attic-lab/open-fiorino openfiorino
cd openfiorino
grep -v '^POSTGRES_PASSWORD=' .env.example > .env
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" >> .env
chmod 600 .env
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:4400/api/health

How to know it worked:
- The last command answers {"ok":true}. Starting takes up to half a minute, so try again if it fails
- `docker compose ps` shows healthy beside app and db

Ask the person before:
- you use another port than 4400 or another folder
- you open the app to the home network (`OPENFIORINO_BIND=0.0.0.0`)
- you use `sudo` or change permissions of Docker

Limits:
- Do not create the account for the person and do not ask for their password. Give them only the address of the page
- Do not run `docker compose down -v`, as it deletes the database and its copies
- Do not print the contents of `.env` in the conversation
```
