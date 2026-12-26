# Tech debt

**Read this when:** old code slows you down and nobody will give you time to fix it.
**Most useful from:** [Stage 2](../stages/02-senior-developer.md) onwards.

Every team has a part of the code that people avoid. Someone says "tech debt" in the planning meeting, the product manager sighs, and nothing happens. That is mostly because the word means everything and nothing. This page is about making it concrete enough that you either fix it or stop complaining about it.

## What it is

Suppose a feature should take four days, and it takes six because the code around it is a mess. Those two extra days are the interest. Cleaning up the mess would be paying back the loan. The example comes from Martin Fowler's page on [technical debt](https://martinfowler.com/bliki/TechnicalDebt.html), and it is a good one to use on people outside engineering, since everybody understands a loan.

A loan can be a sensible thing. If a rough version tells you in two weeks that nobody wants the feature, you have saved yourself from building the good version. Take the shortcut, and write down that you took it. Fowler's [quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) separates the debt you chose with open eyes from the debt you got because nobody knew better. You will have both.

There is an argument that comes up in every company: we have no time for quality now, we need features. Fowler answers it in [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html). His point is that messy code starts to slow you down within weeks and not years, so the trade that people think they are making is hardly ever on offer.

## What it is not

A lot of things get called tech debt that are really a matter of taste. Code in a style you would not choose. A framework that nobody talks about at conferences any more, but which still gets its security fixes. An ugly module that has done its job since 2016 without anyone having to open it. Bugs do not belong here either, they have their own list.

There is one question that sorts most of this out: what does it cost us, and how often? If you have no answer, leave it alone and be glad that it works.

## Make a debt list

Keep one table that everybody can see, and keep it short. About twenty lines is plenty. A list of 200 items is a way of feeling bad, and nobody will work through it.

| Where | What hurts | How often | Cost each time | Work to fix | Risk if we wait |
|---|---|---|---|---|---|
| Example: price rules | Copied in 4 places | Every price change, about twice a month | 1 extra day | 5 days | Wrong prices for customers |

In this made-up example, the copies cost you about two days a month, and it would take five days to get rid of them. After two and a half months you are ahead. That is an easy decision, and it was not visible before somebody wrote it down.

If you do not know the numbers, ask the team to leave a short note for the next two weeks, each time old code costs them more than an hour. You will be surprised by the pattern. The module that everyone complains about is often not the one that costs the most time.

## What to fix first

Two things matter: how much it hurts, and how often you have to go there.

| | You change this code often | You rarely change it |
|---|---|---|
| **It hurts a lot** | Fix it now | Fix it before the next big change there |
| **It hurts a little** | Clean it up as you pass | Leave it |

The box at the bottom right is the difficult one for good developers. You know that it is there, and you know how you would do it properly. Leave it anyway.

Security does not follow this table. Known holes, and software that no longer gets fixes, go to the top of the list even if nobody has touched that code for years.

## Three ways to pay it back

Most of it can be done in passing. You are in the file anyway, so you leave it a little better than you found it. Put the clean-up into its own commit, so that your reviewer can see what is a change and what is only tidying up. For small debt this is all you need, and you do not have to ask anyone.

Middle-sized debt goes best with a feature that runs into it. To add the third kind of price, you first have to bring the price rules together, which is five of the twelve days. Say this openly in the estimate. If you hide it, people wonder why a simple thing takes twelve days, and they begin to doubt your other numbers.

Only the large pieces need a project of their own. Give it a goal, an end date, and steps that go live one after another. A clean-up project without an end date will be the first thing that is stopped when money gets short, and it will stop in the middle, which is the worst place.

Some teams set aside a fixed part of each week for this. It can work well. Choose a share that you can still defend in a bad month, and tell people from time to time what it has brought them.

## How to ask for time

"The code is bad, we need time to fix it." You have probably said something like this, and it probably did not work. To the person listening, it sounds like a complaint, and it leads to the question of who wrote the code. You do not want to have that conversation.

Try it from the other end:

> Each new supplier takes us 8 days to add, and 5 of those go into the old import code. If we spend 10 days on it now, a new supplier would take about 3 days. We want to add six this year.

The company pays ten days and gets back about thirty. Anyone can follow this, and nobody has to feel guilty. The figures here are invented, of course. Yours should come from your list.

You may still hear a no. Ask what would have to be true for it to become a yes. Then write down what the old code costs you every time, and come back in two months with the total. It is a different conversation when you can say, "Since we last spoke, this has cost us eleven days." There is more on this in [talking to the CEO](talking-to-the-ceo.md).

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

You will go on taking shortcuts, and you should. Just put each one on the list on the same day, with the reason, while you still remember it.

Update your libraries a little every month. It is boring work for a Friday morning. If you leave it for four years, it becomes a project with a name.

And delete things. In every product there are features that nobody uses, and you still test them, translate them and work around them. Look at the usage figures, ask around, and take them out. It is the only kind of clean-up that makes everything faster at once.

## Do this in the next month

Start the list with your team. Ten minutes and five lines will do. Choose one item from the "fix it now" box and really fix it, all the way to production.

Then tell somebody outside engineering what has become faster because of it. This is the part that gets forgotten, and it is what will get you the time for the next one.

## Resources

- [Technical Debt](https://martinfowler.com/bliki/TechnicalDebt.html) by Martin Fowler. Explains interest and loan with a simple example you can reuse with your boss.
- [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) by Martin Fowler. Helps you tell a sensible shortcut from a careless one.
- [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) by Joel Spolsky. Makes the case against rewriting from scratch. It is from 2000, and the argument is still worth knowing.
- [Is High Quality Software Worth the Cost?](https://martinfowler.com/articles/is-quality-worth-cost.html) by Martin Fowler. Gives you the argument that good code makes new features cheaper.
- [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) by Martin Fowler. Explains how to replace an old system piece by piece.
- [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html). Shows how to change something many others depend on without breaking them.
- [Migrations](https://lethain.com/migrations/) by Will Larson. Explains how to finish a large migration, which is the part many teams never reach.

More links are in [RESOURCES.md](../RESOURCES.md).
