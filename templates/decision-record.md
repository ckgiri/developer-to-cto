# Decision record

Eight months from now, a new colleague will ask why on earth you chose this database. You will remember that there was a reason. A decision record is half a page that saves you from that moment, and it also makes the decision itself better, because you have to write down what you are giving up.

It takes between 30 and 60 minutes. There is a [short example](#short-example) at the end.

## How to use it

Write it before you decide, while people can still change your mind. Send it round, collect the comments, then fill in the decision. If you write it afterwards, it turns into a justification and there is little to learn from it.

Keep it next to the code, in a folder such as `docs/decisions/`, with a number in the name: `0001-use-postgres.md`. A wiki works too, as long as people can find it.

When you change your mind later, leave the old record as it is and write a new one that links to it. The old one shows what you knew at the time, and that is useful even when it turned out to be wrong.

You do not need this for everything. A good rule is to ask how long it would take to change it back. If the answer is a day, just decide. If it is a database, a payment provider, the login system, or the question of building or buying something, write the half page.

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
> **The problem:** We send emails while the customer waits for the page. When the mail provider is slow, our page is slow too, and last month it timed out twice. The emails have to go out in the background.
>
> **What matters most:** We must not lose an email. After that, we want as little new software to look after as possible. Speed comes last, because it does not matter if a receipt arrives a minute later.
>
> **The options:** We could keep a jobs table in the database we already have. We could run a separate queue service, which is built for this and handles far more than we need. Or we could do nothing, and live with a timeout now and then.
>
> **The decision:** The jobs table. The team already knows this database, and it is backed up every night. With a few thousand emails a day, we are nowhere near its limits.
>
> **What we accept:** If we grow a lot, we will have to move to a real queue, and that will cost us a week or two.
>
> **When we will look at this again:** When a job waits longer than a minute on a normal day.

This example is made up to show the format.

## What usually goes wrong

There is only one real option on the page, and two others that were added to make it look like a choice. Readers notice. If you cannot say something good about an option, take it out or go and learn more about it.

The part called "What we accept" is often left blank as well. Every choice has a price. If you have not found yours, somebody else will find it for you after the release.

## Learn more

- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) by Michael Nygard. The article that made decision records popular.
- [MADR](https://github.com/adr/madr). A more detailed Markdown format, if this one is too short for you.
- [Architecture decision record examples](https://github.com/architecture-decision-record/architecture-decision-record). Many templates and examples to compare.
