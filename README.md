# Developer to CTO

**A free, step-by-step path from developer to CTO. Find your stage, then do the next step.**

## Find your stage

Ignore your job title. Look at what fills most of your week.

| Most of your week is... | Your stage | Your next step |
|---|---|---|
| Finishing tasks that someone else defined | [1. Developer](stages/01-developer.md) | Own one feature from first request to release |
| Solving unclear problems and reviewing other people's code | [2. Senior Developer](stages/02-senior-developer.md) | Lead one small project with two other people |
| Answering for what a whole team ships | [3. Tech Lead](stages/03-tech-lead.md) | Hand over one task that only you can do today |
| Designing systems across teams, or managing people | [4. Architect or Engineering Manager](stages/04-architect-or-engineering-manager.md) | Compare both paths and pick one to try |
| Managing leads, hiring and a budget | [5. Head of Engineering](stages/05-head-of-engineering.md) | Write a [one-page tech strategy](templates/one-page-tech-strategy.md) |
| Deciding how technology helps the business | [6. CTO](stages/06-cto.md) | Agree on three priorities with your CEO |

Between two stages? Start with the lower one. Its checklist will show you what is missing.

## Or start with your problem

| Your problem today | Go to |
|---|---|
| "I do not know what to learn next" | [Self-assessment](templates/self-assessment.md) |
| "I am a new lead and I have no time to code" | [Tech Lead](stages/03-tech-lead.md) |
| "Should I become a manager or stay technical?" | [Which path fits you?](stages/04-architect-or-engineering-manager.md#which-path-fits-you) |
| "Nobody gives us time to clean up old code" | [How to ask for time](topics/tech-debt.md#how-to-ask-for-time) |
| "I have to tell my boss we will be late" | [Give bad news well](topics/talking-to-the-ceo.md#give-bad-news-well) |
| "Production broke yesterday" | [Incident review](templates/incident-review.md) |
| "We need to hire and I have never done it" | [Hiring](topics/hiring.md) |
| "I need a budget for this idea" | [How to make a business case](topics/money-for-tech-people.md#how-to-make-a-business-case) |
| "Everyone uses AI tools and nobody has rules" | [Agree on a few rules](topics/using-ai-in-your-team.md#agree-on-a-few-rules) |

## The roadmap

```mermaid
flowchart TD
    A["1. Developer<br/>You finish tasks"] --> B["2. Senior Developer<br/>You solve unclear problems"]
    B --> C["3. Tech Lead<br/>You answer for a team's work"]
    C --> D["4a. Architect<br/>You guide systems"]
    C --> E["4b. Engineering Manager<br/>You guide people"]
    D --> F["5. Head of Engineering<br/>You run the department"]
    E --> F
    F --> G["6. CTO<br/>You connect technology and business"]
```

Architect and Engineering Manager are two paths at the same level, and you can switch between them.

Real careers are messier than this. In a small company, one person may do stages 3 to 6 in the same week. In a large one, there may be more steps between them.

## Before you start

You do not have to become a CTO. I say this first because many career guides treat it as the only way up. The job has much less code in it than people expect, and a lot more meetings, money and difficult conversations. If building things is what makes you happy, you can stop at any stage on this page and have a very good career there.

Do not take the titles too seriously either. A CTO in a company of five writes code all day. A CTO in a company of five hundred may not have opened an editor this year. Compare what people do, and ignore what it says under their name.

You will not find timelines here. Some people lead a team after three years because somebody left and they were the one who stepped in. Others wait ten years in a place where nothing ever opens up. That says little about how good they are. Each stage ends with a checklist, and you move on when you can tick most of it with real examples.

You can also go back. Plenty of managers return to building, and some go back and forth for their whole career. Charity Majors wrote a well-known essay about this, [The Engineer/Manager Pendulum](https://charity.wtf/2017/05/11/the-engineer-manager-pendulum/).

## How to use this repo

1. Find your stage in the table above and read that one file.
2. Fill in the [self-assessment](templates/self-assessment.md). Ask your manager or a colleague to fill it in about you too.
3. Pick **one** of the three projects in your stage file. You can do each one in your current job.
4. Put it in a [90-day growth plan](templates/90-day-growth-plan.md) and show the plan to your manager.
5. After 90 days, go through the "You are ready for the next stage when..." checklist. Move on, or pick the next project.

You do not need to read everything. One stage file and one project is enough to begin.

## Templates

Copy these and change them to fit your team. Each one has a filled-in example.

| Template | Use it when |
|---|---|
| [Self-assessment](templates/self-assessment.md) | You want to know which skills to work on first |
| [90-day growth plan](templates/90-day-growth-plan.md) | You have picked a skill and need dates and actions |
| [One-page tech strategy](templates/one-page-tech-strategy.md) | People keep asking what the tech team will do next, and why |
| [Decision record](templates/decision-record.md) | You are making a choice that will be hard to undo |
| [Hiring scorecard](templates/hiring-scorecard.md) | You are about to interview someone |
| [Incident review](templates/incident-review.md) | Something broke and you want to stop it happening again |

## Topics

Short guides to problems that come up at several stages.

| Topic | Read it when |
|---|---|
| [Money for tech people](topics/money-for-tech-people.md) | Someone says "margin" or "cash flow" and you go quiet |
| [Talking to the CEO](topics/talking-to-the-ceo.md) | You need a yes from someone who does not write code |
| [Hiring](topics/hiring.md) | Your team needs one more person |
| [Tech debt](topics/tech-debt.md) | Old code slows you down and nobody will give you time to fix it |
| [Build vs buy](topics/build-vs-buy.md) | You could write it yourself or pay for it |
| [Using AI in your team](topics/using-ai-in-your-team.md) | Your team uses AI tools and has no shared rules |

## Good things to read

A short selection. The full list, with free and paid books for every stage, is in [RESOURCES.md](RESOURCES.md).

**Developer and Senior Developer**

- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/): the command line, Git and debugging, taught properly.
- [How to ask good questions](https://jvns.ca/blog/good-questions/) by Julia Evans: worth reading in your first week at any job.
- [On Being a Senior Engineer](https://www.kitchensoap.com/2012/10/25/on-being-a-senior-engineer/) by John Allspaw: what the word "senior" should mean.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) by Dan McKinley: why each new tool costs more than it seems.

**Tech Lead, Architect and Engineering Manager**

- [The Definition of a Tech Lead](https://www.patkua.com/blog/the-definition-of-a-tech-lead/) by Pat Kua: helps you agree with your boss on what the job is.
- [Being Glue](https://www.noidea.dog/glue) by Tanya Reilly: about the work that holds a team together and rarely gets rewarded.
- [Google's code review guide](https://google.github.io/eng-practices/review/): short, and easy to adapt for your team.
- [Staff archetypes](https://staffeng.com/guides/staff-archetypes/): four ways to be senior without managing people.
- [Team Topologies: key concepts](https://teamtopologies.com/key-concepts): how to shape teams so that they do not wait for each other.

**Head of Engineering and CTO**

- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) by Will Larson: how to write a strategy people will use.
- [DORA metrics](https://dora.dev/guides/dora-metrics/): which delivery numbers to look at, and how they get misused.
- [Your first 90 days as CTO or VP Engineering](https://lethain.com/first-ninety-days-cto-vpe/) by Will Larson: a list to work through when you start.
- [The Startup CTO's Handbook](https://github.com/ZachGoldberg/Startup-CTO-Handbook) by Zach Goldberg: a whole book, free on GitHub.

**Real stories from real companies**

- [GitLab deletes its production database](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) and finds that the backups are empty.
- [Segment goes back from more than 140 services to one](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices).
- [Shopify keeps its monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) and puts walls inside it.
- [37signals leaves the cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0) after doing the sums again.

## Contribute

Found a broken link, unclear advice or a missing step? Open an issue or a pull request. Advice you have used at work is the most helpful kind. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it is short.

If this repo helps you, give it a star so that you can find it again and others can find it too.

## About the author

I am C.K. Giri, a Solution Architect and the CTO of an IT company of about 20 people. I made this repo to put the whole path in one free place.

<!-- [CK STORY: two or three sentences on your own move from developer to CTO, and the step you found hardest] -->

I have also written three books:

- *The CTO Mindset*: [about the book](https://github.com/ckgiri/the-cto-mindset), [Kindle on Amazon India](https://www.amazon.in/dp/B0HV2R1FZ5)
- *Ship Ugly First*: [about the book](https://github.com/ckgiri/ship-ugly-first), [Kindle on Amazon India](https://www.amazon.in/dp/B0HSFGT7Y1)
- *The Cost of Clever*: [about the book](https://github.com/ckgiri/the-cost-of-clever), [Kindle on Amazon India](https://www.amazon.in/dp/B0HTMFZWHN)

You do not need the books to use this repo. More of my work is on [GitHub](https://github.com/ckgiri).

## License

[CC BY 4.0](LICENSE). You can copy, change and share this, also for paid work, if you give credit.
