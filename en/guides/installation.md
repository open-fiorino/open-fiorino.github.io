# How to install OpenFiorino

> Installing with Docker on a computer or a NAS server, from an empty folder to the first account.

Tried on version 0.2.0, 2026-12-30. Page: https://open-fiorino.github.io/en/guides/installation

## In short

Download one small file, set a database password and start everything with `docker compose up -d`. Docker downloads the ready app by itself. Then open `http://localhost:4400` and create the first account.

## What you need

- Docker with Docker Compose 2. Details are in the [requirements](https://open-fiorino.github.io/en/guides/requirements.md)
- A terminal. On Windows, a WSL terminal

## Step by step

### Install from the ready image

1. Make a folder for the app and go into it. Run all the next commands there.

   ```
   mkdir openfiorino && cd openfiorino
   ```

2. Download the file `compose.yml` of the newest version. It tells Docker what to download and how to run it.

   ```
   curl -fsSLO https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml
   ```

3. Make the file `.env` with your own database password. Do it once, before the first start, as the database remembers the one it was made with.

   ```
   echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
   ```

4. Start it. The first time Docker downloads the app and the database, about 210 MB together.

   ```
   docker compose up -d
   ```

5. Check that it works. After a moment `app` and `db` say `healthy`.

   ```
   docker compose ps
   ```

6. Open `http://localhost:4400` on the same computer and click **Create account**. The password must have at least 12 characters.

7. Go on to the [first setup](https://open-fiorino.github.io/en/guides/first-setup.md). When a new version is out, follow the [update step by step](https://open-fiorino.github.io/en/guides/backup-and-updates.md).

The app does not update by itself. To stay at one version also when you update, add a line with its number to `.env`, for example `OPENFIORINO_VERSION=0.2.0`.

### A NAS without a terminal

1. In the Docker app of the NAS, for example Container Manager or Portainer, make a project called `openfiorino`.

2. Paste the contents of the file [compose.yml](https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml) into it.

3. Add the variable `POSTGRES_PASSWORD` with a long password of letters and digits. Add the two from the next section too, as you will open the app from other devices. If there is no place for variables, write them into a file `.env` beside `compose.yml`.

4. Start the project and open the address of the NAS with `:4400` at the end.

> We have not tried this way on a NAS yet. The settings are the same as in the terminal.

### Open it in the home network

By default the app answers only on the computer it runs on.

1. Add two lines to the file `.env`. In the second one put the address of your server.

   ```
   OPENFIORINO_BIND=0.0.0.0
   PUBLIC_URL=http://nas.local:4400
   ```

2. Load the change and open that address on another device.

   ```
   docker compose up -d
   ```

> **This connection is not encrypted.** Do this only in a home network you trust, and do not forward this port on the router. For a phone and for access from outside, [Tailscale](https://open-fiorino.github.io/en/guides/access-from-a-phone.md) is better, and then you can skip this change.

### The other way: build from the code

You need git, 2 GB of free memory and about 3 GB of disk. Choose it when you want to change something in the code.

1. Download the code and go into its folder.

   ```
   git clone https://github.com/the-attic-lab/open-fiorino openfiorino && cd openfiorino
   ```

2. Set your own database password.

   ```
   echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
   ```

3. Start it. The app is built on your computer, which may take a few minutes.

   ```
   docker compose up -d
   ```

You can [change to the ready image later](https://open-fiorino.github.io/en/guides/backup-and-updates.md), with the same data.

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
- **"not found" or "manifest unknown" while downloading** There is no version with this number. Compare `OPENFIORINO_VERSION` in the file `.env` with the [list of releases](https://github.com/the-attic-lab/open-fiorino/releases).
- **"no matching manifest"** The computer has another processor than x86-64 or ARM64. There is no ready image for it.
- **Building from the code ends with the word "Killed"** There was not enough memory. Free about 2 GB, or use the ready image, which builds nothing.
- **"password authentication failed for user" in `docker compose logs app`** The database password changed after the first start, and the database remembers the old one. Put the earlier `POSTGRES_PASSWORD` back in `.env`.
- **"permission denied" on Docker commands** Your system account has no access to Docker. Use `sudo` or add the account to the `docker` group.
- **"Creating new accounts is turned off on this server."** This is how it should be. The first account closes sign-up; invite the next people with a link on the Household screen.

## Instructions for an agent

```text
Task: Install OpenFiorino from the ready image in a new folder and get it to a working sign-in page.

The whole guide: https://open-fiorino.github.io/en/guides/installation.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- `docker compose version` works and shows version 2 or newer
- `docker volume ls | grep openfiorino` shows nothing. If it does, the app is already here: update it, as a new password would not fit its database
- Port 4400 is free and the folder `openfiorino` does not exist yet

Commands:
mkdir openfiorino && cd openfiorino
curl -fsSLO https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
chmod 600 .env
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:4400/api/health

How to know it worked:
- The last command answers {"ok":true}. Starting takes up to half a minute, so try again if it fails
- `docker compose ps` shows healthy beside app and db

Ask the person before:
- you build the app from the code instead of using the ready image
- you use another port than 4400 or another folder
- you open the app to the home network (`OPENFIORINO_BIND=0.0.0.0`)
- you use `sudo` or change permissions of Docker

Limits:
- Do not create the account for the person and do not ask for their password. Give them only the address of the page
- Do not run `docker compose down -v`, as it deletes the database and its copies
- Do not print the contents of `.env` in the conversation
```
