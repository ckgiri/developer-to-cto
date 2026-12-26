# Stage 6: CTO

[← Stage 5: Head of Engineering](05-head-of-engineering.md) | [All stages](../README.md#find-your-stage)

> Only have half an hour this week? Ask your CEO which three things must go right this year. Then hold your project list next to the answer.

## What the job really is

You decide how technology helps the company earn money, save money and stay out of trouble.
You are part of the leadership team first, and the voice of engineering second.
You make a small number of big decisions with incomplete information, and you live with the results.

## The job depends on the company

| Company | What often fills the week |
|---|---|
| Startup, a handful of people | Writing code, talking to users, choosing the first tools, hiring the first developers |
| Small company, around 20 people | Leading the team, client or sales meetings, budgets, architecture, some code |
| Medium company, with several teams | Working through leads, planning with other departments, security, large contracts |
| Large company | Strategy, the board, company-wide risk, partners, choosing senior leaders |

A person who does well in one row may be unhappy in another. Before you accept a CTO job, ask: "What must be different one year from now because you hired me?"

<!-- [CK STORY: what a normal week looks like for you as CTO of a company of about 20 people] -->

## What changes from Head of Engineering

| As a Head of Engineering | As a CTO |
|---|---|
| You ask "Are we building it well?" | You ask "Are we building the right thing at all?" |
| You plan a quarter or a year | You also think two or three years ahead |
| Your main group is your leads | Your main group is the CEO and the other leaders |
| You defend the engineering budget | You help decide the budget of the whole company |
| You carry delivery risk | You also carry security, legal and supplier risk |
| Your boss knows how engineering works | Your boss may not, so you have to explain it |

The hardest part is that few people will tell you that you are wrong. Your team is careful around you, and your CEO may not know the technology. Find two or three CTOs outside your company to talk to.

## Skills to learn

### Tech

Your main technical decision is what to own. Build the part that makes customers choose you, and be reluctant about everything else. This sounds simple until you look at what your teams are really working on. Many companies have a home-made version of something they could rent, looked after by one person who would rather be doing something else. The page on [build vs buy](../topics/build-vs-buy.md) helps you do the sum.

The answers change over time. 37signals, the company behind Basecamp, spent years in the cloud and then [decided to leave it](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0). Its co-founder David Heinemeier Hansson wrote that they were paying more than half a million dollars a year for database and search services alone for one product. The same post says the cloud was the right place when 300,000 people signed up within three weeks. Read it for how they reasoned with their own numbers. Your numbers will be different.

Know your worst risks by name. Data loss, a break-in, a supplier that disappears, the one person who understands the invoicing. Each needs an owner and a next step. If you want an outside view of what the basics are, the [CIS Controls](https://www.cisecurity.org/controls) are a well-known list to check yourself against.

Then go and look, because a risk that is "handled" on paper may not be. In January 2017 an engineer at GitLab, trying to fix a replication problem, deleted the data directory of the wrong database server. When the team went for the backups, the storage bucket was empty. The backup job had been failing because of a version mismatch, and nobody knew. GitLab published [the whole story](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/), which took courage. After you have read it, ask someone to restore your latest backup on a new machine while you watch.

With new technology, be calm and curious. Give it a small budget, an end date and one question it has to answer. That goes for AI too, and there is [a page on it](../topics/using-ai-in-your-team.md).

### People

Your relationship with the CEO decides more about your success than your architecture does. Find out early what they want to hear at once, what can wait, and which decisions are yours alone. If you have never spoken about that last one, you probably disagree about it. [Talking to the CEO](../topics/talking-to-the-ceo.md) has some ways to begin.

Departments will want different things from you in the same week. Sales has a date, support has a list of bugs, finance would like you to spend less. If you settle each of these in a separate conversation, you become the person who broke three promises. Put it all on one list, get them into one room, and let them see each other's needs.

Hire leaders who are better than you at something that matters. It is uncomfortable for a while. If process bores you, find somebody who enjoys it, and then let them have it.

You will also have to repeat yourself far more than seems reasonable. By the time you are sick of your own strategy, some people are hearing it for the first time. Say it in meetings and in writing. Say it most of all when you turn something down, because that is when people find out if you meant it.

### Business

Ask your finance colleague to go through the company's own reports with you, line by line: the income statement, the balance sheet and the cash flow statement. An hour with your real numbers is worth more than a course. If you want to prepare, this overview of the [three financial statements](https://corporatefinanceinstitute.com/resources/accounting/three-financial-statements/) shows how they connect. The one thing to take with you is that a company can make a profit and still run out of cash.

Translate for the others. A request like "we need single sign-on" goes nowhere. "It takes about 20 days, and without it we cannot sign customers who demand it, and sales has three of those waiting" gets a decision in five minutes. Use your own figures, and leave them out if you do not have any.

Speak to customers. One a month is enough to keep you honest. Do not present anything. Ask what they do on a normal day and what they would miss if your product were gone.

And read the contracts before they are signed, together with a lawyer. Someone will promise 99.99 percent uptime because it looks good on the page. That is less than an hour of downtime in a whole year, and it is your team that has to deliver it.

If your company has a board, you will be invited sooner or later. Sequoia's notes on [preparing a board deck](https://articles.sequoiacap.com/preparing-a-board-deck) show what the other people in that room expect.

## Three projects to do in your current job

These work in your first months as CTO, and also later when you feel stuck in daily work. Close to the role but not in it yet? Ask your CTO if you can do one of them together.

### 1. Agree on three priorities with your CEO

1. Ask your CEO: "What are the three things this company must get right this year?" Write down their words.
2. Under each one, write what technology must do for it, and what you need.
3. List the current projects that support none of the three. Suggest which to stop.
4. Share the result with the whole company on one page. Look at it together every month.

**Done when:** you and your CEO, asked separately, name the same three priorities.

### 2. Write the technology risk list

1. Ask your leads: "What could stop us from working for a week?"
2. For each risk, write how likely it is, how bad it would be, who owns it and the next step.
3. Test one of them for real, such as restoring a backup on a new server.
4. Show the top five to the leadership team. Ask which ones the company accepts, and note the answer.

**Done when:** every top risk has an owner, and one test has shown you something you did not know.

### 3. Prepare the person who could replace you

1. List the decisions only you make today.
2. Pick one person, or two, who could take some of them.
3. Hand over one real decision each month. Agree on the limits, then support their choice in public.
4. Take two weeks off and stay out of your messages. Afterwards, look at what came to a stop.

**Done when:** the company worked for two weeks without you, and you know what to hand over next.

## Common mistakes

**You hide in the code.** It feels productive, and it gives you a result by the evening. Meanwhile the hard decision about a person or a budget is waiting, and everyone knows it. Make that decision first, then open your editor.

**You talk about "the business" as if you were not part of it.** Listen to yourself for a day. Each time you say it, you are telling your team that there are two sides, and which one you are on.

**You rewrite the main product in your first year.** You can see all of its faults, because you are new and have not yet learned what it does well. Read [think hard before a rewrite](../topics/tech-debt.md#think-hard-before-a-rewrite) before you announce anything.

**You explain the technology to people who asked about the result.** Start with what changes for customers, for money or for risk. If they want to know how it works, they will ask, and some of them will.

**You agree in the meeting and complain to your team afterwards.** It makes you popular for an afternoon. After that, your team stops trusting the leadership, and later they work out that they cannot trust you either. Argue in the room. Then support what was decided.

**You chase every trend, or refuse all of them.** Both save you from having to judge. A small, fixed amount of time for experiments, with an end date on each, works better than either.

**You never stop.** Your judgement is what the company pays you for, and it gets worse when you are tired. People also copy your hours, whatever you tell them. If you write emails at midnight, schedule them for the morning.

<!-- [CK STORY: a decision you made as CTO that you would make differently today, and how you decide now] -->

## A situation to think about

*This case is made up. There is no single right answer.*

A large customer is ready to sign. It would be the biggest contract your company has ever had. They want a feature you do not have, by June, and it would take two of your three teams until then. Sales is excited. Your leads are pale.

"Technology says no" is the answer people expect from you, and it will be remembered. "Of course" is the answer that gets you applause today.

Try to find out more before you say either. What does the customer need the feature for? Would half of it do by June? Which work would stop, and which existing customers are waiting for that work? What happens to the company if this one customer leaves after a year? Then bring the leadership team two or three versions of the deal, with what each one costs, and say which you would sign.

It may still be a yes. Companies sometimes have to bend for a customer like that. But then everybody has seen the price, and in May, when things get tight, you will not be the only one who remembers it.

## Questions for your next meeting with the CEO

- "What keeps you awake about this company at the moment?"
- "What do customers or investors ask you about our technology?"
- "Which of my decisions did you not understand?"
- "What should technology stop doing?"

## You are doing this job well when...

There is no next stage in this repo. Use this list twice a year to check yourself.

- [ ] You can say how each big technology project helps the company, in one sentence.
- [ ] Your CEO hears about technical problems from you first.
- [ ] Other leaders involve you before they promise something to a customer.
- [ ] Your team ships without your daily input.
- [ ] You know your top risks, and at least one got smaller in the last six months.
- [ ] You stopped something this year.
- [ ] There is someone who could do your job, and they know you think so.
- [ ] You still like most of your weeks.

**What comes next?** You could do the same job in a larger or an earlier company, advise others, start your own company or go back to building. Going back to a hands-on role is a good choice too.

**Last box empty for a long time?** Look at the job, not only at yourself. A different size of company, or a different stage on this path, may fit you better.

## Use these with this stage

- [One-page tech strategy](../templates/one-page-tech-strategy.md): use it for project 1.
- [Talking to the CEO](../topics/talking-to-the-ceo.md): has a short update you can send every week.
- [Build vs buy](../topics/build-vs-buy.md): has a list of checks before you sign.
- [Using AI in your team](../topics/using-ai-in-your-team.md): has answers to questions your CEO may ask.

## Resources

- [Your first 90 days as CTO or VP Engineering](https://lethain.com/first-ninety-days-cto-vpe/) by Will Larson. Gives you a concrete list for starting in the role.
- [The Startup CTO's Handbook](https://github.com/ZachGoldberg/Startup-CTO-Handbook) by Zach Goldberg. Covers leadership, management and technical topics in one free book.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework). Gives you a structure for talking about security risk, with quick start guides.
- [Default Alive or Default Dead?](https://www.paulgraham.com/aord.html) by Paul Graham. Teaches the one question about cash that every leader of a young company should be able to answer.
- [awesome-cto](https://github.com/kuchin/awesome-cto). A long, curated list of links for CTOs, mostly for startups.

More books and links for every stage are in [RESOURCES.md](../RESOURCES.md).
