# Tech debt

**Read this when:** old code slows you down and nobody will give you time to fix it.
**Most useful from:** [Stage 2](../stages/02-senior-developer.md) onwards.

Every team has a part of the code that people avoid. Someone says "tech debt" in the planning meeting, the product manager sighs, and nothing happens. That is mostly because the word means everything and nothing. This page is about making it concrete enough that you either fix it or stop complaining about it.

## What it is

Suppose a feature should take four days, and it takes six because the code around it is a mess. Those two extra days are the interest. Cleaning up the mess would be paying back the loan. The example comes from Martin Fowler's page on [technical debt](https://martinfowler.com/bliki/TechnicalDebt.html), and it is a good one to use on people outside engineering, since everybody understands a loan.

A loan can be a sensible thing. If a rough version tells you in two weeks that nobody wants the feature, you have saved yourself from building the good version. Take the shortcut, and write down that you took it. Fowler's [quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) separates the debt you chose with open eyes from the debt you got because nobody knew better. You will have both.

There is an argument that comes up in every company: we have no time for quality now, we need features. Fowler answers it in [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html). His point is that messy code starts to slow you down within weeks and not years, so the trade that people think they are making is hardly ever on offer.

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

You open the old code, you see how bad it is, and you think: we could build this again in three months, and do it right this time.

You can see the faults of the old version because you live with them. The faults of the new one are still invisible. And the old code knows things. That odd `if` on line 340 is there because one supplier sends dates backwards. Nobody wrote it down, and you will discover it again, in production.

Joel Spolsky wrote the classic warning in 2000, when Netscape had thrown away its browser code and started from zero. He called it [the single worst strategic mistake](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) a software company can make. That may be a little strong. Some rewrites do work, mostly small ones. But the pattern he describes is common: the new version takes longer than planned, the old one still needs fixes, and for a year customers see nothing new.

Replacing it in pieces is slower to start and much safer:

1. Put tests around the part that hurts most, including its strange behaviour.
2. Build a new version of that part only.
3. Send a little of the real traffic to it, compare the results, then move the rest.
4. Delete the old part. This step gets skipped all the time, and then you have two systems to maintain. Will Larson makes the same point about [migrations](https://lethain.com/migrations/): most of the value comes from finishing them.
5. Ask again if the next part still needs replacing. Quite often it does not, because the worst is over.

The same care applies when someone suggests splitting the system into services to escape from the debt. Read how [Segment went to more than 140 services and back](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices) first.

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
