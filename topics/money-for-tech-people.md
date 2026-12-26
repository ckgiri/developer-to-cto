# Money for tech people

**Read this when:** someone says "margin" or "cash flow" and you go quiet.
**Most useful from:** [Stage 3](../stages/03-tech-lead.md) onwards.

You do not need to become an accountant. You need to follow the conversation, ask good questions and explain what your work costs and brings in.

All numbers on this page are made up to keep the sums easy.

Most developers can work for years without anyone explaining how their company makes money. Then they become a lead, sit in a budget meeting, and nod. This page is for that meeting. It gives you the words, one calculation that you will use all the time, and a way to ask for money that people can say yes to.

## The words you will hear

| Word | Plain meaning |
|---|---|
| Revenue | The money customers pay, or owe, for what you sold in a period |
| Cost | What the company spends to work: salaries, rent, cloud, tools |
| Gross margin | The part of revenue left after the direct cost of delivering the product |
| Profit | What is left of revenue after all costs |
| Cash flow | Money that really comes in and goes out of the bank account, and when |
| Runway | How many months the company can pay its bills with the cash it has |
| Recurring revenue | Money that comes in every month or year, such as subscriptions |
| Churn | Customers, or revenue, that you lose in a period |
| Capex | Spending on something that lasts for years |
| Opex | Spending on running the company day to day |

Whether software work counts as capex or opex depends on accounting rules in your country. Leave that to finance, but ask how they treat your team's work.

## Profit is not cash

This is the idea that surprises developers most, so take a minute for it.

You finish a project in January and send an invoice for 50,000. The customer has 60 days to pay, and pays late, in April. On paper January was a wonderful month. But the salaries for January, February and March had to leave the bank account while the invoice was still sitting in someone's inbox. A growing company can get into trouble exactly because it is growing: more projects, more salaries now, more money later.

So when you hear "we cannot buy that at the moment" from a company that is clearly busy, ask if the problem is profit or cash. If it is cash, there may be an easy way out, such as paying monthly instead of a year in advance.

Paul Graham turned this into a question for startups: if expenses stay the same and income keeps growing as it has, does the company reach profit before the money runs out? He calls the two answers [default alive and default dead](https://www.paulgraham.com/aord.html), and he says that many founders cannot tell you which one they are. If you work in a startup, find out.

## The three reports

You will meet three documents. The **income statement**, also called profit and loss, tells you what was earned and spent over a period. The **balance sheet** shows what the company owns and owes on one particular day. The **cash flow statement** follows the money that really moved.

Read them in that order the first time, and do not try to understand every line. Look for the biggest cost. In a software company it is usually people, and you may be surprised by what comes second. Then compare this year with last year and ask about anything that moved a lot. The Corporate Finance Institute has a clear overview of [how the three connect](https://corporatefinanceinstitute.com/resources/accounting/three-financial-statements/).

If your company sells subscriptions, there is a second set of numbers: how much it costs to win a customer, how much that customer brings in, and how many leave. David Skok's [SaaS Metrics 2.0](https://www.forentrepreneurs.com/saas-metrics-2/) is long, and it is still the article people send each other.

## What a team really costs

Work out what one day of your team costs. Ask finance for the total yearly cost, including taxes, equipment and tools.

- Team of 5, total cost 300,000 a year
- About 200 working days per person after weekends, holidays and sick days
- 300,000 ÷ (5 × 200) = **300 per person per day**

Now a feature that takes three people 20 days costs 18,000. That is before the cost of running it. Keep this number to yourself and your managers if the team is small, because it can reveal salaries.

## How to make a business case

Say your support team spends about ten hours a week correcting orders by hand, and you know how to stop that. Here is the whole case. The numbers are made up.

> Support spends about 10 hours a week correcting orders by hand. Two of us can fix the cause in 10 days, which costs about 6,000. At 30 an hour, the corrections cost 300 a week, or around 15,000 a year. So it pays for itself after about 20 weeks. If the number of orders fell by half, it would take about 40.

That is five sentences. It has the problem, the price, the gain, the time until it pays off and what happens if you are wrong. It took one conversation with support to get the ten hours, and that conversation is the part most people skip. If you guess, somebody in the room will know the real number.

Be careful with saved time. Ten hours saved is only worth money if those hours turn into something: fewer late evenings, faster answers to customers, a position that does not need to be filled. Ask the head of support what they would do with the time, and put the answer in your case.

Use the low end of your estimates. If you promise 15,000 and deliver 20,000, your next request will be easy. The other way round, it will not.

## If you sell projects or hours

Many IT companies earn money from client work. Then three more numbers matter.

- **Billable share.** If a developer works 200 days and the client pays for 140, the share is 70 percent. The price of those 140 days has to cover all 200.
- **Fixed-price risk.** You sell a project for 30 days of work. It takes 45. Your company pays for the extra 15.
- **Scope changes.** Each small "can you also" costs days. Write it down, name the price and ask before you build it.

<!-- [CK STORY: a project where the money side surprised you, for example a fixed price that went wrong, and what you check now] -->

## Do this in the next month

1. Ask someone in finance for 30 minutes. Say: "I want to understand how our company makes money. Can you show me last year's profit and loss?"
2. Open your cloud bill. Find the three largest lines and ask what each one is for.
3. Work out the cost of the last feature you shipped. Compare it with what it changed.

## Questions that make you useful in a money meeting

- "Is this a one-time cost or does it come back every year?"
- "What happens if we do it three months later?"
- "What number would make us stop?"
- "What are we not doing if we pay for this?"

## Resources

- [Manage your business](https://www.sba.gov/counseling/manage-your-business/) by the US Small Business Administration. Covers the basics of running a small company, including finances. The tax and legal parts are for the US only.
- [Default Alive or Default Dead?](https://www.paulgraham.com/aord.html) by Paul Graham. Shows how to tell if a young company will reach profit before its cash runs out.
- [SaaS Metrics 2.0](https://www.forentrepreneurs.com/saas-metrics-2/) by David Skok. Explains churn, customer cost and customer value for subscription companies.
- [FinOps Framework](https://www.finops.org/framework/). Gives you a shared way to manage cloud costs together with finance.

More links are in [RESOURCES.md](../RESOURCES.md).
