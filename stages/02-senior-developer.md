# Stage 2: Senior Developer

[← Stage 1: Developer](01-developer.md) | [All stages](../README.md#find-your-stage) | [Stage 3: Tech Lead →](03-tech-lead.md)

> Only have half an hour this week? Take the next task you are given and write down three questions about why it is needed. Ask them before you write any code.

## What the job really is

People come to you with a problem that nobody has thought through, and you turn it into a plan and then into software.
You decide what has to be built with care and where good enough really is enough.
And the developers around you get better because you are there, through your reviews, your pairing and the way you explain things.

Some companies give this title early, others only after many years, so it tells you little. Look at the size of the problem you can be left alone with.

## What changes from Developer

| As a Developer | As a Senior Developer |
|---|---|
| The steps are in the ticket | You write the steps, and sometimes the ticket |
| You ask how to build it | You also ask if it should be built |
| You know your part of the code | You know what else will move when you touch it |
| You are finished when it is live | You still care how it is doing next month |
| You receive reviews | People learn something from yours |

The difficult part is doing less. By now you can build nearly anything, and that is a temptation. A good part of your value lies in the things you talk people out of, and nobody will ever see those.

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

Any of these will show you, and your manager, whether you like the wider work. Take the one you are least comfortable with.

### 1. Lead one small project with two other people

Look for something that is a bit too big for one person, perhaps three or four weeks of work. Ask your lead if you may run it. Say openly that you want to practise, and that you would like them to stay responsible in the background. Very few leads will refuse.

Write the one-page design first and give it to your two teammates with the request to find holes in it. They will, and by then it is their design as well. Split the work so that each of you has a part that can be finished without waiting for the others. That is harder than it sounds, and you will probably get it wrong once.

Talk for ten minutes each day about what is stuck. Not about what everyone did yesterday, only about what is stuck. If a colleague gets into trouble, help them out of it and leave the work with them.

**Done when:** it is live, and either of your teammates could explain the whole design to a stranger.

### 2. Make one risky part of the system safe

You know which part this is. When it comes up in planning, everyone looks at the table.

Start with tests that describe what the code does today, including the things that look wrong. Do not correct them yet. Some customer may depend on the strange rounding, and you want to find that out from a test and not from a phone call. This stage is slow and has nothing to show for itself, so tell your lead in advance that it will take a while.

After that, improve it in small steps and release each one. If something breaks, you will know which step it was. At the end, write half a page on how the thing works and where the traps are.

**Done when:** a colleague has changed that code without asking you first.

### 3. Help one developer grow for three months

Find someone who wants this. If you choose a person who did not ask, you will both be relieved when it is over. Ask what they would like to get better at, and accept the answer, even if you would have picked something else for them.

Half an hour every two weeks is enough, plus one real task that you do together each time. Make the tasks a little harder as you go. The right size is one where they are unsure, and where you are near enough to help before they get desperate.

You will catch yourself explaining too much. When you notice it, stop and ask what they would try next.

At the end, ask what helped and what did not. Some of what you were proud of will turn out to have been useless, and a remark you had forgotten will have made the difference.

**Done when:** they do something alone that they needed you for at the beginning.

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

Your manager probably thinks that you are doing well and do not need much. That is pleasant, and it can keep you in the same place for years. Ask something that needs a real answer.

- "Which problem in our area worries you, and is anybody working on it?"
- "Where do I make things more complicated than they have to be?"
- "Who on the team could use some help from me?"
- "What would you need to see before you let me lead a project?"

## You are ready for the next stage when...

Again, look for a real example from the last few months for each line.

- [ ] You were given something vague and made a plan that others could follow.
- [ ] You talked somebody out of building a thing, and later they were glad.
- [ ] You led a piece of work with at least two other people in it.
- [ ] Something broke in production, you stayed calm, and afterwards you removed the cause.
- [ ] A less experienced colleague is better at something because of you.
- [ ] People outside your team understand you when you explain a technical problem.
- [ ] You would be happy to watch a teammate build the interesting part.

With most of them ticked, have a look at [Stage 3: Tech Lead](03-tech-lead.md). If there are gaps, find the first empty box and choose the project above that fits it.

Look at the last box for a moment. If you hesitated there, take it seriously, because tech leads give away a lot of the interesting work. You may be happier as a deep technical expert, and many companies need those badly.

## Use these with this stage

Write a [decision record](../templates/decision-record.md) for your next design, with two options that you could really defend. Read the page on [tech debt](../topics/tech-debt.md) when you are tired of hearing that there is no time to clean up, and [build vs buy](../topics/build-vs-buy.md) before you suggest the next new tool.

## Resources

- [On Being a Senior Engineer](https://www.kitchensoap.com/2012/10/25/on-being-a-senior-engineer/) by John Allspaw. Describes how mature engineers behave, beyond their coding skill.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) by Dan McKinley. Gives you a simple way to decide when a new tool is worth its cost.
- [Get your work recognized: write a brag document](https://jvns.ca/blog/brag-documents/) by Julia Evans. Shows how to record your work so that reviews are fair.
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) from Google's SRE book. Helps you decide what to measure and what should wake someone up.
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) by Malte Ubl. Shows what to put in a design document, and when you do not need one.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
