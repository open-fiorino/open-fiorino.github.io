# Backup and updates

> How to make a copy of your data, check it, update the app and go back when something goes wrong.

Tried on version 0.2.0, 2026-12-30. Page: https://open-fiorino.github.io/en/guides/backup-and-updates

## In short

The app copies its database by itself every day and before an update, but onto the same disk. So set up a second copy somewhere else with `openfiorino backup`, and check once that it can be read. `openfiorino restore` brings it back.

## What you need

- The app running and a terminal open in its folder, where `compose.yml` is
- Linux, macOS or a WSL terminal on Windows. Restoring as written here does not work in PowerShell
- Another disk or device, best an encrypted one

## Step by step

### What the app does by itself

| When                                               | How many stay |
| -------------------------------------------------- | ------------- |
| Every day                                          | the last 14   |
| Before an update changes the shape of the database | the last 3    |

This command lists them:

```
docker compose exec app openfiorino backups
```

> **These copies lie on the same disk as the database.** When the disk fails, they are lost with it. `docker compose down -v` deletes them too.

Change the number of daily copies in `.env` with `BACKUPS_KEPT`. Zero turns them off.

### Make a copy to a file

1. Prepare a folder for copies beside the folder of the app.

   ```
   mkdir -p ../copies
   ```

2. Make the copy. The app may keep running.

   ```
   docker compose exec -T app openfiorino backup > ../copies/openfiorino-$(date +%F).dump
   ```

   At the end you see "The copy is complete."

3. Move the copy to another disk or device. On the same disk it would be lost together with it.

> **The copy holds all your finances and is not encrypted.** Keep it where no stranger will look, and do not send it by e-mail.

### Save what the copy does not hold

1. The files `.env` and `compose.yml`. The first holds the database password, address, port and keys. The most important is `OPENFIORINO_SECRET_KEY`. Without it, keys of Enable Banking and passwords of the mailbox and PDF files have to be given again. Keep `.env` apart from the copies, for example in a password manager.

2. The files you uploaded from banks and brokers. The app keeps what it read from them, but not the files themselves.

3. The app itself. On a new computer it is installed again.

### Let the copy go elsewhere by itself

1. Open the schedule with `crontab -e` and add one line. Instead of `/path/to/the/app` put your folder, and instead of `../copies` best of all a folder on another disk.

   ```
   0 3 * * * cd /path/to/the/app && docker compose exec -T app openfiorino backup > ../copies/night.part && mv ../copies/night.part ../copies/openfiorino-$(date +\%F).dump && find ../copies -name 'openfiorino-*.dump' -mtime +30 -delete
   ```

   The copy is made at 3 at night, and those older than 30 days go away. It gets its name only when it is whole, so a failed one never replaces a good one.

2. The next day check that the file is there and does not have 0 bytes.

   ```
   ls -lh ../copies
   ```

### Check a copy without touching your data

1. Load it into a separate trial app. Every command must have `-p copy-trial`. Without it the command would work on your real data. Instead of the date put the date of your copy.

   ```
   docker compose -p copy-trial run --rm -T app openfiorino restore --yes < ../copies/openfiorino-2026-12-28.dump
   ```

2. Start it on another port.

   ```
   OPENFIORINO_PORT=4401 MAIL_CHECK_MINUTES=0 docker compose -p copy-trial up -d
   ```

3. Open `http://127.0.0.1:4401` on the same computer and sign in as usual. Type exactly this address: at `localhost` it would sign you out of the real app.

4. At the end remove the trial app together with its data. **Before you press Enter, check that `-p copy-trial` is there**, as this command deletes a database.

   ```
   docker compose -p copy-trial down -v
   ```

### Restore a copy

> **A restore replaces everything that is in the app now.** Data added after the copy was made is lost. If the app still works, first make a copy of the current data.

1. Stop the app. The database keeps running.

   ```
   docker compose stop app
   ```

