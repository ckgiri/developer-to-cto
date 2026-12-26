# Stage 3: Tech Lead

[← Stage 2: Senior Developer](02-senior-developer.md) | [All stages](../README.md#find-your-stage) | [Stage 4: Architect or Engineering Manager →](04-architect-or-engineering-manager.md)

> Only have half an hour this week? Ask each person on your team, "What are you waiting for?" Then make one of those waits go away today.

## What the job really is

You answer for what the team ships, including the code you did not write.
You make sure everyone knows what to build next, why it matters and what "done" means.
You still write code, but unblocking other people comes first.

In some companies the tech lead also manages people: leave, salaries, performance reviews. In others, a manager does that. Ask your boss which one you are. Do it in your first week.

## What changes from Senior Developer

| As a Senior Developer | As a Tech Lead |
|---|---|
| You solve the hardest problem yourself | You decide who should solve it, and help them |
| You get long blocks of time to code | Your day is cut up by questions and meetings |
| A good week means your work shipped | A good week means the team's work shipped |
| You raise a risk | You raise it, suggest a plan and follow up |
| You argue for the best technical option | You choose an option the team can build and maintain |

The hardest part is that you may feel less useful. You will finish some days with no code written. If three people got unstuck because of you, that was a working day.

<!-- [CK STORY: a day or week early in your time as a lead when you wrote almost no code, and how you saw later that it was useful] -->

## Skills to learn

### Tech

The technical skill that changes most is how you cut up work. A task like "build checkout" looks harmless on a board and then sits there for three weeks, and nobody can tell if it is going well. Try to get to pieces of one to three days that each leave something you can see. "Save the delivery address and show it on the order page" is one of those. You will not manage it for everything, and that is fine. If a piece cannot be made smaller, it often means that someone needs to find something out first, so make the finding out its own task.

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

If a date is slipping, say it on the day you begin to suspect it. Waiting until you are certain takes away the time that others could have used. Come with choices: we can leave out the reports, or move the date by a week, or launch with a known gap.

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

**You keep the hardest tasks.** It is natural. You are good at them, and they used to be the best part of your week. But the team waits for you, and nobody else gets the chance to become good at them. Give the next hard one away and pair on the first part.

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

- "What do you expect from me that I am not doing yet?"
- "Which decisions can I make alone, and which do you want to hear about first?"
- "If we could finish only one thing this month, which one would you pick?"
- "What are other teams saying about working with us?"

## You are ready for the next stage when...

Answer with a recent example for each line. If you have no example, it is not a yes yet.

- [ ] You took at least a week off and the team kept shipping.
- [ ] Your team can explain what it is building and why, without you in the room.
- [ ] A teammate now does something well that only you could do before.
- [ ] You gave someone hard feedback, and you still work well together.
- [ ] You told a stakeholder about a late project early, and brought options.
- [ ] You agreed to a technical choice that was not your favourite, and helped it succeed.
- [ ] People from other teams ask for your view on their plans.

**Mostly yes?** Go to [Stage 4](04-architect-or-engineering-manager.md) and compare the two paths. If you enjoyed the system problems most, read the architect side first. If you enjoyed helping people grow, read the manager side first.

**Mostly no?** Pick the project above that matches your first empty box.

**Happy here?** You can stay. A good tech lead is valuable for a whole career.

## Use these with this stage

- [Incident review](../templates/incident-review.md): lead the next one.
- [Talking to the CEO](../topics/talking-to-the-ceo.md): the same order works for any stakeholder.
- [Hiring](../topics/hiring.md): read it before you join your first interview.
- [Using AI in your team](../topics/using-ai-in-your-team.md): agree on half a page of rules.

## Resources

- [The Definition of a Tech Lead](https://www.patkua.com/blog/the-definition-of-a-tech-lead/) by Pat Kua. Helps you agree with your boss on what your role covers.
- [Google's code review guide](https://google.github.io/eng-practices/review/). Gives you a clear list of what to look for in a review.
- [Being Glue](https://www.noidea.dog/glue) by Tanya Reilly. Shows how to share out the unseen work that keeps a team running, so it does not hurt one person's career.
- [Maker's Schedule, Manager's Schedule](https://www.paulgraham.com/makersschedule.html) by Paul Graham. Explains why one meeting can ruin a developer's afternoon, which helps you plan your team's week.
- [Architectural Decision Records](https://adr.github.io/). Explains what a decision record is and why teams keep them.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
