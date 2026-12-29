# Access away from home: Tailscale Serve and Funnel

> How to open the app on a phone through Tailscale. Privately with Serve (recommended) or publicly with Funnel.

Tried on version 0.1.0, 2026-12-26. Page: https://open-fiorino.github.io/en/guides/access-from-a-phone

## In short

Install Tailscale on the server and the phone, and on the server run `tailscale serve --bg 4400`. Only your own devices will see the app. Funnel works too, but it shows the sign-in page to the whole internet, so keep it for exceptions.

## What you need

- [The app installed](https://open-fiorino.github.io/en/guides/installation.md) on port 4400
- A Tailscale account and the [Tailscale app](https://tailscale.com/docs/install) version 1.52 or newer on the server and on the phone
- [Two-step sign-in](https://open-fiorino.github.io/en/guides/first-setup.md) on every account with a password

## Step by step

### Serve or Funnel

| What we compare        | Serve (recommended)          | Funnel                                  |
| ---------------------- | ---------------------------- | --------------------------------------- |
| Who can open the page  | only devices in your network | **anyone on the internet**              |
| Tailscale on the phone | needed                       | not needed                              |
| When                   | every day                    | when it cannot be installed on a device |

> We have not run the Tailscale commands of this guide. They come from the official documentation of [Serve](https://tailscale.com/docs/reference/tailscale-cli/serve) and [Funnel](https://tailscale.com/docs/features/tailscale-funnel) of 25 December 2026. The settings of the app, passkeys included, were tried behind a local proxy with HTTPS.

### Prepare the app

1. Check the name of the server in the Tailscale console and change it if you need to. **Once HTTPS is on, the name of the computer and of the network goes into a [public register of certificates](https://tailscale.com/docs/how-to/set-up-https-certificates) and stays there for good.** It should hold no surname or address.

2. Put into the file `.env` the address you will open the app at. You will find yours in the Tailscale console.

   ```
   TRUST_PROXY=1
   PUBLIC_URL=https://server.your-network.ts.net
   OPENFIORINO_BIND=127.0.0.1
   ```

3. Load the changes. Thanks to the last line, the app can be reached only from this computer or through Tailscale.

   ```
   docker compose up -d
   ```

At such an address you can also turn on [passkeys](https://open-fiorino.github.io/en/guides/signing-in.md). They are tied to the name of the server, so settle it for good first.

### Privately: Tailscale Serve

1. Start sharing. It works in the background, also after the server restarts.

   ```
   tailscale serve --bg 4400
   ```

2. Check the address.

   ```
   tailscale serve status
   ```

3. On the phone turn on Tailscale and open that address. In the menu of the browser choose **Add to Home Screen**.

4. A household member needs Tailscale too. [Share with them](https://tailscale.com/docs/features/sharing) only this one server in the console. Then they sign in to their own account in the app.

5. When you no longer need it, turn it off.

   ```
   tailscale serve --https=443 off
   ```

### Publicly: Tailscale Funnel

> **Funnel shows the sign-in page to the public internet.** Anyone can open it and guess passwords. The documentation of the app advises against such access to household finances. If you can, stay with Serve.

1. Secure the app first. Every point is needed.

   - Two-step sign-in on **every** account that has a password. The columns `SIGN-IN` and `TWO-STEP` show it:

     ```
     docker compose exec app openfiorino accounts
     ```

   - A long password that you use nowhere else.
   - Sign-up closed: `.env` has `SIGNUP=first` or `SIGNUP=closed`, never `open`.
   - The newest version of the app and a fresh [copy of the data](https://open-fiorino.github.io/en/guides/backup-and-updates.md).

2. Turn on Funnel. On the same port it replaces Serve, as one port is either private or public.

   ```
   tailscale funnel --bg 4400
   ```

3. Open the address on a device without Tailscale. For the first days watch who tries to sign in.

   ```
   docker compose logs app | grep Access
   ```

4. Turn Funnel off as soon as you do not need it. Otherwise it keeps working, also after a restart.

   ```
   tailscale funnel --https=443 off
   ```

5. Make sure that nothing is public. Then you can go back to Serve.

   ```
   tailscale funnel status
   ```

## How to know it works

A phone with Wi-Fi off opens the address `https://…ts.net` and shows the sign-in page. With Serve, once Tailscale is off on the phone, the same page no longer opens.

## When something goes wrong

- **Tailscale asks you to open a link** The first time you have to turn on HTTPS or Funnel in the admin console. Open the link and confirm.
- **"Access denied" with `tailscale serve`** On Linux put `sudo` in front.
- **The Funnel address does not open** The public address may take up to 10 minutes to appear. Funnel works only on ports 443, 8443 and 10000.
- **After a few months the phone does not see the server** By default a device has to sign in to Tailscale again after 180 days. For the server you can turn this off in the admin console, under **Machines**, with **Disable Key Expiry**.
- **After a few wrong passwords nobody can sign in** Without `TRUST_PROXY=1` all devices look like one, so the mistakes of others block you too. Add this setting to `.env` and run `docker compose up -d`.

## Instructions for an agent

```text
Task: Share OpenFiorino with the person's own devices through Tailscale Serve. Turn on Funnel only when the person clearly asks for it.

The whole guide: https://open-fiorino.github.io/en/guides/access-from-a-phone.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- You are in the folder of the app and `docker compose ps` shows healthy beside app
- `tailscale version` shows 1.52 or newer and `tailscale status` works
- `tailscale serve status` is empty, or you know what already runs there
- The person knows that the name of the device and of the network goes into a public register of certificates

Commands:
# in .env, with the real address from `tailscale status --json` (field Self.DNSName):
#   TRUST_PROXY=1
#   PUBLIC_URL=https://NAME.YOUR-NETWORK.ts.net
#   OPENFIORINO_BIND=127.0.0.1
docker compose up -d
tailscale serve --bg 4400
tailscale serve status
# turning it off:
#   tailscale serve --https=443 off
# ONLY after clear consent to access from the whole internet:
#   docker compose exec -T app openfiorino accounts   # TWO-STEP has to be on for everyone with a password
#   tailscale funnel --bg 4400
#   tailscale funnel status
#   turning it off: tailscale funnel --https=443 off

How to know it worked:
- `tailscale serve status` shows an https address and a proxy to http://127.0.0.1:4400
- curl -fsS https://NAME.YOUR-NETWORK.ts.net/api/health answers {"ok":true} from another device in this network
- Without consent to Funnel, `tailscale funnel status` shows no public address

Ask the person before:
- you turn on HTTPS in the Tailscale console, as it publishes the name of the device
- you turn on Funnel. Say plainly that anyone on the internet will see the sign-in page
- you change existing Serve or Funnel settings on this device
- you change `PUBLIC_URL` when someone has a passkey (`passkey` in `openfiorino accounts`), as the old one will stop working

Limits:
- Do not run `tailscale serve reset` or `tailscale funnel reset`, as they delete other settings too
- Do not turn on Funnel when someone has a password without two-step sign-in, or `.env` has `SIGNUP=open`
- Do not open ports on the router
```
