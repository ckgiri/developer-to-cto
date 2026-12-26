# Stage 3: Tech Lead

[← Stage 2: Senior Developer](02-senior-developer.md) | [All stages](../README.md#find-your-stage) | [Stage 4: Architect or Engineering Manager →](04-architect-or-engineering-manager.md)

> Only have half an hour this week? Ask each person on your team, "What are you waiting for?" Then make one of those waits go away today.

## What the job really is

You answer for what the team ships, and most of it was written by somebody else.
People should know what comes next, why it matters and when it counts as done, and if they do not, that is yours to repair.
You still write code, but when a colleague is stuck, your own code waits.

In some companies the tech lead also looks after holidays, salaries and yearly reviews. In others, a manager does. Find out in your first week which kind you are, because half of the trouble in this role comes from two people who each thought that the other one was doing it.

## What changes from Senior Developer

| As a Senior Developer | As a Tech Lead |
|---|---|
| You solve the hardest problem | You choose who gets it, and help them |
| You have long mornings to code | Your day comes in pieces of 25 minutes |
| It was a good week if you shipped something | It was a good week if the team did |
| You point out a risk | You point it out, bring a plan and stay with it |
| You argue for the best technical solution | You choose one that this team can build and look after |

Nobody warns you about the evenings. You close the laptop after nine hours, and there is nothing you could show to anyone. No code, only conversations. But if three people got unstuck today because of you, that was a full day of work. It takes most people some months to believe it.

<!-- [CK STORY: a day or week early in your time as a lead when you wrote almost no code, and how you saw later that it was useful] -->

## Skills to learn

### Tech

The technical skill that changes most is how you cut up work. A task like "build checkout" looks harmless on a board and then sits there for three weeks, and you cannot tell if it is going well. Try to get to pieces of one to three days that each leave something you can see. "Save the delivery address and show it on the order page" is one of those. You will not manage it for everything, and that is fine. If a piece cannot be made smaller, it often means that someone needs to find something out first, so make the finding out its own task.

In reviews, move your attention to risk. Where could we lose data, let the wrong person in, or charge someone twice? Style can be left to a formatter, and names can be a friendly suggestion. If your team has no shared idea of what a review is for, borrow [Google's guide](https://google.github.io/eng-practices/review/) and cut it down to what fits you.

Start to write decisions down. You will be asked in eight months why you chose this payment provider, and you will not remember. Half a page is enough: what the problem was, what else you looked at, what you chose and why. There is a [template](../templates/decision-record.md) in this repo.

And find out how your system fails before it does. Could you say right now how you would notice an outage at 3 am, who would get the alert, and how you would go back to yesterday's version? If any of those answers is "I would ask Priya", you have found your next task.

### People

Handing over work is the skill that decides if you will enjoy this job. The usual mistake is to hand over the solution: change this file, add this check. The person does it and learns little, and you had to think it all through anyway. Hand over the problem along with its limits. Customers are getting two emails for each order. Please find out why and fix it by Thursday, and talk to me before you touch the queue. Then stay available, and stay out of it.

They will do some things in a way you would not have chosen. Ask yourself if it is wrong, or only different.

Feedback works best when it is small and soon. Do not save things up for a review meeting. Describe what happened and what it led to, then say what you would like next time, and keep it private. Lara Hogan's [feedback equation](https://larahogan.me/blog/feedback-equation/) gives you a structure to lean on while it still feels strange. The good things deserve the same care. "Nice work" is pleasant and forgettable. Telling someone that their clear error message saved support an hour is something they will repeat.

Meet each person alone, for half an hour every week or two. Let them bring the topics. If all you get is a status update, ask what is slowing them down, and then wait longer than feels comfortable. GitLab publishes [how it runs these meetings](https://handbook.gitlab.com/handbook/leadership/1-1/), including how to share an agenda.

In group meetings, notice who has not spoken. Some people think while they talk, and others need a day. If you send the question round the evening before and speak last yourself, you will hear things you would have missed.

### Business

Before a project starts, you should be able to say who it is for, what they will be able to do, and how you will know that it worked. If you cannot, go back and ask. It is an uncomfortable question for some stakeholders, because the true answer may be that someone important wanted it. It is still better to know.

You will be asked for dates. People are bad at this, all of us, and there is even a name for it: the [planning fallacy](https://en.wikipedia.org/wiki/Planning_fallacy). We tend to be too hopeful about our own work, even when we remember that the last project was late. So give a range, and name what makes it wide. Two to four weeks, and the open question is the bank's test system. When you know more, make the range smaller and tell people.

If a date is slipping, say it on the day you begin to suspect it. Waiting until you are certain takes away the time that others could have used. Come with choices: we can leave out the reports, or move the date by a week, or launch with a known gap. How to begin that conversation is described in [give bad news well](../topics/talking-to-the-ceo.md#give-bad-news-well).

Finally, leave the technical words at your desk. "We need to refactor the auth module" makes people nod and forget. Tell them that each login change takes a week today, and that you want to get it down to a day. Only say it if it is true, and be ready to show where the numbers come from.

## Three projects to do at your current job

You can do all three without having the title, provided that your manager knows about it. Doing the work first is also the most convincing way to ask for the role.

### 1. Hand over the thing only you can do

Imagine that you are away for two weeks and nobody can reach you. What stops? Write those things down. If the list is long, you may feel a little flattered, and you should also be worried.

Take one of them, and not the easiest. Write a guide of about a page. Then ask a teammate to do the job with nothing but the guide, while you sit next to them and keep your mouth shut. This will be uncomfortable. They will stop at a point that is obvious to you, because you left out a step that you no longer notice yourself doing. Write down each of those places, and correct the guide the same day.

The next time the task comes up, let them do it alone. They may do it more slowly than you, or in another order. Leave it.

**Done when:** a teammate has done it twice without asking you anything.

### 2. Lead one small project from start to finish

Two or three people, two to six weeks. Anything shorter does not have enough trouble in it to learn from, and anything longer is too much for a first attempt.

Before the start, write one page with the goal, the tasks, the risks, a range for the date, and a list of what you will not build. Show that last part to the person who asked for the project. If there is going to be an argument about it, you want to have it in the first week.

While it is running, send a short update every week, always on the same day. What is finished, what comes next, what worries you. Send it in the quiet weeks as well, so that people do not get nervous when they see one.

When it is live, get everyone together for an hour and ask what they would keep and what they would do differently. Ask about your own part too, and do not defend yourself.

**Done when:** it is in use, and somebody outside the team can tell you what it was for.

### 3. Fix one thing that slows the whole team

Ask each person what wastes their time every week. Ask them one by one, because in a group the first answer becomes everyone's answer. You will hear about slow tests, about waiting for reviews, about the release that takes a whole afternoon. Something will come up twice, and that is the one to take.

Now measure it for a week before you touch anything. It feels like a delay, but without it you will never be able to show that you made a difference, and you may find that the problem is smaller than it felt. Counting on a sheet of paper is good enough.

Then change one thing, give it two weeks, and measure again. If nothing got better, say so. You have ruled out an idea, and your team has seen that you look at results and not only at good intentions.

**Done when:** you can show your manager the numbers from before and after, whatever they say.

## Common mistakes

**You keep the hardest tasks.** It is natural. You are good at them, and they used to be the best part of your week. But the team waits for you, and the others never get the chance to become good at them. Give the next hard one away and pair on the first part.

**Your code is on the critical path.** You planned a full day for that feature. Then came two interruptions, an incident and a meeting that ran over. Now four people wait for your branch. Keep coding if you like it, but choose work that can wait until next week.

**You rewrite people in review.** If every pull request comes back with thirty comments, your team learns to write whatever you would have written, or stops trying. When the code works and it is safe, let it through. Mark small wishes as optional and mean it.

**You say yes in the room.** Someone senior asks if it can be ready by the end of the month, everyone looks at you, and you say yes. The team pays for that answer with its evenings. "I will talk to the team and tell you tomorrow" is a complete answer, and very few people will be upset by it.

**You put off the hard conversation.** One person is regularly late, or rude, or has stopped caring. You hope that it will pass. The others have noticed too, and they are watching what you do about it. Have the talk this week, in private, and start by asking what is going on. There may be a reason you do not know.

**You change everything in your first month.** New board, new meetings, new branch rules. Some of the old ways were there for a reason, and you do not know which ones yet. Listen for a few weeks and then fix the one thing that everybody complains about.

<!-- [CK STORY: one of these mistakes that you made yourself, what it cost and what you do now] -->

## A situation to think about

*This case is made up. There is no single right answer.*

It is Wednesday. The release is planned for Friday. Dev, who is the newest on the team, is stuck on the refund part and says it will be ready "tomorrow", which is also what Dev said yesterday. You wrote the payment code and could finish it tonight.

If you do, Friday is safe. Dev learns that being stuck means the lead takes over, and next time will wait a bit longer before saying anything. If you do nothing, you may miss Friday, and Dev has a miserable evening.

There is something in between. Sit with Dev for an hour, right now, with Dev at the keyboard. After that hour you will both know if Friday is realistic. If it is not, go to the product manager today and offer to release without refunds, with support doing them by hand for a week. That costs you an hour and an awkward message. You keep the release and you keep Dev's trust.

What makes this hard is that the bad option feels like helping.

## Questions for your next one-to-one

This one is with your own boss. You spend so much time asking others how they are doing that it is easy to forget to ask for yourself.

- "What do you expect from me that I am not doing yet?"
- "Which decisions are mine, and which ones do you want to hear about first?"
- "If we could finish only one thing this month, what should it be?"
- "What do the other teams say about working with us?"

## You are ready for the next stage when...

Try to remember a real case for each of these. If you have to think for a long time, leave the box empty.

- [ ] You were away for a week or more, and the team went on shipping.
- [ ] Your team can explain what it is building, and why, when you are not in the room.
- [ ] Somebody else is now good at a thing that only you could do before.
- [ ] You told someone something hard, and the two of you still work well together.
- [ ] A project was going to be late, and you said so early and brought options.
- [ ] A technical decision went against you, and you helped it to succeed.
- [ ] Other teams come and ask what you think of their plans.

If this looks good, go to [Stage 4](04-architect-or-engineering-manager.md), where the path divides. Were the puzzles between systems the best part of this year? Then read the architect's side first. If it was seeing somebody grow, begin with the manager's.

If there are still several empty boxes, take the first one and look for the project that fits it.

And you can also stay. A good tech lead is worth a great deal to any company, and there is no rule that says you have to want more.

## Use these with this stage

Offer to lead the next [incident review](../templates/incident-review.md). It is good practice in asking questions without blaming anyone. The page on [talking to the CEO](../topics/talking-to-the-ceo.md) works for any stakeholder, whatever their title. Read [hiring](../topics/hiring.md) before your first interview and not after it, and use the page on [AI](../topics/using-ai-in-your-team.md) to agree on half a page of rules with your team.

## Resources

- [The Definition of a Tech Lead](https://www.patkua.com/blog/the-definition-of-a-tech-lead/) by Pat Kua. Helps you agree with your boss on what your role covers.
- [Google's code review guide](https://google.github.io/eng-practices/review/). Gives you a clear list of what to look for in a review.
- [Being Glue](https://www.noidea.dog/glue) by Tanya Reilly. Shows how to share out the unseen work that keeps a team running, so it does not hurt one person's career.
- [Maker's Schedule, Manager's Schedule](https://www.paulgraham.com/makersschedule.html) by Paul Graham. Explains why one meeting can ruin a developer's afternoon, which helps you plan your team's week.
- [Architectural Decision Records](https://adr.github.io/). Explains what a decision record is and why teams keep them.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
