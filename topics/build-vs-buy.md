# Build vs buy

**Read this when:** you could write it yourself or pay for it.
**Most useful from:** [Stage 2](../stages/02-senior-developer.md), when you suggest tools, to [Stage 6](../stages/06-cto.md), when you sign the contracts.

## The short version

1. Build what makes customers choose you. Buy most of the rest.
2. Compare the full cost over three years, including your own time.
3. Test the export before you sign, so that you can leave later.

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

## Reasons to be careful with

**For building**

- "We can do it in a weekend." That is the first version. You will run it for years.
- "It will be more fun." This may be true, and it is not a reason the company should pay for.
- "No tool does exactly what we want." Ask if you could change the way you work instead.

**For buying**

- "Then we have nothing to do with it." Somebody still has to connect it, watch it and pay for it.
- "Everyone uses it." Ask what problem they have, and whether you have it too.
- "We can always leave." Try the export first.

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
