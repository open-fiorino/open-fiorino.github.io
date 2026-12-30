# First setup

> The name of the household, two-step sign-in, the first file, a bank connection and other people. Then the settings worth knowing.

Tried on version 0.1.0, 2026-12-26. Page: https://open-fiorino.github.io/en/guides/first-setup

## In short

Name the household, choose pillars and upload one file from a bank or a broker. Right after that turn on two-step sign-in. The rest can wait.

## What you need

- [The app installed](https://open-fiorino.github.io/en/guides/installation.md) and the first account
- A file from a bank or a broker. There is a ready file with made-up operations to try
- An authenticator app on a phone, for example Aegis, Google Authenticator or 1Password

## Step by step

### Start

1. Type the name of the household and choose pillars: **Saving**, **Investing**, **Debts**. The menu shows only those. You can change it later in **App settings**. They are in the menu under your name, and on a phone in the menu, together with the **Household** screen.

2. Pick your bank or broker and upload the file. You see a preview, and the data goes into the app only when you click **Save**.

3. No file at hand? Download [an example with made-up operations](https://github.com/the-attic-lab/open-fiorino/raw/main/integrations/xtb/examples/cash.xlsx) and upload it. You can undo it in Import.

The app speaks the language of the browser, Polish or English. You can choose another in **App settings → Your account → Name and household**.

### Secure the account

1. Open **App settings → Your account → Two-step sign-in** and click **Turn on**.

2. Scan the QR code with your phone and type the 6 digits.

3. Save the 10 backup codes somewhere other than the phone. The app shows them only once.

Do you have an address with HTTPS? Then you can use a [passkey](https://open-fiorino.github.io/en/guides/signing-in.md) instead of a password.

Showing the screen to somebody? The eye on the band at the top (**Hide amounts**) covers every amount. Percentages and dates stay.

### Connect a bank (recommended)

Transactions and balances then come by themselves, once a day. The app can only read them. It connects through the company Enable Banking, which sees the numbers of the connected accounts, their owner, balances and transactions. The list holds Polish banks.

> **We have not tried this with a real bank yet.** After the first fetch compare a few transactions and the balance with your bank.

1. You need an address with HTTPS, for example [from Tailscale](https://open-fiorino.github.io/en/guides/access-from-a-phone.md). Put it in the file `.env`, in the line `PUBLIC_URL`.

2. If `.env` has no `OPENFIORINO_SECRET_KEY` with a value yet, add this key. It encrypts the data for the bank. Save it in a password manager too.

   ```
   echo "OPENFIORINO_SECRET_KEY=$(openssl rand -base64 48 | tr -d '\n')" >> .env && docker compose up -d
   ```

3. In **Import** choose **Connect a bank** and copy the return address.

4. Check the terms and any cost, then create an account at [Enable Banking](https://enablebanking.com/cp/applications) and add a "Production" application. Generate the key in the browser and paste the copied address as the return address. The browser downloads a `.pem` file.

5. At that application choose "Activate by linking accounts" and link your accounts. The app will see only these.

6. Back in the app, drop the `.pem` file, tick the consent and save. Pick the bank, agree on its page and say where the transactions of each account should go.

The consent lasts as long as the bank allows, at most 180 days. The app reminds you of it, and **Renew the consent** fetches the missing days. This mode of Enable Banking is only for your own accounts and private use, so everyone in the household has a key of their own.

### Where to get the files

This is the other way to get bank transactions, and for a broker the only one besides typing them in.

The app knows the files of Polish banks and brokers. A bank from another country works too when it exports MT940 or CSV.

| From                                                         | File                       | What it becomes                    |
| ------------------------------------------------------------ | -------------------------- | ---------------------------------- |
| Alior, Erste, ING, mBank, Millennium, Pekao, PKO BP, Revolut | CSV                        | spending, income, envelopes        |
| BNP Paribas                                                  | Excel                      | spending, income, envelopes        |
| Another bank                                                 | MT940 or CSV               | the same; you point to the columns |
| XTB                                                          | Excel, CSV, HTML           | the portfolio day by day           |
| Bossa                                                        | CSV                        | the portfolio day by day           |
| Interactive Brokers                                          | XML or CSV from Flex Query | the portfolio day by day           |
| Another broker                                               | CSV or Excel               | the same; you point to the columns |

For some banks we know the layout of the file only from its description. Import says so when you upload it. Then compare a few operations and the balance.

### Choose a source of share prices

A new installation does not fetch share prices. The chart works at once, but between operations it is only an estimate from their prices. You can type in the current price: open the share in **Assets** and click **Enter price**.

You can also choose a source, one for the whole server:

| Source  | What it gives                                  | What to remember                                                                                                                                                                 |
| ------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `off`   | fetches nothing, as at the start               | you type prices in                                                                                                                                                               |
| `yahoo` | prices, splits and dividends of many exchanges | **the terms of Yahoo do not allow automatic fetching of data.** The decision and responsibility are yours                                                                        |
| `eodhd` | the same, with your own EODHD key              | [price list](https://eodhd.com/pricing) of 25 December 2026: the whole world for USD 19.99 a month; for free 20 requests a day and a year of history. Without the Milan exchange |

> We tried EODHD only with a pretend server, not yet with a real key.

1. Put your choice into the file `.env`, and for EODHD the key too.

   ```
   PRICE_SOURCE=eodhd
   PRICE_API_KEY=your-key
   ```

2. Run `docker compose up -d`.

Exchange rates of the National Bank of Poland, prices of Polish treasury bonds and inflation are fetched by themselves, also with `off`. Changing the source does not delete saved prices, and typed-in prices count on days without a quote.

### Invite your household

1. On the **Household** screen click **Invite someone**, type their e-mail and choose a role.

2. Copy the link and give it to that person. It works once, for 7 days.

| Role              | What they can do                               |
| ----------------- | ---------------------------------------------- |
| Admin             | everything: changes data, invites, gives roles |
| Import and export | looks, uploads files, downloads data           |
| Read only         | only looks                                     |
| Child account     | sees their own accounts, envelopes and jars    |

For each of your accounts you choose whether others see it in full, only its balance, or not at all.

### Settings of the server

They are in the file `.env`. Add only the ones you want to change, then run `docker compose up -d`.

| Setting                  | What it is for                                                                                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OPENFIORINO_PORT`       | a port other than 4400                                                                                                                                         |
| `OPENFIORINO_VERSION`    | stay at this version of the ready image, for example `0.2.0`. Without it an [update](https://open-fiorino.github.io/en/guides/backup-and-updates.md) takes the newest                       |
| `PUBLIC_URL`             | the address you open the app at. Password links begin with it                                                                                                  |
| `TRUST_PROXY`            | `1` when the app is behind Tailscale or another proxy                                                                                                          |
| `SIGNUP`                 | `first`: only the first account, `closed`: nobody. Invitations to a household always work                                                                      |
| `SIGN_IN_METHODS`        | [ways to sign in](https://open-fiorino.github.io/en/guides/signing-in.md): `password`, `passkey`, `oidc`. At first only the password                                                            |
| `PRICE_SOURCE`           | source of share prices: `off`, `yahoo` or `eodhd`, described above                                                                                             |
| `OPENFIORINO_SECRET_KEY` | turns on the bank connection, import from a mailbox and passwords of PDF files. Keep it apart from the copies                                                  |
| `BACKUPS_KEPT`           | how many daily [copies of the database](https://open-fiorino.github.io/en/guides/backup-and-updates.md) stay, 14 at first                                                                       |
| `SALES_REGISTER`         | `on` lets the app ask the Polish public register what flats nearby were sold for, when someone agrees to it in the form of a home. It gets only the rough area |
| `BOND_TABLES`            | `on` when you have Polish treasury bonds with interest every month (ROR, DOR)                                                                                  |

Sources of prices and rates get symbols, ISIN numbers, names of companies and dates, never amounts. Transactions from a connected bank pass through Enable Banking.

## How to know it works

The Dashboard shows your numbers, and in **App settings → Your account** two-step sign-in no longer says "Off".

## When something goes wrong

- **A share says "no prices" or its value does not move** A new installation does not fetch share prices. Type the price in or choose a source, as in "Choose a source of share prices".
- **The app does not recognise the file** Say whether it is from a bank or a broker, then point to the columns with the date, amount and description.
- **The phone with the codes and the backup codes are both gone** The person who runs the server turns off the second step with `docker compose exec app openfiorino two-factor off ola@example.com`.
- **Someone forgot their password** The app sends no e-mail. `docker compose exec app openfiorino link ola@example.com` prints a one-time link that works for an hour.
- **A change in `.env` does nothing** Run `docker compose up -d`. `docker compose restart` alone does not read this file.

## Questions

### Where do share prices come from?

From the source you choose. At first it is off and prices are typed in. You can give your own EODHD key or turn on Yahoo Finance, but its terms do not allow automatic fetching of data. Exchange rates of the National Bank of Poland are fetched by themselves.

### Will OpenFiorino file my Polish tax return for me?

No. For PIT-38, the return on capital gains, it shows the amounts to copy, with a printout and a CSV file.

## Instructions for an agent

```text
Task: Help finish setting up OpenFiorino after it was installed. Change only the settings of the server; the person does the rest in a browser.

The whole guide: https://open-fiorino.github.io/en/guides/first-setup.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- You are in the folder of the app, where `compose.yml` is
- `docker compose ps` shows healthy beside app and db

Commands:
docker compose exec -T app openfiorino accounts
# source of share prices, only after the person decides: in .env set PRICE_SOURCE=off, yahoo or eodhd
# with eodhd the person types PRICE_API_KEY into .env
# key for the bank connection, the mailbox and passwords of PDF files, only when the person wants it
# and .env has no OPENFIORINO_SECRET_KEY with a value yet:
grep -v '^OPENFIORINO_SECRET_KEY=' .env > .env.new
echo "OPENFIORINO_SECRET_KEY=$(openssl rand -base64 48 | tr -d '\n')" >> .env.new
mv .env.new .env && chmod 600 .env
docker compose up -d

How to know it worked:
- `docker compose ps` shows healthy beside app again
- In the result of `openfiorino accounts` the column TWO-STEP says who has two-step sign-in on

Ask the person before:
- you change anything in `.env`
- you set `PRICE_SOURCE`. With `yahoo` say that the terms of Yahoo do not allow automatic fetching, and with `eodhd` that it needs an own key and usually a paid plan
- you make a password link or turn off someone's two-step sign-in

Limits:
- Do not replace an existing `OPENFIORINO_SECRET_KEY`, as saved passwords and bank keys would be lost
- Do not change `POSTGRES_PASSWORD` in a running installation
- Do not turn on `yahoo` without a clear decision of the person, even when prices are missing
- Do not ask to paste an EODHD key, an account password, codes, bank files or the `.pem` file of Enable Banking into the conversation
```
