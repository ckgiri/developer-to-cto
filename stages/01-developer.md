# Stage 1: Developer

[All stages](../README.md#find-your-stage) | [Stage 2: Senior Developer →](02-senior-developer.md)

> Only have half an hour this week? Pick a screen you use every day and find the code and the database table behind it. Write down what you did not understand, and ask someone about it tomorrow.

## What the job really is

Somebody describes a task, and you turn it into code that works for real people.
Most of your day goes into reading what others wrote before you, and only a small part into typing.
What your team needs from you is that things get finished, which means tested, reviewed, live, and looked at once more afterwards.

## What changes from before

There is no stage before this one, so compare it with the time when you learned to code on your own or in a course.

| When you were learning | As a Developer |
|---|---|
| You start with an empty folder | You start in the middle of something large that others built |
| It is done when it runs on your machine | It is done when people use it and it holds |
| Only you read your code | Somebody will have to change it when you are not there |
| Being stuck costs only your time | Someone may be waiting for you |
| You pick the tools | The tools are already there, and some of them are old |

What bothers most people in their first year is how slow they feel. You were quick at home, and now you need two days for a button. That is normal. You are learning a system that took other people years to build. Take notes about how things hang together, and you will notice after a few months that you have stopped asking where things are.

<!-- [CK STORY: your first months as a developer, something that confused you or broke, and what you learned from it] -->

## Skills to learn

### Tech

Stay with one language and one framework until you know them well, and let your team's choice decide which ones. Knowing a framework well means you can say what happens between a request arriving and a response leaving, and where errors go when they are not caught. That takes longer than the tutorial suggests. It is also the knowledge that carries over when you change jobs, because the next framework has to solve the same problems.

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

You do not need a new job or a side project for these. Pick one, tell your lead that you would like to try it, and leave the other two for later.

### 1. Own one feature from first request to release

Ask your lead for something small that you can take the whole way. A filter on a list or an extra email is big enough. What matters is that you are there from the first conversation until people use it.

Begin with the person who asked. Sit down with them for a quarter of an hour and let them show you what they do today. Then write down what they need in about five lines and send it to them. You will probably get a correction, and that correction has just saved you a day.

Build it, test it, get it through review, and be at your desk when it goes live. Then comes the part most people leave out: go back a week later. Look in the logs, or ask the person if it helped. Sometimes they have not used it at all, and finding out why will teach you more than the coding did.

**Done when:** it is live, you know that somebody uses it, and you can explain why it was needed.

### 2. Draw the map of your system

Choose one thing that a user does, such as placing an order, and follow it through the code. Start at the button and keep going until you reach the database, and then follow the answer back to the screen. Expect this to take a few afternoons. You will run into a service you have never heard of, and at least one place where you cannot see how the code gets from here to there.

Put it on one page. Boxes and arrows on paper are fine. Leave out the details and show the screens, the services, the tables and the systems outside your company.

Then take it to someone who has been there for years and ask, "What did I get wrong?" People enjoy this question. They will take your pen, and you will hear stories that are not written down anywhere. Put the corrected version where the team keeps its documents.

**Done when:** the next new colleague can find their way with your drawing.

### 3. Fix five small bugs and write down the cause

Every team has old bugs that are too small for anyone to care about. Pick five of them, in five different corners of the system if you can. It is a cheap way to see parts of the code that you would never get to otherwise.

The rule is that you may not change anything until you know the cause. This is annoying, because with some of them you will see a quick way to make the symptom disappear. Resist it. When you have understood the bug, write three lines about it: what the user saw, why it happened, and what you changed.

Once you have all five, read your notes in one go. Two of them may well have the same cause, perhaps dates, or empty values, or something that two people did at once. If so, you have found something your lead will want to hear about.

**Done when:** all five are live, and each one has a test that would fail if the bug came back.

## Common mistakes

**You stay stuck and say nothing.** This is the most common one, and it comes from a good place: you do not want to bother anyone. But your lead planned with your two days, and finds out on the evening of the second. An early "I am stuck" is a small problem. A late one moves the release.

**You ship code you cannot explain.** It may come from an AI tool, from a forum or from the file next door. It works, so you merge it. Then it breaks, and you are the person people ask. Go through it line by line before you submit it, and delete what you do not need. You will be surprised how often half of it can go.

**You collect frameworks.** A new one every month feels like progress, and you end up knowing the first chapter of ten books. Your team would get more from you if you knew the one you already use in depth.

**Your pull requests are too big.** Nobody reviews 2,000 lines well. They scroll, they get tired, they approve. If the feature is large, send the database change first, then the logic, then the screen. Google's guide for [change authors](https://google.github.io/eng-practices/review/developer/) has a good section on small changes.

**You say "done" when you mean "it runs on my machine".** Agree with your team on what the word means. Until then, say what is left.

**You laugh at the old code.** Everyone does it once. Then you find out that the person who wrote it is sitting next to you, or that the strange part handles a tax rule in one country. There is an old idea called [Chesterton's Fence](https://fs.blog/chestertons-fence/): do not take a fence down until you know why it was put up.

## A situation to think about

*This case is made up. There is no single right answer.*

You get a ticket: "Add a field for the VAT number to the customer form. Small task." You add the field, and it takes two hours. While testing, you notice that the invoice does not show the number, and that there is no check if the number is valid. The ticket says nothing about either.

You could close the ticket as written. You could build all three parts, which would take two more days that are not in the plan. Or you could spend five minutes on a message: the field is ready, the invoice does not show it yet, and there is no check. Which of these are needed for this release?

The third way is usually best, and the reason is worth remembering. You found something that the person who wrote the ticket did not know. The decision is theirs, but only if you tell them.

## Questions for your next one-to-one

If your lead asks how things are going and you always say "fine", the meeting is wasted. Bring one of these along instead.

- "Is there something in my last pull request that you would have done differently, and did not mention?"
- "Which part of the system should I get to know next, and who can show it to me?"
- "Could I take a small feature from the first conversation to the release?"
- "What do you wish I would ask you more often?"

## You are ready for the next stage when...

Go through the list with your last few months in mind. Tick a box only if a real example comes to you.

- [ ] You took a feature from the first request to production, and needed little help.
- [ ] You fixed a bug in a corner of the system that you had never seen before.
- [ ] The comments on your pull requests are about choices now, and rarely about mistakes.
- [ ] You noticed a missing case in a task before you started to write code.
- [ ] Your guesses for small tasks are usually close, and you say so early when they are not.
- [ ] You could draw your main system on a whiteboard and explain it.
- [ ] A colleague came to you because they were stuck, and left with an idea.

If most of them are ticked, go on to [Stage 2: Senior Developer](02-senior-developer.md). If not, begin with project 1, since it touches more of these boxes than the other two.

And if you are not sure that you want to lead anyone one day, you do not have to know that now. Nothing on this page will be wasted, whichever way you go.

## Use these with this stage

Start with the [self-assessment](../templates/self-assessment.md), and look only at the lines for stages 1 and 2. If you decide to do project 1, the [90-day growth plan](../templates/90-day-growth-plan.md) keeps you from losing sight of it. And if AI tools are part of your day, read the sections on daily work and on juniors in [using AI in your team](../topics/using-ai-in-your-team.md).

## Resources

- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) from MIT. Teaches the command line, Git and debugging, which many courses skip.
- [How to ask good questions](https://jvns.ca/blog/good-questions/) by Julia Evans. Helps you get useful answers without feeling bad for asking.
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/) by Chris Beams. Gives you simple rules that make your history readable.
- [The change author's guide to code review](https://google.github.io/eng-practices/review/developer/) from Google. Shows how to send changes that get reviewed faster.
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) by Ham Vocke. Explains which kinds of tests to write, with examples.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
