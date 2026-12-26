# Tech debt

**Read this when:** old code slows you down and nobody will give you time to fix it.
**Most useful from:** [Stage 2](../stages/02-senior-developer.md) onwards.

## The short version

1. Debt is only worth fixing if it costs you something. Find out what, and how often.
2. Fix the code that hurts and changes often. Leave the ugly code nobody touches.
3. Ask for time with a cost and a gain, never with "the code is bad".

## What it is

Tech debt is the extra work you do today because of a shortcut or an old choice in the code. The extra time on each change is the interest. Cleaning it up is paying back the loan.

Some debt is a good deal. If a quick version helps you find out whether customers want the feature, take the shortcut and write it down. The trouble starts when nobody remembers it, or when you never pay it back.

## What it is not

- Code in a style you do not like
- A framework that is no longer fashionable, but still gets security fixes
- Ugly code that works and that nobody has to change
- A bug. Bugs go on the bug list

Ask one question: **"What does this cost us, and how often?"** If you have no answer, leave it alone.

## Make a debt list

One shared table is enough. Keep it to about 20 lines.

| Where | What hurts | How often | Cost each time | Work to fix | Risk if we wait |
|---|---|---|---|---|---|
| Example: price rules | Copied in 4 places | Every price change, about twice a month | 1 extra day | 5 days | Wrong prices for customers |

In this made-up example, the debt costs about 2 days a month and takes 5 days to fix. It pays for itself in under three months, so do it.

You do not need exact numbers. For the next two weeks, ask everyone to add a short note when old code costs them more than an hour. Patterns will show up.

## What to fix first

| | You change this code often | You rarely change it |
|---|---|---|
| **It hurts a lot** | Fix it now | Fix it before the next big change there |
| **It hurts a little** | Clean it up as you pass | Leave it |

One exception: security holes and software that no longer gets security fixes go to the top, even if you never touch that code.

## Three ways to pay it back

1. **As you go.** When you change a file, leave it slightly better. Keep the clean-up in a separate commit so that the review stays easy. This is enough for small debt.
2. **As part of a feature.** "To add the third price type, we first bring the price rules into one place. That is 5 of the 12 days." Put it in the estimate and say so openly.
3. **As its own project.** Use this for large debt. Give it a goal, an end date and steps that go live one by one.

Some teams keep a fixed share of each week or sprint for this. If you try it, choose a share you can defend in a busy month, and show what it brought.

## How to ask for time

"The code is bad" does not work. It sounds like a complaint, and it raises the question of who wrote it.

Use this instead:

> "Each new supplier takes us 8 days to add. 5 of those are spent on old import code. With 10 days of work now, a new supplier would take about 3 days. We plan to add six suppliers this year."

Here the company spends 10 days and saves about 30. The numbers are examples, so put in your own.

If the answer is no, ask: "What would have to be true for this to be a yes?" Write down the cost each time it hits you, and come back in two months with the list. For more on this, read [talking to the CEO](talking-to-the-ceo.md).

## Think hard before a rewrite

A full rewrite looks attractive because you can see the old problems and cannot see the new ones yet. The old code also holds years of small fixes for cases nobody wrote down.

Before you start one, try this:

1. Put tests around the part that hurts most.
2. Build the new version of that part only.
3. Send some of the traffic to it, compare, then switch.
4. Delete the old part. The work is not finished until you do.
5. Decide again if you still need to replace the next one.

<!-- [CK STORY: a shortcut that paid off, or a rewrite you would not do again. This could connect to Ship Ugly First or The Cost of Clever] -->

## Take on less debt by accident

- When you take a shortcut, add it to the list on the same day, with the reason.
- Update libraries in small steps every month. Four years at once is a project.
- Delete features nobody uses. This is often the cheapest clean-up there is.

## Do this in the next month

1. Start the list with your team. Ten minutes, five lines.
2. Fix one item from the "fix it now" box.
3. Tell someone outside engineering what got faster because of it.

## Resources

- [Technical Debt](https://martinfowler.com/bliki/TechnicalDebt.html) by Martin Fowler. Explains interest and loan with a simple example you can reuse with your boss.
- [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) by Martin Fowler. Helps you tell a sensible shortcut from a careless one.
- [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) by Joel Spolsky. Makes the case against rewriting from scratch. It is from 2000, and the argument is still worth knowing.
- [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) by Martin Fowler. Gives you the argument that good code makes new features cheaper.
- [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) by Martin Fowler. Explains how to replace an old system piece by piece.
- [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html). Shows how to change something many others depend on without breaking them.
- [Migrations](https://lethain.com/migrations/) by Will Larson. Explains how to finish a large migration, which is the part many teams never reach.

More links are in [RESOURCES.md](../RESOURCES.md).
