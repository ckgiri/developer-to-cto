# Stage 4: Architect or Engineering Manager

[← Stage 3: Tech Lead](03-tech-lead.md) | [All stages](../README.md#find-your-stage) | [Stage 5: Head of Engineering →](05-head-of-engineering.md)

At this stage the path splits in two. Both sides can lead to Head of Engineering and CTO, and you can change sides later.

In a small company, one person often does both jobs. If that is you, read both paths and notice which half you keep putting off.

## In a hurry?

| | |
|---|---|
| **Your focus** | Architect: decisions that affect several teams. Manager: people and their results |
| **Do this week** | Look at your last two weeks in the calendar. Mark each hour as systems or people, then as gave energy or took energy (20 minutes) |
| **Watch out for** | Choosing a path for the title |

## What the job really is

**Architect:** You guide the technical choices that affect several teams.
You find the decisions that are expensive to undo and make sure they get enough thought.
You have little formal power, so you get things done by explaining well and being right often enough to be trusted.

**Engineering Manager:** You are responsible for the people in a team and for the results they produce together.
You hire, give feedback, settle conflicts and help each person grow.
You make sure the team has clear goals, enough time and few interruptions.

## Which path fits you?

Think about the last month and pick the answer that is more true.

| Question | Architect | Engineering Manager |
|---|---|---|
| Which problem do you think about in the shower? | Two systems that do not fit together | Two people who do not work well together |
| Which hour gave you energy? | Drawing a design with another team | A one-to-one where someone found their next step |
| Which task would you do first on Monday? | Read a design document | Prepare a difficult conversation |
| What would you miss most? | Being close to the technology | Being close to the team |
| What are you ready to accept? | People may ignore your advice | You may write no code for weeks |

If your answers are mixed, try the manager path for a while only if you are truly curious about people. A team suffers when its manager would prefer to be somewhere else.

<!-- [CK STORY: how you came to Solution Architect, whether you managed people at the same time, and which side felt more natural] -->

## What changes from Tech Lead

| As a Tech Lead | As an Architect | As an Engineering Manager |
|---|---|---|
| You guide one team | You guide choices across several teams | You are responsible for one or more teams |
| You see the result in weeks | You see the result in months or years | You see people grow over months |
| You decide and the team builds | You advise and the teams decide | You set goals and the team decides how |
| You review code | You review designs and risks | You review goals, workload and growth |
| You talk to your stakeholder | You talk to many teams and vendors | You talk to HR, finance and other managers |

## Skills to learn: Architect

### Tech

- **Boundaries.** Decide which team owns which data. If two teams write to the same table, every change needs both of them.
- **Quality needs as numbers.** Replace "it must be fast" with "95 of 100 searches answer in under one second with 200 users online". Ask the business which number it needs.
- **Planning for failure.** For each outside system, ask: "What does the user see when this is down for an hour?"
- **Moving off old systems in steps.** Replace one part at a time while the old system runs. Agree on the date when the old part is switched off.

### People

- **Advice before decisions.** Speak to the people who will build it and the people who will run it. Do this before the document is finished.
- **Drawings for different readers.** A director needs five boxes. A developer needs the details. Make two drawings.
- **Staying close to code.** Build a small part, join a review or take part in an incident every week or two. Your designs get worse when you lose touch.

### Business

- **Total cost.** Add up licences, hosting, the work to connect it, support and the cost of leaving later. See [build vs buy](../topics/build-vs-buy.md) for a worked example over three years.
- **Rules and contracts.** Know which laws and customer contracts limit where data is stored and how long you keep it. Ask a legal expert when you are unsure.

## Skills to learn: Engineering Manager

### Tech

- **Good questions about technology.** You do not need the best answer. Ask: "What is the riskiest part?" and "How will we know in week one that this is wrong?"
- **Reading how work flows.** Look at how long a change waits for review, testing and release. Waiting is often easier to cut than working time.

### People

- **Clear expectations.** Each person should be able to say what good work looks like in their role. Write it down and give examples.
- **Dealing with poor performance early.** Say what is missing, agree on what must change and by when, then meet every week. Involve HR early, and follow your local law.
- **Fair hiring.** Ask every candidate for a role the same main questions and score them before you discuss. Use the [hiring scorecard](../templates/hiring-scorecard.md).
- **Career talks.** Twice a year, talk only about the person's future. Ask: "What work do you want more of?"

### Business

- **Capacity.** Count real days. Five people minus holidays, support and meetings may leave you with the work of three. Plan with that number.
- **The cost of a person.** Learn what a team member costs in total, including taxes, equipment and tools. Ask finance to explain it.
- **Saying no with a reason.** "We can start this in May, or now if we stop the reporting work. Which do you prefer?"

## Three projects to do at your current job

Pick from your path. Curious about the other side? Do one from there too.

### 1. Architect: lead one decision that affects two teams

1. Find a choice that both teams keep working around, such as who owns customer data.
2. Talk to each team alone. Write down what they need and what they fear.
3. Write a [decision record](../templates/decision-record.md) with at least two real options.
4. Hold one meeting to decide. Visit both teams a month later to see what happened.

**Done when:** both teams follow the decision and can explain the reason for it.

### 2. Engineering Manager: run the full growth cycle for one person

1. Ask your manager if you can take responsibility for one person's growth, or for an intern.
2. Agree on one goal for three months, using the [90-day growth plan](../templates/90-day-growth-plan.md).
3. Find real work that trains that skill. Give feedback within a day or two of seeing it.
4. Write a fair, short review at the end. Ask your manager to check it before you share it.

**Done when:** the person can name what got better, and nothing in the review surprises them.

### 3. Both: shadow the other path for a month

1. Find someone on the other path, inside or outside your company.
2. Ask to see their normal week. Join two meetings if you may.
3. Do one of their tasks: comment on a design, or plan the team's capacity for a month.
4. Write down what gave you energy and what you avoided.

**Done when:** you can explain to a friend why you choose one path for now.

## Common mistakes

**As an Architect**

- **Designing alone and handing it over.** The team builds something else, because the design does not fit their reality. Bring one of their developers in from day one.
- **Making every decision yourself.** Teams wait for you. Write down which choices need you, such as new databases or shared data, and leave the others to them.
- **Copying a very large company.** Their design solves problems of their size. Ask what problem you have today.

**As an Engineering Manager**

- **Staying the best developer in the team.** You take the interesting work, and nobody gets your attention. Give that work to the team, and use the time for your people.
- **Being a friend first.** You put off bad news to keep the mood good. Kind and clear feedback early is easier to hear than a bad surprise in the yearly review.
- **Passing on every request from above.** The team gets five top priorities. Go back and ask which one comes first.

**On both paths**

- **Taking the role only for the title or the pay.** Ask your company if there is a senior technical path with equal pay. If you dislike the new job after a fair try, say so and move back.

<!-- [CK STORY: a mistake from your time as an architect or as a manager, with what you changed afterwards] -->

## Questions for your next one-to-one

Pick one or two. Then listen, and write down the answer.

- "Which of the two paths do you see me on, and what makes you think so?"
- "Can I try one part of the other role for a month?"
- "Architect: which decision between teams has been open for too long?"
- "Manager: who in the team needs more from me than they get?"

## You are ready for the next stage when...

Answer with a recent example for each line. If you have no example, it is not a yes yet.

**Architect**

- [ ] Teams ask for your view early, when they could have skipped you.
- [ ] A cross-team decision you led still makes sense after six months or more.
- [ ] You changed your mind in public because someone showed you a better way.

**Engineering Manager**

- [ ] You hired someone who does well, and you can say why you chose them.
- [ ] You handled poor performance or a conflict fairly and to the end.
- [ ] Someone in your team grew into a bigger role.

**Both**

- [ ] You have done some real work from the other path.
- [ ] You can explain a technical risk in terms of money, time or customers.
- [ ] A lead or a team works well without your daily input.

**Mostly yes?** Go to [Stage 5: Head of Engineering](05-head-of-engineering.md). You will need both halves there, so use the time before it to fill your weaker side.

**Mostly no?** Do the project for your path, then come back to this list.

**Happy here?** Both roles can be the last stop you want. Stage 5 has less design work and less time with each person.

## Use these with this stage

- [Decision record](../templates/decision-record.md): the main tool of an architect.
- [Hiring scorecard](../templates/hiring-scorecard.md): the main tool for your first hire.
- [Build vs buy](../topics/build-vs-buy.md): both roles get asked about it.
- [Money for tech people](../topics/money-for-tech-people.md): you will soon need the words.

## Resources

- [The Engineer/Manager Pendulum](https://charity.wtf/2017/05/11/the-engineer-manager-pendulum/) by Charity Majors. Makes the case for moving between both paths during your career. Contains strong language.
- [Staff archetypes](https://staffeng.com/guides/staff-archetypes/) from StaffEng. Describes four kinds of senior technical roles, so you can see which one your company needs.
- [Scaling the Practice of Architecture, Conversationally](https://martinfowler.com/articles/scaling-architecture-conversationally.html) by Andrew Harmel-Law. Shows how teams can make their own architecture decisions after asking for advice.
- [The C4 model](https://c4model.com/) by Simon Brown. Gives you a simple way to draw a system at different levels of detail.
- [Questions for our first 1:1](https://larahogan.me/blog/first-one-on-one-questions/) by Lara Hogan. Gives you a ready list for your first meeting with each person you manage.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
