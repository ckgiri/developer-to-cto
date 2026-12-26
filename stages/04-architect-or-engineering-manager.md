# Stage 4: Architect or Engineering Manager

[← Stage 3: Tech Lead](03-tech-lead.md) | [All stages](../README.md#find-your-stage) | [Stage 5: Head of Engineering →](05-head-of-engineering.md)

At this stage the path splits in two. Both sides can lead to Head of Engineering and CTO, and you can change sides later.

In a small company, one person often does both jobs. If that is you, read both paths and notice which half you keep putting off.

> Only have half an hour this week? Go through the last two weeks in your calendar. Mark each hour as "systems" or "people", and then mark if it gave you energy or took it. The pattern says more than any career test.

## What the job really is

**As an architect,** you look after the technical choices that touch several teams.
Your eye is on the ones that will be expensive to undo, and you see to it that somebody has thought about them properly.
You can rarely give orders, so everything depends on whether people trust your judgement and understand what you say.

**As an engineering manager,** you are responsible for a group of people and for what they manage to do together.
You hire, you give feedback, you step in when two of them stop talking, and you help each one to get further.
The team should know what it is there for, and have the time and the quiet to do it.

## Which path fits you?

Think back over the last month, and be honest about what you enjoyed. What you ought to enjoy is not the question here.

| Question | Architect | Engineering Manager |
|---|---|---|
| What do you think about in the shower? | Two systems that do not fit together | Two people who do not get on |
| Which hour gave you energy? | Drawing a design with another team | A talk in which someone saw their next step |
| What would you do first on Monday? | Read a design document | Prepare a difficult conversation |
| What would you miss most? | Being close to the technology | Being close to the team |
| What could you live with? | People may ignore your advice | You may write no code for weeks |

If your answers go both ways, you are in good company. But do not go into management only to see what it is like. A team notices quite soon when its manager would prefer to be somewhere else, and it is the team that pays for the experiment. Try it only if you are truly curious about people.

<!-- [CK STORY: how you came to Solution Architect, whether you managed people at the same time, and which side felt more natural] -->

## What changes from Tech Lead

| As a Tech Lead | As an Architect | As an Engineering Manager |
|---|---|---|
| You guide one team | Several teams, on certain questions | One team or more, on everything |
| You see results in weeks | In months, sometimes years | In how people have changed since spring |
| You decide and the team builds | You advise and the teams decide | You set the goal and the team finds the way |
| You review code | You review designs and risks | You look at workload, goals and growth |
| You talk to your stakeholder | You talk to many teams and to vendors | You talk to HR, finance and other managers |

On both sides, the results come later than you are used to. A lead can point to a release on Friday. You may do something in March that turns out to have been right in November, and by then it has been forgotten that it was you. If you need quick feedback to stay happy, find yourself a small source of it.

## Skills to learn: Architect

### Tech

Most of an architect's work is about boundaries. Who owns the customer's address? If two teams write to the same table, then neither of them can change it alone, and every small wish turns into a meeting. When you look at a design, ignore the boxes for a moment and ask who has to talk to whom when something changes.

This is also why splitting a system into services is a bigger decision than it looks. Twilio Segment once ran more than 140 services for one part of its product. In [their own account](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices), three full-time engineers spent most of their time just keeping it alive, and the team went back to a single service. Shopify had the opposite starting point, one very large codebase, and [chose to keep it as one](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) while making the boundaries inside it strict. Both are worth reading in full, because each team explains what it was suffering from. That is the part to compare with your own situation.

Ask for numbers when people use words like fast, stable and secure. Fast for whom, and with how many people online? "95 of 100 searches answer within a second while 200 users are working" can be tested, and it can be argued about. The business usually needs less than the developers would like to build, though not always.

For each outside system you depend on, ask what the user sees when it is gone for an hour. A surprising number of designs have no answer. Michael Nygard's book [Release It!](https://pragprog.com/titles/mnee2/release-it-second-edition/) is full of ways in which systems drag each other down.

You will also inherit old systems that must go. Replace them one piece at a time, while the old one keeps running, which Martin Fowler calls a [strangler fig](https://martinfowler.com/bliki/StranglerFigApplication.html). Agree on the date when the old piece is switched off, and hold on to it. Without that date, you will simply have two systems.

### People

Nobody has to do what you say. That is the honest starting point for most architects, and it shapes how you work. Talk to the people who will build the thing and to those who will be woken up by it, and do it while the document still has gaps. People support what they helped to shape. They will also tell you about the nightly job that is not in any document.

Andrew Harmel-Law describes a way of working where any team may take an architecture decision, provided that it first asks the people affected and those with experience. He calls it the [advice process](https://martinfowler.com/articles/scaling-architecture-conversationally.html). Even if you do not adopt it, it is a good test of how much really has to go through you.

Draw for your reader. The director wants five boxes and one arrow in red. The developer wants to know which queue. The [C4 model](https://c4model.com/) is helpful here because it gives you separate drawings for separate distances, and [arc42](https://arc42.org/overview/) offers a ready outline if you need to write a whole system down.

Keep one hand in the code. A small feature, a review, a turn in an incident every week or two is enough. Architects who stop doing this keep recommending what worked when they last built something.

### Business

Learn to add up the real cost of a choice. The licence is the visible part. Then comes the work to connect it, the hosting, the person who looks after it, and one day the cost of getting out. The [build vs buy](../topics/build-vs-buy.md) page has a worked example over three years.

You also need to know which rules you are building under. Where may the data be stored, how long must you keep it, what did we promise in that contract with the large customer? You are not expected to be a lawyer. You are expected to ask one before the system is finished.

## Skills to learn: Engineering Manager

### Tech

You no longer need to have the best technical answer in the room, and trying to will get in your way. What you need are good questions. What part of this worries you most? If this is the wrong approach, how soon would we find out? A team that knows you will ask those starts to think about them before the meeting.

Learn to see waiting. Take one change that went live last week and write down its history: how long someone worked on it, and how long it sat in a queue for review, for testing, for a release day. In many teams the waiting is the larger part, and it is much easier to cut than the work.

### People

Everyone on your team should be able to tell you what good work looks like in their role. Ask them. If the answers are vague, that is your job and not theirs, so write half a page with examples and talk it through.

Sooner or later someone will not be doing well. New managers tend to wait, because they like the person and hope it will get better alone. Meanwhile the person gets no warning, and may well know that something is off. Tell them plainly what is missing. Agree on what has to change and by when, and then meet every week and really help. Bring in HR at the start, and check what the law in your country asks of you. Often it works out. When it does not, at least it did not come as a surprise.

Hiring will take more of your time than you expect. The main thing is to be fair and consistent: the same main questions for every candidate, with scores written down before you discuss. The [hiring page](../topics/hiring.md) and the [scorecard](../templates/hiring-scorecard.md) go into the details.

Twice a year, have a conversation with each person that is only about their future. No tickets. What kind of work would they like more of? Where do they want to be, even if it is somewhere else? You will not be able to offer everything, but you will know who to think of when an opportunity turns up.

### Business

Plan with the days you have. Five people sounds like five people, until you take away holidays, support, interviews, sick days and meetings. You may find that you have the time of three. If you know that number, you can say no with a straight face. If you do not, you will find it out in the last week of the project.

Ask finance what a person on your team costs in total. You need this for every conversation about hiring, tools or deadlines, and it makes a wasted week look quite different.

And practise saying no in a way that leaves the other person with a choice. We can start this in May, or we can start now and stop the reporting work. Which would you prefer? People are often reasonable when they can see what is on the scale.

## Three projects to do at your current job

The first project belongs to the architect's path and the second to the manager's. If you have not decided yet, start with the third.

### 1. Architect: lead one decision that affects two teams

Somewhere between two teams, there is a question that has been left open. Who owns the customer data? Which system decides the price? You can recognise it by the workarounds: both teams have built something to avoid talking about it.

Speak to each team by itself first. Ask what they need, and also what they are afraid of, since this second answer usually explains why nothing has happened. One team may expect to end up with all the work. Write down both sides in such a way that each would say, "Yes, that is our position."

Then put it into a [decision record](../templates/decision-record.md) with at least two options that you could live with. Hold one meeting to decide. If you have talked to everyone beforehand, it will be short and almost boring, and that is a good sign.

Go and visit both teams a month later. A decision that looked clear in the meeting often gets a new workaround by the third week.

**Done when:** both teams follow the decision, and people in each of them can explain why it was made.

### 2. Engineering Manager: run the full growth cycle for one person

Before you are responsible for six people, try it properly with one. Ask your manager if you may look after an intern or a newer colleague for three months, and tell that person what you are doing and why.

Agree on one goal together and write it into a [90-day growth plan](../templates/90-day-growth-plan.md). Your main job is then to find real work that trains the skill, which means that you will have to negotiate with other people for it. That is a large part of management, and it is rarely mentioned.

When you see something, good or bad, talk about it within a day or two. Keep a few notes with dates. You will need them, because at the end you write a short, fair review, and without notes you will only remember the last two weeks. Let your manager read it before you share it.

**Done when:** the person can say what they are better at now, and nothing in the review came as news to them.

### 3. Both: shadow the other path for a month

Find somebody who does the job you are unsure about. It can be a person in another company, if yours is too small. Ask them to show you an ordinary week from their calendar, and if you may sit in on two of their meetings. Choose ordinary ones. The big strategy workshop will give you the wrong idea.

Then do a piece of the work yourself. Comment on a design for another team, or work out what your team can really get done next month, with the holidays and the support duty taken off.

Take notes on your own reactions while it is going on. When did you forget the time? What did you put off until Friday? People tend to talk themselves into the job with the better title, and your notes will be more honest than your memory.

**Done when:** you can tell a friend which path you want for now, and why, without mentioning the title.

## Common mistakes

**As an architect**

The classic mistake is to design alone and then hand it over. The document is beautiful, and the team builds something else, because the document did not know about the nightly job. Bring one of their developers in on the first day.

The opposite also happens: every decision goes through you, and teams wait a week for an answer on something they could have settled at lunch. Write down which decisions need you. New databases, shared data, anything that leaves the company. Let the rest go, and accept that some of it will not be to your taste.

Then there is copying the giants. A company with thousands of engineers has problems you do not have, and it has people to run the solutions. Martin Fowler makes the case for starting with [a single application](https://martinfowler.com/bliki/MonolithFirst.html) even when you expect to grow.

**As an engineering manager**

Many new managers go on being the best developer in the team. It is comforting, since you know how to do it. The interesting work goes to you, and your one-to-ones get moved. Give that work to the team, and use the time for your people.

Another trap is wanting to be liked. You soften the bad news until the other person does not notice that it was bad news. Kim Scott's [Radical Candor](https://www.radicalcandor.com/our-approach) has a good name for this, "ruinous empathy", and a way out of it.

And do not pass every request from above straight on to the team. If they have five top priorities, they have none, and it was your job to go back and ask.

**On both paths**

Taking the role for the money or the title is understandable, and it tends to end badly. Laurence Peter joked in 1969 that people get promoted until they reach a job they cannot do. The [Peter principle](https://en.wikipedia.org/wiki/Peter_principle) is a joke with some truth in it: being good at one job says little about the next. Ask if your company has a senior technical path with the same pay. If you try a role and it makes you unhappy, say so, and go back. That is a normal thing to do.

<!-- [CK STORY: a mistake from your time as an architect or as a manager, with what you changed afterwards] -->

## A situation to think about

*This case is made up. There is no single right answer.*

The shop team and the warehouse team both keep a copy of the stock level. The numbers differ about once a week, and a customer buys something that is not there. Each team says that the other copy is wrong.

An architect would look for the owner. The warehouse knows what is on the shelf, so the number should live there, and the shop should ask for it. That is a good design. Now the shop depends on the warehouse system being up, and the warehouse team has just been given work that it did not ask for.

A manager would see two teams who have been blaming each other for a year. Even with the perfect design, they will argue about the interface. Perhaps the first step is one developer from each team, in one room, for a week, with the shared goal that no customer buys an empty shelf.

You need both. When you read this, which half did you think of first? That may be your answer to the question at the top of this page.

## Questions for your next one-to-one

Whoever you report to has seen people take both paths, and has an opinion about you that you may not have heard.

- "On which of the two paths do you see me, and what makes you think so?"
- "Could I try a part of the other role for a month?"
- If you lean towards architecture: "Which question between teams has been open for too long?"
- If you lean towards management: "Who on the team needs more from me than they are getting?"

## You are ready for the next stage when...

Take the list for your path, and then the one for both. As before, a box needs a real example.

**Architect**

- [ ] Teams come to you early, although they could have gone round you.
- [ ] A decision between teams that you led still makes sense six months later.
- [ ] Somebody showed you a better way, and you changed your mind in front of everyone.

**Engineering Manager**

- [ ] You hired somebody who is doing well, and you know why you chose them.
- [ ] You saw a conflict or a case of poor performance through to the end, and you were fair.
- [ ] Someone on your team has moved into a bigger role.

**Both**

- [ ] You have done a real piece of work from the other path.
- [ ] You can explain a technical risk as a matter of money, time or customers.
- [ ] A lead or a team gets on well without hearing from you every day.

If most of this is true, look at [Stage 5: Head of Engineering](05-head-of-engineering.md). You will need both halves there, so use the time until then to work on the weaker one. If it is not, do the project for your path and come back in a few months.

Both of these jobs are also a fine place to stop. In stage 5 you will design less, and you will have less time for each person. Not everyone would call that a promotion.

## Use these with this stage

For an architect, the [decision record](../templates/decision-record.md) is the daily tool, and for a manager the [hiring scorecard](../templates/hiring-scorecard.md) will come up sooner than expected. Everybody at this level gets asked about [build vs buy](../topics/build-vs-buy.md). And read the page on [money](../topics/money-for-tech-people.md) now, before you are tested on it.

## Resources

- [The Engineer/Manager Pendulum](https://charity.wtf/2017/05/11/the-engineer-manager-pendulum/) by Charity Majors. Makes the case for moving between both paths during your career. Contains strong language.
- [Staff archetypes](https://staffeng.com/guides/staff-archetypes/) from StaffEng. Describes four kinds of senior technical roles, so you can see which one your company needs.
- [Scaling the Practice of Architecture, Conversationally](https://martinfowler.com/articles/scaling-architecture-conversationally.html) by Andrew Harmel-Law. Shows how teams can make their own architecture decisions after asking for advice.
- [The C4 model](https://c4model.com/) by Simon Brown. Gives you a simple way to draw a system at different levels of detail.
- [Questions for our first 1:1](https://larahogan.me/blog/first-one-on-one-questions/) by Lara Hogan. Gives you a ready list for your first meeting with each person you manage.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
