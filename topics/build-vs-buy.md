# Build vs buy

**Read this when:** you could write it yourself or pay for it.
**Most useful from:** [Stage 2](../stages/02-senior-developer.md), when you suggest tools, to [Stage 6](../stages/06-cto.md), when you sign the contracts.

Developers like to build, and salespeople like to sell. Between those two forces, somebody has to do the arithmetic. It is not difficult, but most teams leave out the same few costs every time, and nearly always the ones that arrive after the first year.

## Start with one question

Would a customer choose you because you do this better than others? If yes, think about building it, since you will want to control it and improve it for years. If no, look for something that you can buy, or use for free. Hardly anyone has ever picked a shop because of its payroll software.

It is not always so clear. Search is something that a small shop should simply buy. For a travel site that lives from people finding the right hotel, it may be the most important thing they have. The same function, two different answers. So be suspicious if someone tells you what "everybody" does.

## You have more than two options

The question is usually put as build or buy, and that hides some good choices.

| Option | Good when | Watch out for |
|---|---|---|
| Do nothing, or use a spreadsheet | You are not sure the need is real | Nobody owns the spreadsheet |
| Buy a service | It is a common need and you want it soon | Price rises, limits, leaving later |
| Use open source and run it yourself | You have people who can run it | Updates, security and backups are your job |
| Buy it and build a thin layer on top | It covers most of your needs | The layer grows into a product of its own |
| Build it | It makes you different, or nothing fits | You own it for as long as it lives |

Do not laugh at the first line. A spreadsheet that one person fills in for three months will tell you more about what you need than any list of requirements. After that you may find out that you do not need the thing at all.

People often forget that open source is not free. You save the licence, and you become the company that has to install the security update on a Sunday.

## Compare the full cost over three years

The usual comparison goes like this: the licence costs 300 a month, and we could write it in two weeks. Both sides of it are wrong.

On the building side, the first version is only the beginning. Add the tests and the security, then the updates and the small wishes every year, the hosting, and somebody who answers when it breaks. Add as well what your team does not build during that time. This last one never appears in any table, and it may be the biggest.

On the buying side, take the price for the size you expect to be in three years and not for today. Vendors know very well where the next price level begins. Then add the work to connect it, moving your data, training, and a person who looks after it. And one day you will want to leave, which also costs something.

### Example with made-up numbers

A team needs a help desk tool. One working day costs 300.

| | Build | Buy |
|---|---|---|
| Start | 40 days = 12,000 | 5 days to connect = 1,500 |
| Each year | 20 days = 6,000 | Licence 3,600 + 2 days = 4,200 |
| Three years | **30,000** | **14,100** |

Buying costs less than half here, and the team keeps 89 working days for its own product. With 500 support staff, the licence would be a very different number and the result might turn round. So do the sum again when you grow.

If you do not know what a day of your team costs, the page on [money](money-for-tech-people.md) shows you how to work it out.

## Check a vendor before you sign

In the demo, everything works. The data is clean and the person presenting knows where not to click. So bring your ugliest case. The customer with two addresses in different countries, the order that was cancelled halfway. Watch what happens to the presenter's face.

During the trial, export everything and open the file. If you could not move to another tool with what you see there, you will be tied to this one for a long time.

Then ask the questions that are a bit unpleasant. What would we pay at three times our size? Where is our data, and who can look at it? How do we cancel, and how long before the end? What happens to us if you are sold? You will learn as much from the way they answer as from the answers. Have somebody with legal knowledge read the terms as well, above all the part about data.

Look at their status page, and scroll back a year. Everyone has outages. You want to see if they talk about them. At the same time, think about what your own users will see when this service is down for a morning.

Last, ask for a customer of your size, and call them without the vendor on the line. Ask what they would do differently. That is the most useful quarter of an hour in the whole process.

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

You will get some of these decisions wrong, and so does everyone else. It is worth a little effort to make that less painful.

Keep the vendor behind one small module of your own. The rest of your code calls `sendInvoice()` and does not know who does the work. If you change the provider one day, you change one file and not forty. Keep a copy of the important data on your side too. And take the monthly contract at first, even though the yearly one is cheaper. The difference is the price of being able to say, "This was a mistake."

Write a short [decision record](../templates/decision-record.md) and put into it what would make you look again, a number or a date. Otherwise it will not happen until the bill hurts.

For a small tool that you could replace in a day, forget all of this and just try it.

## Do this in the next month

Make a list of the tools your team pays for. There will be one that nobody uses any more, and cancelling it is a pleasant way to start.

Then make a second list, with the tools you have built for yourselves, and ask how many days a year each of them takes. This one is harder, because those days have never been counted. Take the most expensive line from both lists and ask the team: would we make the same choice today?

## Resources

- [Utility Vs Strategic Dichotomy](https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html) by Martin Fowler. Helps you tell the systems that make you different from those that only need to work.
- [In Defense of Not-Invented-Here Syndrome](https://www.joelonsoftware.com/2001/10/14/in-defense-of-not-invented-here-syndrome/) by Joel Spolsky. Gives the best reasons for building your core product yourself.
- [Choosing technology](https://www.gov.uk/service-manual/technology/choosing-technology-an-introduction) from the UK Government. Covers what to check before you choose, including how to avoid lock-in.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) by Dan McKinley. Helps you see the long-term cost of each new tool.
- [Technology Radar](https://www.thoughtworks.com/radar) from Thoughtworks. Gives you one consulting company's view on which tools to try and which to avoid.

More links are in [RESOURCES.md](../RESOURCES.md).
