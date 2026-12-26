# Stage 1: Developer

[All stages](../README.md#find-your-stage) | [Stage 2: Senior Developer →](02-senior-developer.md)

> Only have half an hour this week? Pick a screen you use every day and find the code and the database table behind it. Write down what you did not understand, and ask someone about it tomorrow.

## What the job really is

You turn a task that someone else defined into working code.
You read far more code than you write, and most of it was written by other people.
Your main job at this stage is to become someone who finishes: tested, reviewed, released and checked.

## What changes from before

This is the first stage, so compare it with learning to code on your own or in a course.

| When you were learning | As a Developer |
|---|---|
| You start with an empty folder | You start inside a large codebase you did not write |
| It is done when it runs on your machine | It is done when real users have it and it works |
| Only you read your code | Others must read, fix and extend it |
| Being stuck costs only your time | Being stuck in silence delays other people |
| You pick the tools | You use the team's tools, even the old ones |

The hardest part is feeling slow. Everyone is slow in a codebase they do not know. Take notes on how things fit together, and each task will teach you a bit more of the map.

<!-- [CK STORY: your first months as a developer, something that confused you or broke, and what you learned from it] -->

## Skills to learn

### Tech

Stay with one language and one framework until you know them well, and let your team's choice decide which ones. Knowing a framework well means you can say what happens between a request arriving and a response leaving, and where errors go when nobody catches them. That takes longer than the tutorial suggests. It is also the knowledge that carries over when you change jobs, because the next framework has to solve the same problems.

Learn to debug on purpose. Many beginners change things until the error goes away, and then cannot say what fixed it. Try it slowly a few times: make the bug happen again, read the whole error message, write down one possible cause, then find a way to prove yourself wrong. Julia Evans has a short [debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) worth printing. Her first point is to inspect the bug before you try to squash it.

SQL deserves more of your time than most courses give it. You will meet a slow page sooner or later, and quite often the cause is a missing index or a query that runs once per row. Learn to read a query plan. [Use The Index, Luke](https://use-the-index-luke.com/) is free and written for developers, and the first chapters are enough to start.

With Git, get to the point where you are no longer afraid of it. Practise on a throwaway repo: make a conflict, solve it, lose a commit, find it again with `git reflog`. [Learn Git Branching](https://learngitbranching.js.org/) shows you what each command does to the tree, and [Oh Shit, Git!?!](https://ohshitgit.com/) is there for the bad days. Commit messages matter too. "Fix bug" tells the person reading it in two years nothing, and that person may be you.

For tests, start with the case that would embarrass you. What happens with an empty cart, a name with an apostrophe, a second click while the first request is still running? The normal case is usually fine, because you tried it by hand while you were building.

Some security habits have to start now, since they are hard to add later. Keep passwords and keys out of the code. Never build SQL by gluing user input into a string. And check on the server that this user is allowed to see this record, because hiding a button protects nothing. The [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) cover each of these in a few pages.

### People

Asking for help is a skill, and most people are never taught it. Compare these two messages:

> Hi, the import is not working, can you help?

> The supplier import stops at row 412 with "invalid date". The row has 31/02/2024 in it. I could skip bad rows or stop the whole file. I think purchasing would prefer to skip and get a list. Do you agree?

The second one can be answered in a minute from a phone. It also shows that you did your part. Watch out for a common trap: you ask how to do the thing you have already decided on, when the real question is one step earlier. People call this the [XY problem](https://xyproblem.info/).

How long should you try alone? About an hour without a new idea is a fair rule. Less, if someone is waiting for you.

Review comments will sting at first, particularly on code you were proud of. Give it ten minutes before you answer. If you do not understand a comment, say so and ask for an example. If you disagree, explain why once and then let the reviewer decide, unless it would break something.

Last, tell people where you are before they have to ask. A lead who has to chase you for news starts to worry about you, even when the work is going well.

### Business

Can you explain to a friend what your company sells, and who pays for it? If you get stuck, ask someone in sales or support to tell you about the last customer they spoke to. Twenty minutes of that will change how you read your tickets.

Then look at your own feature the same way. Somebody will use it at a desk or on a phone, probably in a hurry. What do they do today without it? Sometimes the answer is a spreadsheet that works quite well, and then your feature has to be better than the spreadsheet.

This helps you with priorities as well. A wrong colour is annoying. A wrong invoice can cost the company a customer. When both are on your list, you should not need a manager to tell you which one is first.

## Three projects to do at your current job

### 1. Own one feature from first request to release

1. Ask your lead for a small feature that you can take the whole way.
2. Talk to the person who asked for it. Write down in five lines what they need.
3. Build it, test it, get it reviewed and be there when it goes live.
4. A week later, check the logs or ask a user if it works for them.

**Done when:** it is live, you have checked that people use it, and you can explain why it was needed.

### 2. Draw the map of your system

1. Pick one user action, such as "place an order".
2. Follow it through the code from the click to the database and back.
3. Draw it on one page: screens, services, tables, outside systems.
4. Ask a senior developer to correct it. Add it to the team's documents.

**Done when:** the next new person on your team can use your drawing.

### 3. Fix five small bugs and write down the cause

1. Choose five old, small bugs in different parts of the system.
2. For each one, find the real cause before you change any code.
3. Write three lines: what users saw, what caused it, how you fixed it.
4. Look for a pattern. Do two of them have the same cause?

**Done when:** all five are live, each with a test that would catch the bug if it came back.

## Common mistakes

**You stay stuck and say nothing.** This is the most common one, and it comes from a good place: you do not want to bother anyone. But your lead planned with your two days, and finds out on the evening of the second. An early "I am stuck" is a small problem. A late one moves the release.

**You ship code you cannot explain.** It may come from an AI tool, from a forum or from the file next door. It works, so you merge it. Then it breaks, and you are the person people ask. Go through it line by line before you submit it, and delete what you do not need. You will be surprised how often half of it can go.

**You collect frameworks.** A new one every month feels like progress, and you end up knowing the first chapter of ten books. Your team would get more from you if you knew the one you already use in depth.

**Your pull requests are too big.** Nobody reviews 2,000 lines well. They scroll, they get tired, they approve. If the feature is large, send the database change first, then the logic, then the screen. Google's guide for [change authors](https://google.github.io/eng-practices/review/developer/) has a good section on small changes.

**You say "done" when you mean "it runs on my machine".** Agree with your team on what the word means. Until then, say what is left.

**You laugh at the old code.** Everyone does it once. Then you find out that the person who wrote it is sitting next to you, or that the strange part handles a tax rule in one country. There is an old idea called [Chesterton's Fence](https://fs.blog/chestertons-fence/): do not take a fence down until you know why it was put up.

## A situation to think about

*This case is made up. There is no single right answer.*

You get a ticket: "Add a field for the VAT number to the customer form. Small task." You add the field, and it takes two hours. While testing, you notice that the invoice does not show the number, and that nobody checks if the number is valid. The ticket says nothing about either.

You could close the ticket as written. You could build all three parts, which would take two more days that nobody planned. Or you could spend five minutes on a message: the field is ready, the invoice does not show it yet, and there is no check. Which of these are needed for this release?

The third way is usually best, and the reason is worth remembering. You found something that the person who wrote the ticket did not know. The decision is theirs, but only if you tell them.

## Questions for your next one-to-one

- "Which part of my last pull request would you have done differently?"
- "Which part of the system should I learn next, and who knows it best?"
- "Is there a small feature I could take from the first talk to the release?"
- "What do you wish I asked you more often?"

## You are ready for the next stage when...

Answer with a recent example for each line. If you have no example, it is not a yes yet.

- [ ] You took a feature from request to live with little help.
- [ ] You fixed a bug in a part of the system you had never seen before.
- [ ] Your review comments are mostly about choices, and rarely about errors.
- [ ] You found a missing case in a task before you started to code it.
- [ ] Your estimates for small tasks are usually close, and you warn people when they are not.
- [ ] You can explain how your main system works on a whiteboard.
- [ ] A teammate has asked for your help, and you got them moving again.

**Mostly yes?** Go to [Stage 2: Senior Developer](02-senior-developer.md).

**Mostly no?** Start with project 1. It covers more of these boxes than the other two.

**Not sure you want to lead one day?** You do not have to decide now. Every skill on this page is useful on any path.

## Use these with this stage

- [Self-assessment](../templates/self-assessment.md): score only the lines marked Stage 1 and Stage 2.
- [90-day growth plan](../templates/90-day-growth-plan.md): use it for project 1.
- [Using AI in your team](../topics/using-ai-in-your-team.md): read the parts on daily work and juniors.

## Resources

- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) from MIT. Teaches the command line, Git and debugging, which many courses skip.
- [How to ask good questions](https://jvns.ca/blog/good-questions/) by Julia Evans. Helps you get useful answers without feeling bad for asking.
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/) by Chris Beams. Gives you simple rules that make your history readable.
- [The change author's guide to code review](https://google.github.io/eng-practices/review/developer/) from Google. Shows how to send changes that get reviewed faster.
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) by Ham Vocke. Explains which kinds of tests to write, with examples.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
