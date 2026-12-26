# Decision record

**Use it when:** you are making a choice that will be hard to undo, or one that people keep reopening.
**Time:** 30 to 60 minutes. One page is enough.

## How to use it

1. Write it **before** the decision, and use it to get comments.
2. Keep it next to the code, for example in `docs/decisions/0001-use-postgres.md`.
3. Never rewrite an old record when you change your mind. Write a new one, and link the two.

**Write one for:** a database, a payment provider, how services talk to each other, a login system, build or buy.
**Skip it for:** anything you can change back in a day.

---

# [Number]. [The decision in a few words]

**Date:**
**Status:** Proposed / Accepted / Replaced by [number]
**Who decides:**
**Who gave advice:**

### The problem

What is happening, and why do we need to decide now? Three to five sentences.

### What matters most

List them in order. The order often makes the decision for you.

1.
2.
3.

### The options

Include "do nothing". It is always an option.

| Option | Good | Bad | Cost to build and run | Cost to leave later |
|---|---|---|---|---|
| A. | | | | |
| B. | | | | |
| C. Do nothing | | | | |

### The decision

We choose ______ because ______.

### What we accept

Every option has a price. Write down the one you are paying.

-

### When we will look at this again

A date, or something that happens. For example: "When we pass 1,000 orders a day."

---

## Short example

> **0007. Use the database as our job queue**
>
> **Status:** Accepted
>
> **Problem:** We send emails during the web request. When the mail provider is slow, the page is slow too. We need to send them in the background.
>
> **What matters most:** 1. No lost emails. 2. Little to run. 3. Speed.
>
> **Options:** A. A jobs table in our database. B. A separate queue service. C. Do nothing.
>
> **Decision:** A, because the team already runs and backs up this database, and our volume is low.
>
> **What we accept:** We will have to move if the volume grows a lot.
>
> **Look again:** When jobs wait longer than one minute on a normal day.

This example is made up to show the format.

## Learn more

- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) by Michael Nygard. The article that made decision records popular.
- [MADR](https://github.com/adr/madr). A more detailed Markdown format, if this one is too short for you.
- [Architecture decision record examples](https://github.com/architecture-decision-record/architecture-decision-record). Many templates and examples to compare.