2. Load the copy.

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../copies/openfiorino-2026-12-28.dump
   ```

   A wrong or cut file changes nothing. You can also restore a copy the app made by itself. Type its name from the list of `openfiorino backups`:

   ```
   docker compose run --rm app openfiorino restore NAME --yes
   ```

3. Start the app. Everyone has to sign in again, and one-time links stop working.

   ```
   docker compose start app
   ```

4. If you use an AI agent, look through its keys in the app. Those revoked after the copy was made work again, so revoke them once more.

### Move the data to another computer

1. Install the app on the new computer but do not start it. Move `.env`. If the address you open the app at changes, correct `PUBLIC_URL` in it, as one-time links begin with it. [Passkeys](https://open-fiorino.github.io/en/guides/signing-in.md) work only at the old address, so whoever uses them should set a password first.

2. Load the copy. The database starts by itself.

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../copies/openfiorino-2026-12-28.dump
   ```

3. Start the app and check the data. Only then turn off the old one.

   ```
   docker compose up -d
   ```

### Update the ready image

1. Check which version you have and write its number down. Then see on the [list of releases](https://github.com/the-attic-lab/open-fiorino/releases) what is new. A line with "To do:" means that the update needs a step from you.

   ```
   docker compose exec app openfiorino version
   ```

2. Make a copy of the database. This is your way back.

   ```
   mkdir -p ../copies && docker compose exec -T app openfiorino backup > ../copies/before-update.dump
   ```

3. Download the new version and start it. The database adapts by itself, and if its shape changes, the app first makes a copy of its own.

   ```
   docker compose pull && docker compose up -d
   ```

   Does `.env` have a line `OPENFIORINO_VERSION`? Then first put the new number there, or remove the line to follow the newest version.

4. Check that `app` says `healthy` and that the number is the new one. Sign in and compare accounts and amounts.

   ```
   docker compose ps && docker compose exec app openfiorino version
   ```

An installation that fetched prices from Yahoo Finance before a source could be chosen still does so. Set another one in the [first setup](https://open-fiorino.github.io/en/guides/first-setup.md).

### Go back to the earlier version

An older version does not start on a newer database, so the copy comes back with it. **Data added after the update is lost.**

1. In the file `.env` put the number you wrote down before the update. If the line is not there, add it.

   ```
   OPENFIORINO_VERSION=EARLIER_NUMBER
   ```

2. Stop the app and download that version.

   ```
   docker compose stop app && docker compose pull app
   ```

3. Restore the copy from before the update.

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../copies/before-update.dump
   ```

4. Start it and check the version.

   ```
   docker compose up -d && docker compose exec app openfiorino version
   ```

To follow the newest version again, remove the line `OPENFIORINO_VERSION`.

Did `openfiorino backups` show no copy "before update" from the day of the update? Then the update did not change the database: skip step 3 and you lose nothing.

Do you not have this copy? The app made a copy of its own, marked "before update". Find it with `openfiorino backups` and [restore it by name](#restore-a-copy).

### Change from the code to the ready image

This is for an installation built from the code. The database and the copies stay in place, as both ways use the same names. The image must not be older than your code.

1. In the folder with the code make a copy of the database and stop the app. **Without `-v`, as that deletes the database.**

   ```
   mkdir -p ../copies && docker compose exec -T app openfiorino backup > ../copies/before-image.dump
   ```

   ```
   docker compose down
   ```

2. Beside it make a new folder and download the file `compose.yml` into it.

   ```
   mkdir ../openfiorino-image && cd ../openfiorino-image && curl -fsSLO https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml
   ```

3. Copy the file `.env` from the folder with the code, as the database password is there. If there is none, skip this step.

   ```
   cp ../openfiorino/.env .
   ```

4. Start it.

   ```
   docker compose up -d
   ```

5. Sign in and check the data. Only then delete the folder with the code.

Does the app not start, and `docker compose logs app` says "The database is from a newer version of the app"? Your code is newer than the image. Nothing was touched: run `docker compose down` and start the app again in the folder with the code.

### Update an app built from the code

1. Write down which version you have and make a copy.

   ```
   mkdir -p ../copies && git log -1 --format=%h > ../copies/version.txt
   ```

   ```
   docker compose exec -T app openfiorino backup > ../copies/before-update.dump
   ```

2. Download the new code, build it and start it.

   ```
   git pull && docker compose up -d --build
   ```

3. To go back, stop the app, return to the version you wrote down, restore the copy and start it again.

   ```
   docker compose stop app && git checkout $(cat ../copies/version.txt) && docker compose build app
   ```

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../copies/before-update.dump
   ```

   ```
   docker compose up -d
   ```

4. When a corrected version is out, run `git switch main` and start the update from the beginning.

## How to know it works

After a restore the command prints "Restored" and the number of accounts, and after signing in you see the data of the day of the copy. Try it once on a separate copy of the app before you need it.

## When something goes wrong

- **"The app is running" or "Something is connected to the database"** The app is still running. Stop it with `docker compose stop app` and restore again.
- **"The copy is from a newer version of the app"** The copy comes from a newer version than the one that runs. Update the app first.
- **"The copy was not restored. The database is as it was."** The file is wrong or cut short. Nothing has changed, so try another copy.
- **"The database is from a newer version of the app" in `docker compose logs app`** An older version met a newer database, so the app refused to start and touched nothing. Go back to the new version or restore a copy from before the update.
- **After an update the app does not start and `docker compose logs app` says "the copy before the update failed"** The copy failed, most often for lack of room, so the app changed nothing in the database. Make room and run `docker compose up -d`.
- **The file of the copy has 0 bytes** The copy failed, usually because the database was not running. Start the app with `docker compose up -d` and make the copy again.
- **You have an older copy `backup.sql` made by `pg_dump`** It fits only an empty database. In a new installation start the database alone with `docker compose up -d --wait db`, load the file with `docker compose exec -T db psql -U openfiorino openfiorino < backup.sql`, then start the rest with `docker compose up -d`.

## Instructions for an agent

```text
Task: Make a copy of the data of OpenFiorino, check that it can be read, then update the ready image to the newest version.

The whole guide: https://open-fiorino.github.io/en/guides/backup-and-updates.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- You are in the folder of the app, where `compose.yml` is
- `docker compose ps` shows healthy beside app and db
- You read the new versions at https://github.com/the-attic-lab/open-fiorino/releases. If a line there begins with "To do:", tell the person before you go on
- `grep OPENFIORINO_VERSION .env` shows nothing. If it shows a number, the app stays at that version: ask which one to put there
- `compose.yml` has the line `image: ghcr.io/the-attic-lab/openfiorino`. If it has `build: .`, the app is built from the code and is updated with `git pull && docker compose up -d --build`

Commands:
mkdir -p ../copies
docker compose exec -T app openfiorino version | tee ../copies/version.txt
docker compose exec -T app openfiorino backups   # copies the app made by itself
docker compose exec -T app openfiorino backup > ../copies/new.part && mv ../copies/new.part ../copies/before-update.dump
ls -l ../copies/before-update.dump
# a trial on a separate database; -p copy-trial is in every command
docker compose -p copy-trial run --rm -T app openfiorino restore --yes < ../copies/before-update.dump
docker compose -p copy-trial down -v
# the update
docker compose pull
docker compose up -d
docker compose ps
docker compose exec -T app openfiorino version
# going back when something does not agree and the person says yes:
#   docker compose stop app, then in .env the line OPENFIORINO_VERSION= with the number from ../copies/version.txt
#   docker compose pull app
#   docker compose run --rm -T app openfiorino restore --yes < ../copies/before-update.dump
#   docker compose up -d

How to know it worked:
- The copy ends with "The copy is complete." and the file does not have 0 bytes
- The trial prints "Restored" and the same number of accounts as `docker compose exec -T app openfiorino accounts`
- After the update `docker compose ps` shows healthy beside app and db, and `openfiorino version` the newest number from the list of releases

Ask the person before:
- you start the update when the trial of the copy failed
- you restore a copy into the real database, as it replaces everything there
- you delete old copies or add anything to the schedule

Limits:
- Do not run `down -v` without `-p copy-trial`, as it deletes the real database and the copies the app made by itself
- Do not send the copy off this device. It holds all the finances of the household and is not encrypted
```
