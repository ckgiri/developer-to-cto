# Stage 5: Head of Engineering

[← Stage 4: Architect or Engineering Manager](04-architect-or-engineering-manager.md) | [All stages](../README.md#find-your-stage) | [Stage 6: CTO →](06-cto.md)

> Only have half an hour this week? Write down the last five decisions that people brought to you. Mark the ones a lead could have made without you. Then tell those leads that next time, they should.

## What the job really is

You run the whole engineering department, with its people, its budget and the promises it has made to everybody else.
Nearly everything you achieve, you achieve through your leads, so choosing them and helping them to grow is the centre of the job.
If you do it well, several teams can deliver without asking you first.

It may be called Head of Engineering, Engineering Director or VP of Engineering. In a small company there is no such title, and the CTO does all of this as well.

## What changes from Architect or Engineering Manager

| Before | As a Head of Engineering |
|---|---|
| You know what each person is working on | You know your leads well, and the others through them |
| You solve the problem on your desk | You ask why this sort of problem keeps landing there |
| You work with the budget you are given | You propose it, and defend it |
| You hire for one team | You think about which roles will be missing next year |
| You protect your own team | You may have to take someone away from a team you like |
| Bad news reaches you directly | It reaches you late, unless you have made it safe to tell you |

The distance is hard to get used to. You walk into a room and the conversation changes. People prepare before they speak to you, and what you hear has been polished on the way. Nobody is lying to you. But if you do not go looking for the unpolished version, you will be the last to know.

<!-- [CK STORY: a time you found out late about a problem in a team, why nobody had told you, and what you changed] -->

## Skills to learn

### Tech

You need a strategy that people can use, and it should fit on a page. Most of the effort goes into leaving things out. If the document says that you will improve quality, speed, security and the user experience, it cannot be used to turn anything down. Will Larson's advice in [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) is to look at five design documents your teams have already written, and pull out what they have in common. That gives you a strategy people recognise. The [template](../templates/one-page-tech-strategy.md) here has a filled-in example.

Track a few delivery numbers, and be careful with them. How often do you release, how long does a change take to go live, how often does a release cause trouble, and how long until it is fixed? [DORA](https://dora.dev/guides/dora-metrics/) explains these well, along with the ways people misuse them. Look at each team over time. As soon as you put two teams side by side on a slide, they will start to look after the number, and this has a name as well: [Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law).

Agree on a small set of things that every team does the same way. Logins, secrets, backups, releases and alerts are good candidates, because a mistake there hurts everyone. For the rest, let teams differ. You will be tempted to standardise more, since it looks tidy from where you sit.

Incidents need a system too. Who is on call, who leads, who writes to the customers, and what happens in the week after? If the same person is woken up every time, you have a problem that will soon become a resignation. Google's chapter on [being on call](https://sre.google/sre-book/being-on-call/) is worth reading for how seriously it takes the load on people.

### People

Your leads are now your main work. In your meetings with them, ask who in their team they are worried about, and which decision they are putting off. Help them think. Try hard not to solve it for them, even when you can see the answer, because next month there will be another one and you will not be there.

You also need to hear from the people one level down, or you will only ever get the edited version. Talk to each of them a few times a year. Ask what slows them down. Take themes back to the lead and never names, since a single slip here will end the honesty for a long time. DORA's research on [team culture](https://dora.dev/capabilities/generative-organizational-culture/) builds on the work of Ron Westrum, who studied how information moves inside organisations, and what happens to the people who bring bad news. Ask yourself what happens to them in yours.

How you cut up the teams will shape what they build. Melvin Conway noticed this in the 1960s, and Martin Fowler's page on [Conway's law](https://martinfowler.com/bliki/ConwaysLaw.html) explains why you are unlikely to beat it. If every feature needs three teams, more meetings will not help. Change what the teams own. [Team Topologies](https://teamtopologies.com/key-concepts) gives you useful words for that discussion.

Write a simple career ladder before you need it. Half a page per level with examples from your own company will do. Without one, pay and promotion follow whoever asks most confidently, and it takes years to repair. [Engineering Ladders](https://www.engineeringladders.com/) is a good model to borrow from.

At some point you will have to let someone go. Get advice from HR and a lawyer first. If the person is surprised, something went wrong in the months before. Be short, be clear, do not argue about the past, and give them their dignity on the way out. The people who stay are watching, and they will remember how you did it.

### Business

You will own a budget. The first one is intimidating, and then you discover that it is mostly a list: people, cloud, tools, outside help and training, month by month. Mark what is fixed and what you could stop. Somebody will ask what happens if you get a tenth less, so work it out before they do. The page on [money](../topics/money-for-tech-people.md) covers the vocabulary.

Be ready to show where the time goes. Other departments see the features, and nothing else. If a third of the work is keeping things running, they should hear that from you, with real figures from your own task list.

When you promise something, the whole department has promised it. Check with the leads first. Give one answer to everybody, and when it changes, tell everybody on the same day. Few things cost you more trust than sales and support hearing different dates.

Keep a list of your vendors with the end date and the notice period of each contract. It is dull, and it will save you from paying another year for a tool that is never opened.

## Three projects to do at your current job

You can do these as a manager or as an architect, if your boss is willing to share some numbers with you. Asking for them is already a useful conversation.

### 1. Write the one-page tech strategy

Go and see five people who are not in engineering. Ask them what they need from you this year, and what worries them about you. The second question will be met with a polite silence. Wait. What comes after it is what you came for.

Then ask each of your leads about the biggest risk and the biggest waste in their area. You will hear things that do not fit together, and some of them cannot all be done. Choosing between them is the actual work here, and nobody can do it for you.

Put the result on one page with the [template](../templates/one-page-tech-strategy.md): where you are, no more than three priorities, how you will measure them, and what you will leave alone. Take the draft back to the people you asked. They will look for their own point first, so be ready to explain why it is missing.

From then on, bring the page along whenever you have to choose something, at least once a month.

**Done when:** one of your leads has turned something down and used the page to explain it.

### 2. Build next year's engineering budget

Ask finance for the costs of the last twelve months, and sort them into people, cloud, tools and outside help. This alone will take longer than you think, since the names in the accounts were not chosen for you. Make a friend in finance. You will need one every year.

As you go through the list, you will find a tool that no one remembers buying. Ask the teams before you cancel it, because it may turn out to run something at night.

Then prepare three versions: the same money as this year, a little less, and a little more. For each one, write what the company would get or lose, in words that the head of sales would understand. The version with less money is the one to do most carefully. If you ever need it, you will need it quickly.

Go through the whole thing with your friend in finance before you present it. Better that they find the mistake.

**Done when:** you have presented it and could answer the questions about cost yourself.

### 3. Change one habit across all teams

Look for a problem that you see in several teams, such as releases that everyone dreads, or incidents that come back. Your first idea will be to write a rule and send it to everyone. People will read it, agree with it, and carry on as before.

Try it with one team instead, one that is already unhappy about the problem. Work out a fix with them and give it a month. Then ask that team to show the others what they did, in their own words and with the parts that went wrong. A developer who says "we hated the first week" is far more convincing than you are.

Offer your help to the next team that is curious. Write the habit down once two or three teams have it. By then you will know which half of your original idea was unnecessary.

**Done when:** a team that was not part of the test has started to do it without being pushed.

## Common mistakes

**You go around your leads.** Something is urgent, you know exactly who could fix it, so you write to that developer directly. It works. The lead finds out in the afternoon, and has just learned what their role is worth. Go to the lead, even if it costs you an hour.

**You hire your way out of a planning problem.** New people need months, and they need them from the colleagues who are already busy. Fred Brooks wrote in 1975 that adding people to a late software project makes it later, and [Brooks's law](https://en.wikipedia.org/wiki/Brooks%27s_law) is still quoted because it keeps happening. Count how many projects are running at the same time. Stop two.

**You reorganise again.** The new structure solves a real problem and creates three that you will discover by spring. Before you do it, write down the one problem you want to fix, and ask if a smaller change would do. Larson's piece on [durably excellent teams](https://lethain.com/durably-excellent-teams/) argues for patience with teams that are on the right path.

**You turn a number into a target for people.** Count tickets, and you will get more tickets.

**You promote your best developer into management because it is the only reward you have.** Now you have one unhappy manager and no best developer. Offer a trial period with an agreed way back, and create a senior role that involves no staff.

**You keep problems from the CEO.** You want to fix it first. Then a customer mentions it at dinner. Use the steps in [give bad news well](../topics/talking-to-the-ceo.md#give-bad-news-well).

<!-- [CK STORY: a hiring, promotion or team change that went wrong, and the check you use now] -->

## A situation to think about

*This case is made up. There is no single right answer.*

You have three teams. One of them, let us call it billing, has missed three dates in a row. The lead, Tomas, is respected and works long hours. The CEO asks you if Tomas is the right person.

Before you answer, find out what billing was asked to do in that time. In our case, there were eleven requests from four departments, and Tomas said yes to all of them, because he was never told that he may say no. His people are tired. Two of them have started to answer recruiters.

You could replace Tomas. The new lead would get the same eleven requests. You could give him two more developers, and he would spend the next months training them. The slower answer is to sit down with him, choose three of the eleven, and go to the four departments yourself to explain the other eight. After that you will find out quite quickly if Tomas is the right person, since you will have taken away the reason he could not show it.

Then ask yourself why you did not see the eleven requests before the CEO asked.

## Questions for your next one-to-one

Take one of these to the CTO, the CEO, or whoever you report to. They are not comfortable, and that is why the answers are worth having.

- "Which promise from engineering do you trust the least at the moment?"
- "If we had a tenth less money, what would you protect first?"
- "What do you hear about my teams that probably does not reach me?"
- "Which of my leads could do my job one day, and what is still missing?"

## You are ready for the next stage when...

By now you know how this works. No example, no tick.

- [ ] Your leads take most decisions without you, and you would have agreed with most of them.
- [ ] You planned a budget and stayed close to it, or you said early why you would not.
- [ ] You ended a project that was going nowhere, and explained it to the people on it.
- [ ] Somebody could do your job for a month, and you know who.
- [ ] Other departments ask for your opinion on things that have nothing to do with technology.
- [ ] You can explain how your company earns its money, and what could threaten that.
- [ ] You made a decision that was good for the company and unpopular in engineering.

If you have most of them, read [Stage 6: CTO](06-cto.md). If the gaps are mostly about people, spend the next months with your leads. If they are about money, begin with the budget project.

Perhaps you find that you like running the department more than thinking about where it should go. Some companies have a CTO and a VP of Engineering side by side for exactly this reason, and the second of these may suit you far better.

## Use these with this stage

Before you write your own [one-page tech strategy](../templates/one-page-tech-strategy.md), read the filled-in example in the template. The page on [money](../topics/money-for-tech-people.md) will help you with the budget. Give all your leads the same [hiring process](../topics/hiring.md), so that a candidate meets one company and not four, and agree on one format for the [incident review](../templates/incident-review.md).

## Resources

- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) by Will Larson. Shows how to build a strategy from decisions your teams have already made.
- [Sizing engineering teams](https://lethain.com/sizing-engineering-teams/) by Will Larson. Gives you a starting point for how big teams should be and when to split them.
- [DORA's software delivery metrics](https://dora.dev/guides/dora-metrics/). Explains the delivery numbers worth tracking and how they get misused.
- [Conway's Law](https://martinfowler.com/bliki/ConwaysLaw.html) by Martin Fowler. Explains why your team structure ends up in your software.
- [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/) from Google's SRE book. Shows how to learn from incidents without blaming people.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
