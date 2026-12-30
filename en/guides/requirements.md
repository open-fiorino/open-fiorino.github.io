# What you need to run OpenFiorino

> A computer or a NAS server with Docker and about 100 MB of memory. The ready image builds nothing.

Tried on version 0.2.0, 2026-12-30. Page: https://open-fiorino.github.io/en/guides/requirements

## In short

A computer or a NAS server with Docker is enough. The app and its database take about 100 MB of memory and about 1.5 GB of disk. You need more only when you build it from the code.

## What you need

- A device that is on when you want to look at your finances
- Docker with Docker Compose version 2 or newer
- A browser on a computer or a phone. There is no app in the stores and you do not need one

## In numbers and in everyday use

### How much of what

| What            | Ready image                                                                                                       |
| --------------- | ----------------------------------------------------------------------------------------------------------------- |
| Everyday memory | about 60 MB for the app and 20-50 MB for the database                                                             |
| Download        | about 210 MB: 85 MB for the app, 125 MB for the database                                                          |
| Disk            | about 840 MB: 390 MB for the app, 450 MB for the database, plus your data. An update needs room for both versions |
| Internet        | to download it, then exchange rates, and share prices if you pick a source                                        |
| Processor       | x86-64 or ARM64                                                                                                   |

Building from the code needs 2 GB of free memory and about 3 GB of disk. Uploading a very large file takes up to 512 MB more memory for a few seconds.

> We tried this on Linux with an x86-64 processor. Not yet on ARM64, macOS or Windows.

### What using it looks like

1. You [install the app](https://open-fiorino.github.io/en/guides/installation.md) once and create an account.

2. You open it in a browser, like any page. On a phone, at home and away, it works [through Tailscale](https://open-fiorino.github.io/en/guides/access-from-a-phone.md).

3. Transactions come every day from a [connected bank](https://open-fiorino.github.io/en/guides/first-setup.md) (recommended), or you upload a statement in **Import**. Broker history is uploaded from a file. Operations it already has are skipped.

4. You look into your [envelopes](https://open-fiorino.github.io/en/guides/envelopes.md), portfolio or loan. A [copy of the data](https://open-fiorino.github.io/en/guides/backup-and-updates.md) is made every day by itself; you set up a second one, on another disk, once.

## How to know it works

The command `docker compose version` prints version 2 or newer, and the disk and memory have as much room as in the table.

## When something goes wrong

- **The NAS server has only 1 GB of memory** That is enough for the ready image. Building from the code would stop half way, so choose [installing from the image](https://open-fiorino.github.io/en/guides/installation.md).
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
- The architecture is x86_64 or aarch64, as the ready image is for these
- The disk has at least 2 GB free

Ask the person before:
- you install or update Docker
- you delete anything to make room

Limits:
- Do not run `docker system prune`, as it may delete someone else's data
```
