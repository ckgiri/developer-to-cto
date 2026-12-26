# Build vs buy

**Read this when:** you could write it yourself or pay for it.
**Most useful from:** [Stage 2](../stages/02-senior-developer.md), when you suggest tools, to [Stage 6](../stages/06-cto.md), when you sign the contracts.

Developers like to build, and salespeople like to sell. Between those two forces, somebody has to do the arithmetic. It is not difficult, but most teams leave out the same few costs every time, and nearly always the ones that arrive after the first year.

## Start with one question

**Would a customer choose us because we do this better than others?**

- **Yes:** think about building it. You want to control it and improve it for years.
- **No:** look for something to buy or to use for free. Payroll, email delivery, login and error tracking are in this group for most companies.

It depends on your business. Search is something to buy for a small shop, and something to build for a travel site that lives from its search.

## You have more than two options

| Option | Good when | Watch out for |
|---|---|---|
| Do nothing, or use a spreadsheet | You are not sure the need is real | Nobody owns the spreadsheet |
| Buy a service | It is a common need and you want it soon | Price rises, limits, leaving later |
| Use open source and run it yourself | You have people who can run it | Updates, security and backups are your job |
| Buy it and build a thin layer on top | It covers most of your needs | The layer grows into a product of its own |
| Build it | It makes you different, or nothing fits | You own it for as long as it lives |

## Compare the full cost over three years

Most people compare the price of a licence with the days to build a first version. Both numbers are too low.

**If you build, count:**

- The first version, including tests, security and documents
- Fixes, updates and small wishes, every year
- Hosting and someone to call when it breaks
- The features your team does not build during that time

**If you buy, count:**

- The price at the size you expect in three years. Check what happens at the next price level
- The work to connect it and move your data
- Training, and someone who looks after it
- The cost of leaving

### Example with made-up numbers

A team needs a help desk tool. One working day costs 300.

| | Build | Buy |
|---|---|---|
| Start | 40 days = 12,000 | 5 days to connect = 1,500 |
| Each year | 20 days = 6,000 | Licence 3,600 + 2 days = 4,200 |
| Three years | **30,000** | **14,100** |

Here buying costs less than half, and the team keeps 89 working days for its own product. With 500 support staff, the licence would cost far more, so do the sum again when your size changes.

To work out your own cost per day, see [money for tech people](money-for-tech-people.md).

## Check a vendor before you sign

- **Test it with your hardest case.** The demo shows the easy one.
- **Can we get all our data out?** Try the export in the trial.
- **What does it cost at three times our size?**
- **Where is the data stored, and who can see it?** Ask your legal or privacy person to read the terms.
- **What happens when it is down?** Look at the status page history, and plan what your users will see.
- **How do we cancel?** Note the date and the notice period.
- **Who else uses it?** Ask for a customer of your size and call them without the vendor.
- **What if the company closes or gets sold?** You need at least a rough plan B.

## Arguments you will hear

"We can build that in a weekend." You probably can. Then somebody wants a second language, somebody else needs an export, a library has a security hole, and the colleague who wrote it moves to another team. The weekend was the cheap part. Jeff Atwood's old post, [The Best Code is No Code At All](https://blog.codinghorror.com/the-best-code-is-no-code-at-all/), is a good thing to read before you start.

"No tool does exactly what we want." Often true. Ask how much it would hurt to change the way you work instead. Sometimes a lot, and then you have a reason. Sometimes the special process exists because of a person who left in 2015.

"If we buy it, we have nothing to do with it any more." Someone still has to connect it, watch it, train people and argue about the invoice. Put a name next to it on the day you sign.

"Everyone uses it." Then ask one of them. What problem did they have, and do you have it too?

"We can always leave later." Perhaps. Try the export during the trial, open the file, and see if you could do anything with it.

There is also a good argument for building that gets too little attention. If it is the heart of what you sell, you should not depend on someone else for it. Joel Spolsky makes that case in [In Defense of Not-Invented-Here Syndrome](https://www.joelonsoftware.com/2001/10/14/in-defense-of-not-invented-here-syndrome/). His rule is simple: if it is a core business function, do it yourself, no matter what.

## When the answer changes

A decision that was right at ten people can be wrong at a hundred, and the other way round. 37signals is a public example. In 2022 the company explained [why it was leaving the cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0) after many years. For its email product HEY it was paying more than half a million dollars a year for managed databases and search. Its load was steady, so it was paying for flexibility it did not use. The same article says that renting was the right choice at the launch, when 300,000 people signed up in three weeks and the company had expected 30,000 in six months.

You will find people who use this story to prove that the cloud is a bad idea. It does not prove that. It shows a company that did the sum again when its situation had changed. Put a date in your calendar for the expensive decisions and do the same, perhaps two months before each contract is renewed.

If you want to think about this more deeply, [Wardley Mapping](https://learnwardleymapping.com/) is a method for drawing which parts of your business are new and special and which have become something you can order like electricity. The UK government's [Technology Code of Practice](https://www.gov.uk/guidance/the-technology-code-of-practice) shows what a large organisation checks before it buys.

<!-- [CK STORY: something you built and wish you had bought, or bought and wish you had built, and how you noticed] -->

## Make it easy to change your mind

1. Keep the vendor behind one small module of your own. Your code calls `sendInvoice()`, and only that module knows the vendor.
2. Keep a copy of important data on your side.
3. Start with a monthly contract if you can, even if it costs a bit more.
4. Write a [decision record](../templates/decision-record.md) with the number or event that will make you look again.

Do this for services you depend on. For a small tool you can replace in a day, skip it.

## Do this in the next month

1. List the tools your team pays for. Find one that nobody uses.
2. List the tools your team built for itself. How many days a year does each one take?
3. For the most expensive line on both lists, ask: "Would we make the same choice today?"

## Resources

- [Utility Vs Strategic Dichotomy](https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html) by Martin Fowler. Helps you tell the systems that make you different from those that only need to work.
- [In Defense of Not-Invented-Here Syndrome](https://www.joelonsoftware.com/2001/10/14/in-defense-of-not-invented-here-syndrome/) by Joel Spolsky. Gives the best reasons for building your core product yourself.
- [Choosing technology](https://www.gov.uk/service-manual/technology/choosing-technology-an-introduction) from the UK Government. Covers what to check before you choose, including how to avoid lock-in.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) by Dan McKinley. Helps you see the long-term cost of each new tool.
- [Technology Radar](https://www.thoughtworks.com/radar) from Thoughtworks. Gives you one consulting company's view on which tools to try and which to avoid.

More links are in [RESOURCES.md](../RESOURCES.md).
