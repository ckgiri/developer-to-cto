# Stage 1: Developer

[All stages](../README.md#find-your-stage) | [Stage 2: Senior Developer →](02-senior-developer.md)

## In a hurry?

| | |
|---|---|
| **Your focus** | Finish small things completely |
| **Do this week** | Pick one screen you use every day. Find the code and the database table behind it. Note what you did not understand (30 minutes) |
| **Watch out for** | Being stuck for a day and telling nobody |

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

- **One language and one framework, properly.** Stay with the ones your team uses. Learn how errors, memory and requests work in them before you start another.
- **Debugging in steps.** Repeat the bug, read the whole error message, guess one cause, test that guess. Change one thing at a time.
- **SQL and your database.** Learn joins, indexes and how to see the plan of a slow query. This knowledge will still be useful if you change language.
- **Git beyond commit and push.** Learn to make small commits, write a message that says why, fix a merge conflict and undo a mistake.
- **Tests for the case that breaks.** Test the normal case, then an empty value, a wrong value and a repeated click.
- **Basic security.** Never put passwords in code. Never build SQL by joining strings with user input. Check on the server that this user may see this record.

### People

- **Ask for help with context.** Say what you want to do, what you tried, what happened and what you think is wrong. If you have been stuck for about an hour with no new idea, ask.
- **Take review comments well.** The comment is about the code. If you do not understand it, ask "Can you show me what you would do here?"
- **Say where you are without being asked.** "The form works. The email part is left. I expect to finish tomorrow." Two lines are enough.
- **Repeat the task back.** Before you start, say: "So when the user cancels, we keep the order and send no email. Correct?"

### Business

- **Know what your company sells and who pays.** If you cannot explain it to a friend in two sentences, ask someone in sales.
- **Know who uses your feature.** Ask: "Who will use this, and what do they do today without it?"
- **Notice the cost of a bug.** A wrong colour is annoying. A wrong invoice costs money and trust. Fix the second one first.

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

- **Staying stuck in silence.** You lose two days, and your lead finds out on the last one. Set a timer and ask when it ends.
- **Pasting code you cannot explain.** This goes for code from AI tools, from the web and from a colleague. If you cannot say what each part does, you cannot fix it at night. Read it, change it, test it, then use it.
- **Learning a new framework every month.** You will know the first chapter of ten things. Go deeper into the one you use at work.
- **Opening huge pull requests.** Nobody can review 2,000 lines well. Send the database change first, then the logic, then the screen.
- **Saying "done" too early.** "Done, but not tested" is not done. Say what is left.
- **Calling old code stupid.** You do not know the deadline or the limits it was written under. Ask why it is that way, then suggest a change.

## Questions for your next one-to-one

Pick one or two. Then listen, and write down the answer.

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
