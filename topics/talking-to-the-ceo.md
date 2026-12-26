# Talking to the CEO

**Read this when:** you need a yes from someone who does not write code.
**Most useful from:** [Stage 3](../stages/03-tech-lead.md) onwards. It works for any senior person, such as a client or a director.

## The short version

1. Say the result first, then the effect, then what you need.
2. Bring two or three options, and say which one you would choose.
3. Give bad news early, and say when you will call again.

## What a CEO is usually thinking about

Every CEO is different, but these questions are rarely far away:

- Do we have enough money?
- Are customers happy, and are new ones coming?
- What could hurt us that nobody has told me about?
- Are the right people working on the right things?

If you connect your topic to one of these, you will be heard. If you cannot connect it, ask yourself if the CEO needs to hear it at all.

## Start with the end

Developers like to explain how they got to the answer. A CEO needs the answer first, and then as much detail as they ask for.

**Hard to follow:**
"So we looked at the queue, and the workers were running out of memory because the library loads the whole file, and then we tried..."

**Easy to follow:**
"Some customers got their invoices a day late. It is fixed. I need two days next week so that it does not happen again. Is that OK?"

Use this order:

1. What happened, or what you want
2. What it means for customers, money or risk
3. What you suggest
4. What you need from them, and by when

## Translate before you speak

| You want to say | Say this |
|---|---|
| "We have a lot of tech debt" | "Changes to billing take us three weeks. After this work, they should take one" |
| "The server is at end of life" | "From June we get no security fixes for it. A break-in would hit customer data" |
| "We need more tests" | "Three of our last ten releases broke something. I want to bring that down" |
| "We should move to microservices" | First check if you can name a business reason. If you cannot, do not ask yet |

The numbers here are examples. Use your own, and only if you can show where they come from.

## Bring options, and say which one you want

A question with no options gives your work to the CEO. A single option feels like pressure. Bring two or three.

> "We can launch on the 1st without reports, or on the 20th with everything. I suggest the 1st, because the client only needs reports at the end of the month. Do you agree?"

Always include what you would do. "It depends on you" is not a recommendation.

## Give bad news well

1. **Tell them soon.** Call if it is serious. They should not hear it from a customer.
2. **Say it in the first sentence.** "We will miss the date for the bank project."
3. **Separate what you know from what you think.** "We know the import fails. We think it is the new file format. I will know by 4 pm."
4. **Say what happens next, and when you will call again.** Then call at that time, even if you have no news.
5. **Take responsibility for your part.** Do not name a team member as the cause.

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
