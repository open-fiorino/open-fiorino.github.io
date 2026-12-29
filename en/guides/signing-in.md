# Signing in: password, passkey, own provider

> Three ways to sign in, how to turn them on and how to get back into an account after losing a phone or a password.

Tried on version 0.1.0, 2026-12-26. Page: https://open-fiorino.github.io/en/guides/signing-in

## In short

At first the password works, and two-step sign-in is worth adding to it. A passkey replaces both with a finger, a face or a PIN, but it needs an address with HTTPS. Before you turn the password off, everyone must have another way.

## What you need

- [The app installed](https://open-fiorino.github.io/en/guides/installation.md) and a terminal in its folder
- For passkeys, an address with HTTPS and a domain, for example [from Tailscale](https://open-fiorino.github.io/en/guides/access-from-a-phone.md). `localhost` is enough to try
- For signing in through a provider, your own OpenID Connect server, for example Authentik, Keycloak or Pocket ID

## Step by step

### Which one to choose

| Way      | What it needs                      | When the phone is gone        |
| -------- | ---------------------------------- | ----------------------------- |
| Password | nothing, it works at once          | a backup code                 |
| Passkey  | HTTPS with a domain or `localhost` | another passkey or a password |
| Provider | an OpenID Connect server           | depends on the provider       |

You can turn on several at once. Two-step sign-in is described in the [first setup](https://open-fiorino.github.io/en/guides/first-setup.md).

> We tried passkeys and the provider with a virtual device in the Chromium browser and with a pretend provider. Not yet with a real phone, Authentik, Keycloak or Google.

### Turn on passkeys

1. Settle the address for good. **A passkey works only at the address where it was made.** After a change of the domain everyone adds theirs again.

2. Put the address and the ways into the file `.env`.

   ```
   PUBLIC_URL=https://server.your-network.ts.net
   SIGN_IN_METHODS=password,passkey
   ```

3. Load the change.

   ```
   docker compose up -d
   ```

4. Everyone adds their own passkey: **App settings → Your account → Ways to sign in → Add passkey**. Add a spare one on another device too.

With a passkey the app asks for no code, as the device itself checks the finger, the face or the PIN.

### Connect your own provider

1. At the provider make a client with a secret ("confidential"). The return address is your `PUBLIC_URL` with this ending:

   ```
   https://server.your-network.ts.net/api/auth/oidc/return
   ```

2. Put the data from the provider into the file `.env`. `OIDC_ISSUER` must be exactly as the provider gives it and begin with `https://`.

   ```
   SIGN_IN_METHODS=password,oidc
   OIDC_ISSUER=https://auth.example.com/application/o/openfiorino/
   OIDC_CLIENT_ID=identifier
   OIDC_CLIENT_SECRET=secret
   OIDC_NAME=Authentik
   ```

   This example looks like one from Authentik. In Keycloak the address looks like this: `https://auth.example.com/realms/name`.

3. Run `docker compose up -d`. Everyone signs in the old way once more and connects their account in **Ways to sign in**.

### Turn off the password without cutting anyone off

1. Check what each person has. Whoever has only `password` in the column `SIGN-IN` first adds a passkey or connects the provider.

   ```
   docker compose exec app openfiorino accounts
   ```

2. Take `password` out of `SIGN_IN_METHODS` and run `docker compose up -d`. If someone would be left without a way in, the app does not start and gives the number of the account. Nothing is lost then: put the earlier value back.

### Get back into an account

The app sends no e-mail. The person with access to the server helps.

| What happened                          | What to do                                                           |
| -------------------------------------- | -------------------------------------------------------------------- |
| A forgotten password or a lost passkey | `docker compose exec app openfiorino link ola@example.com`           |
| No phone and no backup codes           | `docker compose exec app openfiorino two-factor off ola@example.com` |
| The app does not start                 | `docker compose run --rm app openfiorino accounts`                   |

The link works once, for an hour. It lets a person add a passkey, set a password or connect the provider, and signs out their other devices. Whoever opens it first can take over the account, so pass it on safely.

## How to know it works

The sign-in screen shows only the ways that are on, and `docker compose exec app openfiorino accounts` shows in the column `SIGN-IN` what each person uses.

## When something goes wrong

- **The app does not start after the ways to sign in were changed** The reason is in `docker compose logs app`. Most often someone would be left without a way in, or one of the `OIDC_…` settings is missing. Put the earlier value back and run `docker compose up -d`.
- **"Passkeys only work at the address…"** The app is open at another address than `PUBLIC_URL`, for example by its IP number. Go to the address in the message.
- **"This … account is not connected to any account"** Sign in as before and connect the account of the provider in **App settings → Your account → Ways to sign in**. The same e-mail is not enough.
- **"This is the last way to sign in to this account"** Add another way first, then remove this one.
- **The phone with the passkey is gone** Sign in another way and remove its passkey. If there is no other way, ask for a one-time link, as in "Get back into an account".

## Questions

### Can I sign in without a password?

Yes, with a passkey: a finger, a face or the PIN of the device. The person who runs the server turns it on with one setting, and the app needs an address with HTTPS. You can also connect your own OpenID Connect server. At first the password works.

## Instructions for an agent

```text
Task: Turn on the chosen ways to sign in to OpenFiorino so that nobody loses access.

The whole guide: https://open-fiorino.github.io/en/guides/signing-in.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- You are in the folder of the app and `docker compose ps` shows healthy beside app
- The person has chosen the ways. `password` stays until they ask to turn it off
- For `passkey`: `PUBLIC_URL` in .env has https and a domain, or localhost, and it is the address for good
- For `oidc`: the person made a client at the provider, with a secret and the return address PUBLIC_URL/api/auth/oidc/return

Commands:
docker compose exec -T app openfiorino accounts     # column SIGN-IN: the ways of each person
cp .env .env.before-change && chmod 600 .env.before-change
# in .env set one line:
#   SIGN_IN_METHODS=password,passkey
# and with a provider SIGN_IN_METHODS=password,oidc and four values:
#   OIDC_ISSUER=  OIDC_CLIENT_ID=  OIDC_CLIENT_SECRET=  OIDC_NAME=
docker compose up -d
docker compose ps
docker compose logs app --tail 20
# going back when the app does not start:
#   cp .env.before-change .env && docker compose up -d
# the list of accounts when the app does not start:
#   docker compose run --rm app openfiorino accounts

How to know it worked:
- `docker compose ps` shows healthy beside app
- In `openfiorino accounts` nobody is marked "cut off"
- The person confirmed that they signed in the new way

Ask the person before:
- you turn off `password`. First everyone on this server must have another way
- you change `PUBLIC_URL`, as old passkeys will stop working
- you change `OIDC_ISSUER`, as connected accounts will have to be connected again
- you make a one-time link or turn off someone's two-step sign-in

Limits:
- Do not set `SIGN_IN_CUT_OFF=allow` to get around a refused start. It cuts people off from their accounts
- Do not print the secret of the provider in the conversation. Let the person type it into `.env`
- Do not ask for other people's passwords, codes or one-time links
```
