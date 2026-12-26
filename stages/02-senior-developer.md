# Stage 2: Senior Developer

[← Stage 1: Developer](01-developer.md) | [All stages](../README.md#find-your-stage) | [Stage 3: Tech Lead →](03-tech-lead.md)

## In a hurry?

| | |
|---|---|
| **Your focus** | Turn unclear problems into simple plans |
| **Do this week** | Take the next task you get and write down three questions about why it is needed. Ask them before you code (20 minutes) |
| **Watch out for** | Building something clever that nobody needs |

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

- **Design before code.** For any work longer than a week, write one page: the problem, two possible solutions, your choice and what could go wrong. Share it before you start.
- **Trade-offs in plain numbers.** "Caching makes this page faster, but prices can be up to five minutes old. Is that fine?" Name the cost of your own idea too.
- **Changing a live system safely.** Learn to change a table without downtime: add the new column, write to both, move the old data, switch the reads, remove the old column.
- **Seeing what production does.** Add logs, metrics and alerts to what you build. You should hear about a problem before a customer calls.
- **Simple solutions first.** A cron job and one table often beat a queue and three services. Add parts when you have a measured need.

### People

- **Reviews that teach.** Give the reason with the comment: "If two users click at once, both will pass this check. A unique index would stop it."
- **Pairing without taking the keyboard.** Ask "What do you think happens next?" and let the other person type.
- **Disagreeing in a useful way.** State the risk, suggest another option, then accept the decision. "I think this will be slow above 10,000 rows. Can we test that first?"
- **Writing for people who were not there.** Put the conclusion first. Use short sections. Assume the reader joins next year.

### Business

- **Find the need behind the request.** "We need an export button" may mean "I copy these numbers into a report every Monday". A weekly email could be the better answer.
- **Offer a small, a medium and a large version.** "In three days you get the list. In two weeks you get filters. In six weeks you get custom reports."
- **Know which parts of the system earn money.** Learn what an hour of downtime means for checkout, and what it means for the admin page. Put your effort where it matters more.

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

- **Building for a future that may not come.** You add plugins, settings and layers for customers you do not have. Solve today's case, and keep the code easy to change.
- **Choosing a tool because you want to learn it.** The team will have to run it for years. Learn it in a side project or a short test first.
- **Winning every argument.** People stop telling you their ideas. Fight for the two or three things that are hard to undo, and let the rest go.
- **Becoming the only one who knows.** It feels like job security. It also means you get called on holiday, and you are harder to promote. Pair with someone on your area this month.
- **Hiding your work.** Your manager cannot see most of what you do. Keep a short list of what you finished and what it changed, and share it before your review.
- **Waiting for perfect requirements.** They will not come. Write down your guesses, send them to the person who asked and start with the safe part.

## Questions for your next one-to-one

Pick one or two. Then listen, and write down the answer.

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
