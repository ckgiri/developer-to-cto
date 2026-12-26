# Using AI in your team

**Read this when:** your team uses AI tools and has no shared rules.
**Most useful from:** [Stage 3](../stages/03-tech-lead.md) onwards. Developers should read the sections on daily work and juniors too.

AI tools change quickly, so this page names no products. It covers the parts that stay the same: who is responsible, what you may share and how you check the result.

## The short version

1. The person who submits the code is responsible for it, whoever or whatever wrote it.
2. Write half a page of rules together: tools, data, review, access.
3. Test the gain with real work for four weeks before you believe any number.

## Find out what is happening now

Some of your team probably use AI tools already, perhaps with private accounts. Ask without judging:

- What do you use it for?
- Where does it save you time?
- Where did it give you something wrong?
- What have you pasted into it?

If people fear trouble, they will hide it. Tell them that you want to make it safe, and that you are not looking for someone to blame.

## Agree on a few rules

Write them on half a page, together with the team. Here is a start:

> 1. **You own what you submit.** "The AI wrote it" is never an answer in a review or an incident.
> 2. **You can explain each change.** If you cannot, do not merge it.
> 3. **We use approved tools with company accounts.** The list is here: [link].
> 4. **We never paste** passwords, keys, customer data or anything a contract forbids us to share.
> 5. **AI code gets the same review and tests as any other code.**
> 6. **An AI agent gets the smallest access that works.** It has no write access to production.
> 7. **Not sure? Ask [name] first.**

Before you approve a tool, find out: Is our input stored, and for how long? Is it used for training? Where is it processed? Who owns the output? Do our client contracts allow it? Read the terms of your exact plan, because free and paid plans can differ. Ask a legal expert if client code is involved.

## Where it helps, and where to slow down

| Often a good place to start | Slow down and check every line |
|---|---|
| Explaining code you do not know | Login, permissions and payments |
| First drafts of tests | Code that deletes or moves data |
| Small scripts for one-time use | Database changes on a live system |
| Turning notes into a document | Security settings |
| Listing cases you may have missed | Legal texts and promises to customers |
| Repeating the same change in many files | Any subject where nobody in the team can judge the answer |

The last line on the right matters most. If you cannot tell a good answer from a bad one, the tool cannot help you safely.

## Daily work: how to get useful results

1. Give it the context: the goal, the limits, an example from your own code.
2. Ask for a plan before you ask for code. Correct the plan.
3. Work in small steps, and run the tests after each one.
4. Read the result as if a stranger had sent it to you.
5. Check that each library and function it names exists, and that you want to depend on it.

Watch the size of your pull requests. It is now easy to produce 1,000 lines in an hour. Your colleague still needs the same time to read them. Send less, and explain more.

## Juniors still need to learn

A junior who gets every answer from a tool may finish tasks and still not learn to find a bug alone. You will see it on the day the tool is wrong.

- Ask them to try first for 20 to 30 minutes, then use the tool.
- In reviews, ask: "Why does this work?" and "What would break it?"
- Do some tasks together without AI, such as reading a log or following a request through the system.
- Let them use it as a teacher: "Explain this query, then ask me three questions about it."

<!-- [CK STORY: how your team uses AI today, one rule you added after something went wrong or nearly did] -->

## Is it worth the money?

Do not trust a feeling of speed, and do not trust the numbers in a vendor's advert. Run a small test:

1. Pick one kind of work, such as writing tests for old code.
2. Write down how long it takes today and how many problems you find later.
3. Let two or three people use the tool for four weeks.
4. Compare the time from start to live, including review and fixes. Count bugs too.
5. Decide: keep it, change how you use it, or stop.

Never measure people by how much AI they use. Look at what reached customers and how well it works.

## Questions your CEO may ask

**"Can we have fewer developers now?"**
Show what your developers do in a week. Writing code is only one part, next to finding out what is needed, checking, fixing and running it. Then share what your own test showed.

**"Why are we not using it more?"**
Show what you tested, what worked and what you will try next. "We tried it" with numbers is a strong answer.

**"Can we add AI to our product?"**
Ask which customer problem it would solve. Then ask what happens when the answer is wrong, because sometimes it will be. A wrong film tip is harmless. A wrong dose of medicine is not.

## If you build AI into your product

- Tell users when they are dealing with AI, and give them a way to reach a person.
- Treat text from users, files and websites as untrusted. It can contain instructions meant to trick the model.
- Limit what the model can do by itself. Ask a person to confirm payments, deletions and messages to customers.
- Build a set of test questions with known good answers. Run it before each change of model or prompt.
- Set a spending limit and an alert on the first day.
- Check which AI and data protection laws apply to you.

## Do this in the next month

1. Ask your team the four questions at the top of this page.
2. Agree on your half page of rules and put it where new people will find it.
3. Start one four-week test with an end date.

## Resources

- [Not all AI-assisted programming is vibe coding](https://simonwillison.net/2025/Mar/19/vibe-coding/) by Simon Willison. Draws a clear line between using AI with care and accepting code you have not read.
- [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/). Lists the main security risks to check when you build AI into a product.
- [Here's how I use LLMs to help me write code](https://simonwillison.net/2025/Mar/11/using-llms-for-code/) by Simon Willison. Shows one experienced developer's way of working, step by step.
- [Exploring Generative AI](https://martinfowler.com/articles/exploring-gen-ai.html) on martinfowler.com. Collects notes from developers who test these tools on real work.
- [DORA on AI](https://dora.dev/ai/). Shares research on how AI affects software teams.

More links are in [RESOURCES.md](../RESOURCES.md).
