# What envelopes are and how to use them

> An envelope is an amount for a month for one kind of spending. An example, the first setup and everyday use.

Tried on version 0.1.0, 2026-12-26. Page: https://open-fiorino.github.io/en/guides/envelopes

## In short

An envelope is the amount you want to spend in a month on one thing, for example food. Purchases from your bank go into it by themselves, so you see how much is left. The money stays in your account the whole time.

## What you need

- The app running with the Saving pillar on
- Best of all, transactions from the last three months, from a [connected bank](https://open-fiorino.github.io/en/guides/first-setup.md) or a statement. Without them you type the amounts in

## How it works

### An example

The household has an income of 8,400 zł. It can be divided like this:

| Where              | Amount   | What it is                               |
| ------------------ | -------- | ---------------------------------------- |
| Fixed costs        | 840 zł   | rent and subscriptions, summed by itself |
| Envelope Food      | 720 zł   | purchases from food shops go here        |
| Envelope Transport | 250 zł   | fuel goes here                           |
| Other envelopes    | 300 zł   | eating out, health, fun                  |
| Jar Holidays       | 600 zł   | grows from month to month                |
| To distribute      | 5,690 zł | has no job yet                           |

After purchases of 472 zł, 248 zł is left in the Food envelope. That is all there is to this method.

### Set them up for the first time

1. Connect a bank or upload a statement in **Import**, then open **Envelopes**.

2. Check the suggested amounts. They are the average of three full months, rounded up to 10 zł. Skip the envelopes you do not need.

3. Click **Let's start**.

4. Divide the green amount **to distribute** with the button **Distribute**, or leave it as a reserve.

### Day to day

1. Look at the envelope before you buy something. The big number is what is left.

2. When one runs short, drag one envelope onto another and type the amount. On a phone use **Move money** inside the envelope.

3. At the end of the month the rest goes back to the pool or stays in the envelope. You choose this for each one.

### An envelope, a fixed cost or a jar

| Kind         | When                                 | What happens after a month |
| ------------ | ------------------------------------ | -------------------------- |
| For spending | you watch how much is left           | it starts again            |
| Fixed cost   | the amount is similar every month    | it waits for the next date |
| Jar          | you save for a goal or for surprises | the money adds up          |

Add new ones with the button **New envelope**.

## How to know it works

On the **Envelopes** screen every envelope has an amount and a bar, and new purchases make what is left smaller.

## When something goes wrong

- **A purchase went to the wrong envelope** Open the envelope, click the purchase and pick the right one. This changes only that purchase. To send the shop elsewhere for good, open the right envelope, click **Change** and add it under **What comes here by itself**.
- **Some spending has "No envelope"** These are shops the app does not know. Pick an envelope once and the next purchases go there by themselves.
- **"Distributed too much"** Envelopes, fixed costs and jars add up to more than the income. Make one of the amounts smaller.
- **A transfer to your own account looks like spending** Connect the bank of the other account too, or upload its statement. Then the app sees that it is a transfer between your own accounts.

## Questions

### Are envelopes separate accounts?

No. The money stays where it is. An envelope is an amount for a month for one kind of spending.

### Will others in my household see my spending?

Only what you show them. For each account you choose: full view, balance only or hidden. You can hide a present too.

## Instructions for an agent

```text
Task: Show the person where the money in the envelopes of OpenFiorino is running out this month, and suggest what to move.

The whole guide: https://open-fiorino.github.io/en/guides/envelopes.md

Work in order and check the result of every step. When something does not agree, stop and ask the person.

Check before you start:
- The person created a key in App settings → Your account → AI agent (MCP). "Read only" is enough for reading
- This computer can open the address of the app

Commands:
# Claude Code; in another program give the same address and header
claude mcp add --transport http openfiorino http://localhost:4400/api/mcp --header "Authorization: Bearer KEY"
# then the MCP tools:
get_envelopes              # envelopes, fixed costs and jars of a month
search_bank_transactions   # what the spending is made of
move_envelope_money        # moving money; first with dryRun: true

How to know it worked:
- What is left in the envelopes adds up to the same as on the Envelopes screen
- The answer with dryRun has `saved: false`, and after the person agrees `saved: true`

Ask the person before:
- you move any money (show the result of the dry run and the amounts)
- you change the category of a purchase or add a rule for the future

Limits:
- Do not change the amounts of envelopes for good. The MCP tools do not do that, so tell the person what to type
- Do not paste the key into files, commands in a repository or a conversation with another tool
- Do not advise on investments. Show numbers
```
