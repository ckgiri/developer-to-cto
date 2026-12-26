# Talking to the CEO

**Read this when:** you need a yes from someone who does not write code.
**Most useful from:** [Stage 3](../stages/03-tech-lead.md) onwards. It works for any senior person, such as a client or a director.

You have spent three weeks on a problem and you have ten minutes with the person who can approve the solution. What you say in the first two will decide most of it. This page is about those two minutes, and also about bad news, impossible requests, and the question "how long will it take?"

## What a CEO is usually thinking about

CEOs are different from each other, but some worries come with the chair. Is there enough money for the next months? Are the customers happy, and are new ones coming? Are the right people working on the right things? And the one that keeps them awake: what is going wrong that nobody has told me about?

If your topic touches one of these, say so and you will be listened to. If you cannot find the connection, think again about whether the CEO has to hear it. Perhaps it is something that you can decide yourself.

## Start with the end

Developers tell a story in the order it happened. We looked at the queue, then we saw that the workers ran out of memory, because the library loads the whole file, and then we tried something else. It is a natural way to explain. For the listener it is stressful, because until the last sentence they cannot tell if this is a small thing or a disaster.

Turn it round:

> Some customers got their invoices a day late. It is fixed. I would like two days next week to make sure that it does not happen again. Is that all right?

Now they know how serious it is, that it is over, and what you want. If they are interested in the queue, they will ask.

This is an old idea. Journalists call it the [inverted pyramid](https://www.nngroup.com/articles/inverted-pyramid/), and the military calls it [bottom line up front](https://en.wikipedia.org/wiki/BLUF_%28communication%29). You put the result first, then what it means, then what you need and by when. It works for emails, for chat messages, and for the first line of a document.

Writing deserves a special word, because more and more of these decisions happen in writing. 37signals has published its [guide to internal communication](https://basecamp.com/guides/how-we-communicate), and you may not agree with all of it, but it will make you think about which of your meetings should have been a page.

## Translate before you speak

You have used some words for so long that you no longer notice them. Tech debt, end of life, coverage. The other person nods, because it is embarrassing to ask, and then forgets it. Say what it does to the company instead.

| You want to say | Say this |
|---|---|
| "We have a lot of tech debt" | "Changes to billing take us three weeks. After this work, they should take one" |
| "The server is at end of life" | "From June we get no security fixes for it. A break-in would hit customer data" |
| "We need more tests" | "Three of our last ten releases broke something. I want to bring that down" |
| "We should move to microservices" | First find the business reason. If you cannot, do not ask yet |

These numbers are only examples. Use your own, and be ready for the question of where they come from. If you do not have a number, a true little story does the job: "Last Tuesday two people spent the whole day on one invoice."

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

A CEO comes back from a conference and wants a chatbot. Your first impulse is to say no, and there are two bad ways to handle that. One is to say it. The other is to say yes and complain to your team over lunch.

Be curious first. "What would this give us?" Behind the chatbot there may be a customer who waited three days for an answer, and that is a real problem which you can solve, perhaps without a chatbot. Then make the price visible. "We can do it, and the mobile release would move by four weeks" is not a refusal. It is information they did not have when they came in.

Offer something small if you can. Could we try it with two customers first? A lot of ideas get their answer that way, for little money, and sometimes the answer is that you were wrong.

And if they still want it after all this, do it, and do it properly. They run the company, and they may see something that you do not. The exception is anything illegal, or anything that puts people or their data in danger. Then say clearly that you will not do it, and put your reasons in writing.

## "How long will it take?"

This question comes in the corridor, on the way to something else, and it sounds casual. The first number you say will be remembered for months. It will appear on a slide.

So do not give one on the spot. "I do not know yet. I can give you a rough range by tomorrow" is a perfectly good answer, and it sounds more professional than a guess. If you are pressed, give a wide range and call it a guess, twice.

## A simple regular update

Much of the pressure from above is simply a lack of news. A short message every week or two takes you a few minutes, and it does away with most of the surprise questions. Something like this:

```text
Done: Customers can now pay by invoice. Six have used it.
Next: The returns page, planned for the 20th.
At risk: The bank has not answered us. I am calling them on Monday.
I need: A decision on the new supplier by Friday.
```

Send it on the same day each time, also when it is dull. If there is nothing at risk, say that. When you write "at risk" one day, it will be taken seriously, because it is not always there.

## Do this in the next month

Find the last long message that you wrote to your boss, and rewrite it in four lines with the result first. Compare the two. It is a slightly painful exercise.

Then ask your CEO or your boss what they want to hear from you at once, and what can wait until you meet. Most people have never been asked. And before your next big request, give the text to a friend who does not work in technology. Change every word that makes them stop.

## Resources

- [Plain language guides](https://digital.gov/guides/plain-language) from Digital.gov. Teaches you to write so that a busy reader understands it the first time.
- [Feedback Equation](https://larahogan.me/blog/feedback-equation/) by Lara Hogan. Gives you a simple structure for hard messages, which also works upwards.
- [Writing engineering strategy](https://staffeng.com/guides/engineering-strategy/) from StaffEng. Helps you explain where technology is going and why.

More links are in [RESOURCES.md](../RESOURCES.md).
