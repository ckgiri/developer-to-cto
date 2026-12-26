# Talking to the CEO

**Read this when:** you need a yes from someone who does not write code.
**Most useful from:** [Stage 3](../stages/03-tech-lead.md) onwards. It works for any senior person, such as a client or a director.

You have spent three weeks on a problem and you have ten minutes with the person who can approve the solution. What you say in the first two will decide most of it. This page is about those two minutes, and also about bad news, impossible requests, and the question "how long will it take?"

## What a CEO is usually thinking about

Every CEO is different, but these questions are rarely far away:

- Do we have enough money?
- Are customers happy, and are new ones coming?
- What could hurt us that nobody has told me about?
- Are the right people working on the right things?

If you connect your topic to one of these, you will be heard. If you cannot connect it, ask yourself if the CEO needs to hear it at all.

## Start with the end

Developers tell a story in the order it happened. We looked at the queue, then we saw that the workers ran out of memory, because the library loads the whole file, and then we tried something else. It is a natural way to explain. For the listener it is stressful, because until the last sentence they cannot tell if this is a small thing or a disaster.

Turn it round:

> Some customers got their invoices a day late. It is fixed. I would like two days next week to make sure that it does not happen again. Is that all right?

Now they know how serious it is, that it is over, and what you want. If they are interested in the queue, they will ask.

This is an old idea. Journalists call it the [inverted pyramid](https://www.nngroup.com/articles/inverted-pyramid/), and the military calls it [bottom line up front](https://en.wikipedia.org/wiki/BLUF_%28communication%29). You put the result first, then what it means, then what you need and by when. It works for emails, for chat messages, and for the first line of a document.

Writing deserves a special word, because more and more of these decisions happen in writing. 37signals has published its [guide to internal communication](https://basecamp.com/guides/how-we-communicate), and you may not agree with all of it, but it will make you think about which of your meetings should have been a page.

## Translate before you speak

| You want to say | Say this |
|---|---|
| "We have a lot of tech debt" | "Changes to billing take us three weeks. After this work, they should take one" |
| "The server is at end of life" | "From June we get no security fixes for it. A break-in would hit customer data" |
| "We need more tests" | "Three of our last ten releases broke something. I want to bring that down" |
| "We should move to microservices" | First check if you can name a business reason. If you cannot, do not ask yet |

The numbers here are examples. Use your own, and only if you can show where they come from.

## Bring options, and say which one you want

Going in with an open question ("what should we do about the bank project?") gives your job to the CEO. Going in with one option feels like pressure, and people push back against pressure even when the option is good.

Two or three is right. We can launch on the 1st without reports, or on the 20th with everything. Then say what you would do and why: I would take the 1st, because the client only needs the reports at the end of the month.

That last part takes some courage, since you can be wrong. It is also what they pay you for. If you leave it out, they have to guess what you think, and some will conclude that you do not know.

Be ready for the case that they choose the other option. They may know something that you do not, about the client, or the bank account. Ask about it afterwards. You will make better suggestions next time.

## Give bad news well

Tell them soon. The worst version of this conversation is the one where a customer got there first. If it is serious, call and do not write.

Say it in the first sentence. "We are going to miss the date for the bank project." You will want to warm up with some background, and while you do, the other person hears that something is wrong and stops listening until you get to it.

Keep what you know apart from what you think. We know the import fails. We think it is the new file format. I will know by four o'clock. This is calming, even when the news is bad, since it shows that somebody is working through it in order. Then call at four o'clock. Call even if you have found nothing, because a missed update worries people more than an empty one.

Speak about your own part, and leave names out of it. "Dev made a mistake" may be true, but the CEO now wonders why a single mistake could do this, and that question is addressed to you.

If the news is really bad, look at how GitLab handled the loss of production data in 2017. The [public report](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) says what was lost, how it happened and what will change, without hiding behind vague words. You can use the same structure for a one-page note to your boss.

<!-- [CK STORY: a piece of bad news you had to give to a CEO, an owner or a client, how you said it and how they reacted] -->

## When the CEO asks for something you think is wrong

Do not start with "no", and do not say "yes" and then complain.

1. Ask what is behind it. "What would this give us?"
2. Say what it costs. "We can do it. The mobile release would then move by four weeks."
3. Offer a smaller step. "Can we test it with two customers first?"
4. If they still want it, and it is legal and safe, do it properly.

If it is illegal, or puts people or their data in danger, say clearly that you will not do it, and put your reasons in writing.

## "How long will it take?"

You will be asked in a corridor, and the first number you say will be remembered. Try: "I do not know yet. I can give you a rough range by tomorrow." If you must answer now, give the range and say it is a guess.

## A simple regular update

Send this every week or two. It takes a few minutes, and it prevents many surprise questions.

```text
1. Done: what customers or colleagues can now do
2. Next: what comes in the next two weeks
3. At risk: what may go wrong, and what I am doing about it
4. I need: a decision, money or a contact, with a date
```

## Do this in the next month

1. Rewrite your last long message to a boss in four lines, using the order above.
2. Ask your CEO, or your boss: "What do you want to hear from me at once, and what can wait for our meeting?"
3. Before your next request, ask a friend outside technology to read it. Fix each word they do not know.

## Resources

- [Plain language guides](https://digital.gov/guides/plain-language) from Digital.gov. Teaches you to write so that a busy reader understands it the first time.
- [Feedback Equation](https://larahogan.me/blog/feedback-equation/) by Lara Hogan. Gives you a simple structure for hard messages, which also works upwards.
- [Writing engineering strategy](https://staffeng.com/guides/engineering-strategy/) from StaffEng. Helps you explain where technology is going and why.

More links are in [RESOURCES.md](../RESOURCES.md).
