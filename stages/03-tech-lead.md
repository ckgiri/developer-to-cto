# Stage 3: Tech Lead

[← Stage 2: Senior Developer](02-senior-developer.md) | [All stages](../README.md#find-your-stage) | [Stage 4: Architect or Engineering Manager →](04-architect-or-engineering-manager.md)

## In a hurry?

| | |
|---|---|
| **Your focus** | Get the whole team moving |
| **Do this week** | Ask each teammate one question: "What are you waiting for?" Remove one of those waits today (30 minutes) |
| **Watch out for** | Taking the hardest tasks yourself |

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

- **Split work into small pieces.** Aim for tasks that take one to three days. "Build checkout" is too big. "Save the delivery address and show it on the order page" is a task.
- **Review for risk first.** Look at data loss, security and wrong behaviour before names and style. Let a formatter handle style.
- **Write decisions down.** When a choice is hard to undo, such as a database or a payment provider, write half a page: the problem, the options, the choice and the reason. Use the [decision record](../templates/decision-record.md).
- **Know how your system fails.** You should be able to say how you would notice an outage, who gets the alert and how to roll back the last release.

### People

- **Hand over the problem and the limits.** Say: "Customers get two emails per order. Please find out why and fix it by Thursday. Ask me before you change the queue." Then let them choose how.
- **Give feedback early and in private.** Say what happened, what it caused and what you want next time. "The release went out without a test for refunds. Support got complaints. Next time, please add the test before you ask for review."
- **Hold regular one-to-ones.** Thirty minutes every one or two weeks is a good start. Ask: "What is slowing you down?" and "What should I do differently?"
- **Get quiet people heard.** Ask for written comments before the meeting, or ask each person in turn. Speak last yourself.

### Business

- **Know why each project exists.** Finish this sentence before work starts: "We are doing this so that [who] can [do what], and we will know it worked when [what changes]."
- **Give estimates as a range, with the reason.** "Two to four weeks. The unknown part is the bank's test system. I will know more on Friday."
- **Give bad news early.** Tell people as soon as you think a date is at risk, and bring options: cut a feature, move the date or accept a known risk.
- **Explain without tech words.** Replace "we need to refactor the auth module" with "each login change takes us a week, and after this work it should take a day". Use your own real numbers.

## Three projects to do at your current job

You can do all three before you have the title. Tell your manager first.

### 1. Hand over the thing only you can do

1. List the tasks that would stop if you took two weeks off.
2. Pick one. Write a one-page guide for it.
3. Ask a teammate to do the task using only the guide. Watch, stay quiet and note where they get stuck.
4. Fix the guide. Let them do it alone next time.

**Done when:** a teammate has done the task twice without asking you.

### 2. Lead one small project from start to finish

1. Pick work that needs two or three people and takes two to six weeks.
2. Write one page: the goal, what you will not build, the tasks, the risks and the date range.
3. Send a short update every week: what is done, what is next, what is at risk.
4. After release, ask the team what to keep and what to change.

**Done when:** it is live, and someone outside the team can say what it was for.

### 3. Fix one thing that slows the whole team

1. Ask each teammate: "What wastes your time every week?"
2. Pick one answer that comes up more than once, such as slow tests, long waits for review or manual releases.
3. Measure it for a week before you change anything.
4. Make one change. Measure again after two weeks.

**Done when:** you can show the before and after numbers to your manager, even if the change did not work.

## Common mistakes

- **Taking the hardest tasks yourself.** The team waits for you, and nobody else learns. Try this: give the hard task to someone else and pair with them on the first part.
- **Putting yourself on the critical path.** Your day will be interrupted, so tasks with a tight deadline will slip. Pick work that can wait a day.
- **Rewriting other people's code in review.** They stop trying. If it works and it is safe, let it pass. Mark small wishes as "optional".
- **Saying yes to every date.** The team pays for it with late nights. Say: "I will check with the team and answer by tomorrow."
- **Avoiding a hard talk.** A small problem with one person becomes a problem for the whole team. Talk to them this week, in private.
- **Changing everything in the first month.** You do not yet know why things are the way they are. Listen first, then change one thing.

<!-- [CK STORY: one of these mistakes that you made yourself, what it cost and what you do now] -->

## Questions for your next one-to-one

Pick one or two. Then listen, and write down the answer.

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
