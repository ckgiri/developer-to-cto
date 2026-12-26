# Stage 2: Senior Developer

[← Stage 1: Developer](01-developer.md) | [All stages](../README.md#find-your-stage) | [Stage 3: Tech Lead →](03-tech-lead.md)

> Only have half an hour this week? Take the next task you are given and write down three questions about why it is needed. Ask them before you write any code.

## What the job really is

People bring you a problem, and you turn it into a clear plan and working software.
You decide what is worth building well and what only needs to be good enough.
You make the developers around you better through reviews, pairing and clear answers.

Some companies give this title early, others only after many years. Judge yourself by the problems you can take on alone.

## What changes from Developer

| As a Developer | As a Senior Developer |
|---|---|
| You get a task with clear steps | You get a problem, and you write the steps |
| You ask "How do I build this?" | You also ask "Should we build this?" |
| You know your part of the code | You know how the parts affect each other |
| You finish when the feature is live | You stay responsible for how it runs after that |
| You receive reviews | You give reviews that people learn from |

The hardest part is choosing to do less. You can now build almost anything, so you have to stop yourself from building things nobody needs.

<!-- [CK STORY: a time you built something too clever or too big, and what a simpler version would have looked like] -->

## Skills to learn

### Tech

Write before you build. For anything longer than a week, put the problem, two possible solutions and your choice on one page, and let people attack it. It is much cheaper to be wrong on paper. If you have never written one, read how [Google uses design docs](https://www.industrialempathy.com/posts/design-docs-at-google/), and note that the article also says when to skip them.

The second solution on that page matters. If you can only think of one, you have probably not understood the problem yet. The second one forces you to say what you are giving up. "Caching makes this page faster, but prices may be five minutes old" is a sentence a product manager can answer. "We should use Redis" is not.

You also need to be able to change a system while people are using it. Take something simple, like renaming a column. On a live system that becomes a small journey: add the new column, write to both, copy the old data, read from the new one, and only then remove the old. Danilo Sato describes the pattern as [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html). Once you have done it a few times, you will start to plan releases differently.

Then there is what happens after the release. You should know that your feature is broken before a customer calls. Decide while you build which two or three numbers would tell you, and put an alert on the one that matters. Alerts that nobody acts on are worse than none, because people learn to ignore the channel. The chapter on [monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) in Google's SRE book is good on this point.

And be suspicious of your own cleverness. Dan McKinley suggests that a company has about three [innovation tokens](https://mcfunley.com/choose-boring-technology) to spend, and that every new and unproven technology costs one. You may argue about the number. The useful part is the question it leads to: is this really where we want to spend one?

### People

Your reviews are where most developers will learn from you, so write them with that in mind. Give the reason along with the comment. "Use a unique index here" is an order. "If two users click at the same moment, both pass this check, and a unique index would stop that" is a lesson that the other person can use next week. It also helps to say how serious you are. Some teams use [Conventional Comments](https://conventionalcomments.org/), which puts a label such as "nitpick" or "issue" in front.

When you pair with someone, keep your hands off the keyboard. This is harder than it sounds. You will see the answer, and they will be typing in the wrong file. Ask what they expect to happen, and wait. Birgitta Böckeler and Nina Siessegger wrote a long, practical article [on pair programming](https://martinfowler.com/articles/on-pair-programming.html) that also covers the ways it goes wrong.

You will not agree with every decision. Say it clearly, once, with the risk you see and what you would do instead. After that, help the decision succeed. People remember who was right much less than they remember who was difficult.

### Business

Requests usually arrive as solutions. Somebody in finance asks for an export button. If you ask what the export is for, you may hear that they copy the numbers into a report every Monday morning. Now you have a choice between a button they will press 52 times a year and an email that arrives by itself. You could not have offered that without the question.

Get used to offering sizes. Something useful in three days, something good in two weeks, everything in six. Most people have never been given that choice by a developer, and quite often they take the small one.

Find out which parts of the system make money, too. An hour of downtime in the checkout and an hour in the admin page are different events. Once you know this, you can stop polishing code that hardly matters, and be much stricter about the code that does. Patrick McKenzie's essay [Don't Call Yourself A Programmer](https://www.kalzumeus.com/2011/10/28/dont-call-yourself-a-programmer/) is blunt about how companies see this. You do not have to like all of it to learn from it.

## Three projects to do at your current job

### 1. Lead one small project with two other people

1. Ask your lead for work that is too big for one person. Say you want to practise leading, and that they stay responsible.
2. Write the one-page design. Ask both teammates to find problems in it.
3. Split the work so that each person owns a part they can finish alone.
4. Spend ten minutes together each day on what is blocked.

**Done when:** it is live, and each teammate can explain the whole design.

### 2. Make one risky part of the system safe

1. Find the part of the code that everyone is afraid to touch.
2. Write tests for what it does today, including the strange behaviour.
3. Improve it in small steps. Release each step.
4. Write half a page on how it works and what to watch out for.

**Done when:** another developer has changed that part without asking you first.

### 3. Help one developer grow for three months

1. Find a teammate who wants help, and ask them what they want to get better at.
2. Meet for 30 minutes every two weeks. Pair on one real task each time.
3. Give them a slightly harder task than last time. Be easy to reach.
4. At the end, ask what helped and what did not.

**Done when:** they do something alone that they needed you for at the start.

## Common mistakes

**You build for a future that never arrives.** There is a plugin system, and there is one plugin. It was fun to write, and now every change has to go through it. Martin Fowler's note on [Yagni](https://martinfowler.com/bliki/Yagni.html) explains the costs well, including the one people forget: the features you did not build during that time.

**You pick a tool because you want to learn it.** Be honest with yourself here. Wanting to learn is fine, and a two-day experiment or a side project is the place for it. In the main product, the team has to run your choice for years, possibly without you.

**You win every argument.** You may even be right each time. After a while people stop bringing you ideas, and you will think it is because they have none. Save your energy for decisions that are hard to undo.

**You become the only one who knows.** It feels like safety. In practice it means phone calls on holiday, and a manager who cannot promote you because nobody could take over. Choose one area that only you understand and spend an afternoon this month walking a colleague through it.

**You expect people to notice your work.** Your manager sees a fraction of what you do. Julia Evans suggests keeping a [brag document](https://jvns.ca/blog/brag-documents/), which is a running list of what you did and why it mattered. The name is awkward. The idea is good, and it makes your yearly review much easier to write.

**You wait for the requirements to be complete.** They will not be. Write down what you assume, send it to the person who asked, and begin with the part that is true in any case.

## A situation to think about

*This case is made up. There is no single right answer.*

Your team needs to send reminders to customers who have not paid. A colleague suggests a message queue, a scheduler service and a template engine. It is a clean design. You think a script that runs once a night and one database table would do.

There are about 200 reminders a day.

You could simply say that the design is too much. Your colleague will hear that their work is bad, and the talk becomes about pride. Or you could ask what would have to be true for the simple version to fail. Perhaps the answer is "50,000 reminders a day" or "customers want to choose the hour". Now you have a condition you can write down. Build the simple one, note the number that would change your mind, and look again when you get near it.

Sometimes your colleague will come up with a condition that is already true, and then you were wrong. That is also a good result for ten minutes of talking.

## Questions for your next one-to-one

- "Which problem in our area worries you most, and is anyone working on it?"
- "Where do I make things more complicated than they need to be?"
- "Who in the team could use my help this quarter?"
- "What would you need to see before you let me lead a project?"

## You are ready for the next stage when...

Answer with a recent example for each line. If you have no example, it is not a yes yet.

- [ ] You took an unclear request and turned it into a plan that others could follow.
- [ ] You talked someone out of building something, and they were glad later.
- [ ] You led a piece of work that included at least two other people.
- [ ] You handled a production problem calmly and fixed the cause afterwards.
- [ ] A less experienced developer improved because of your help.
- [ ] People outside your team understand you when you explain a technical problem.
- [ ] You would be happy to see a teammate build the interesting part.

**Mostly yes?** Go to [Stage 3: Tech Lead](03-tech-lead.md).

**Mostly no?** Pick the project above that matches your first empty box.

**Last box empty?** That is worth knowing. Tech leads give away much of the interesting work. You may prefer to grow as a deep technical expert, and many companies need those.

## Use these with this stage

- [Decision record](../templates/decision-record.md): write one for your next design with two real options.
- [Tech debt](../topics/tech-debt.md): learn to show what old code costs.
- [Build vs buy](../topics/build-vs-buy.md): read it before you suggest a new tool.

## Resources

- [On Being a Senior Engineer](https://www.kitchensoap.com/2012/10/25/on-being-a-senior-engineer/) by John Allspaw. Describes how mature engineers behave, beyond their coding skill.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) by Dan McKinley. Gives you a simple way to decide when a new tool is worth its cost.
- [Get your work recognized: write a brag document](https://jvns.ca/blog/brag-documents/) by Julia Evans. Shows how to record your work so that reviews are fair.
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) from Google's SRE book. Helps you decide what to measure and what should wake someone up.
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) by Malte Ubl. Shows what to put in a design document, and when you do not need one.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
