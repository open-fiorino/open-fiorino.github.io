# What you need to run OpenFiorino

> A computer or a NAS server with Docker, about 2 GB of memory while it installs and about 100 MB in everyday use.

Tried on version 0.1.0, 2026-12-28. Page: https://open-fiorino.github.io/en/guides/requirements

## In short

A computer or a NAS server with Docker is enough. Everyday use takes about 100 MB of memory. It needs the most, about 2 GB, for a moment during installation and updates, because the app is built on your machine.

## What you need

- A device that is on when you want to look at your finances
- Docker with Docker Compose version 2 or newer
- A browser on a computer or a phone. There is no app in the stores and you do not need one

## In numbers and in everyday use

### How much of what

| What      | Everyday use                                                  | Installing and updating           |
| --------- | ------------------------------------------------------------- | --------------------------------- |
| Memory    | about 70 MB for the app and 20-40 MB for the database         | about 2 GB. It fails with 1 GB    |
| Disk      | images: 376 MB for the app and 433 MB for the database        | more for a moment                 |
| Internet  | exchange rates and indexes; share prices if you pick a source | yes, to download parts of the app |
| Processor | any, tried on Linux with x86-64                               | the same                          |

Uploading a very large file takes up to 512 MB more for a few seconds. We have not tried macOS, Windows or ARM processors yet.

### What using it looks like

1. You [install the app](https://open-fiorino.github.io/en/guides/installation.md) once and create an account.

2. You open it in a browser, like any page. On a phone, at home and away, it works [through Tailscale](https://open-fiorino.github.io/en/guides/access-from-a-phone.md).

3. Transactions come every day from a [connected bank](https://open-fiorino.github.io/en/guides/first-setup.md) (recommended), or you upload a statement in **Import**. Broker history is uploaded from a file. Operations it already has are skipped.

4. You look into your [envelopes](https://open-fiorino.github.io/en/guides/envelopes.md), portfolio or loan. A [copy of the data](https://open-fiorino.github.io/en/guides/backup-and-updates.md) is made every day by itself; you set up a second one, on another disk, once.

## How to know it works

The command `docker compose version` prints version 2 or newer, and the disk and memory have as much room as in the table.

## When something goes wrong

- **The NAS server has only 1 GB of memory** That is enough for everyday use, but building will stop half way. Build the image on another computer with the same kind of processor and move it, as in the [installation guide](https://open-fiorino.github.io/en/guides/installation.md).
- **You do not know whether your NAS supports Docker** Look in its app store for a package called Docker or Container Manager. The app does not run without it.

## Instructions for an agent

```text
Task: Check whether OpenFiorino can run on this computer and say what is missing.

The whole guide: https://open-fiorino.github.io/en/guides/requirements.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- A terminal on the device where the app is going to run

Commands:
docker --version
docker compose version
docker info --format '{{.MemTotal}} bytes of memory, {{.Architecture}}'
df -h .

How to know it worked:
- Docker Compose is version 2 or newer
- Docker has at least 2 GB of memory for building the app
- The disk has a few GB free

Ask the person before:
- you install or update Docker
- you delete anything to make room

Limits:
- Do not run `docker system prune`, as it may delete someone else's data
```
