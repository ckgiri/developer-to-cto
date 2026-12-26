# Incident review

Something broke. Customers noticed, or they could have, and now it is fixed and everyone would like to forget about it. Give it one more hour. The hour is cheap compared with having the same incident again in the spring.

Hold the meeting within a few days, while people still remember, and keep it to 45 or 60 minutes. The [filled-in example](#filled-in-example) shows a payment outage in a made-up online shop.

## How to use it

Look after your customers first, and write later. Then ask one person to put together the timeline from the logs and the chat, before the meeting. If you do this together in the room, you will spend the whole hour on what time it was.

Open the meeting with something like this: "Everyone did what made sense with what they knew at the time. We are here to fix the system." Say it even if you think everybody knows. The person who pressed the button has slept badly, and they are the one whose story you need.

For the same reason, write roles and not names. "The developer on call" is enough. When people are afraid of being blamed, they leave out the part that would have helped you, and they do it without lying.

Leave with three actions at most, each with an owner and a date. You will have ten ideas. Seven of them will never be done, and a long list of open actions teaches everyone that these reviews do not matter.

Share the result with the people in the company who were affected. Support, for example, had to answer the phone.

---

# Incident: [what users saw, in a few words]

**Date:**
**Written by:**
**Status:** Draft / Reviewed / All actions done

### Summary

Three sentences that someone outside engineering can understand. What broke, who was affected and how it was fixed.

### Impact

| | |
|---|---|
| Started | |
| We noticed | |
| Fixed for users | |
| Who was affected, and how many | |
| Money, data or promises affected | |
| How we found out (alert, colleague, customer) | |

### Timeline

| Time | What happened, or what we did |
|---|---|
| | |
| | |
| | |

### Why it happened

Ask "What made this possible?" several times. Most incidents have more than one cause.

- **What started it:**
- **Why our tests or reviews did not catch it:**
- **Why it took as long as it did to notice:**
- **Why it took as long as it did to fix:**

If your answer is "someone made a mistake", ask once more: "Why was it so easy to make?"

### What went well

-

### Where we were lucky

What could have made this much worse?

-

### Actions

| Action | Prevents it, finds it sooner or fixes it faster? | Owner | Date | Done? |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

"Be more careful" is not an action. "The script asks you to type the database name before it deletes anything" is one.

### Message to customers

Do we need to tell them? If yes: what happened, what it meant for them, what we did and who they can contact. If personal data was involved, ask for legal advice at once, because some laws set short deadlines.

---

**One month later:** open this page again. Are the actions done? If not, do them or write down why you no longer need them.

---

## Filled-in example

<details>
<summary><b>Open the example</b></summary>

This example is made up. "Example Shop" is an online shop with 12 people in technology.

# Incident: customers could not pay by card for 47 minutes

**Summary:** Card payments failed for 47 minutes on Tuesday morning. About 130 customers saw an error, and some paid later. We went back to the previous version, and payments worked again.

| | |
|---|---|
| Started | 09:12 |
| We noticed | 09:38 |
| Fixed for users | 09:59 |
| Who was affected, and how many | About 130 customers who tried to pay by card |
| Money, data or promises affected | Some lost orders. No wrong charges, no data lost |
| How we found out | A customer called support |

| Time | What happened, or what we did |
|---|---|
| 09:12 | New version goes live. It has a new setting for the payment provider, which is missing in production |
| 09:38 | Support tells the developer on call that a customer cannot pay |
| 09:45 | The developer finds "missing key" in the logs |
| 09:52 | We decide to go back to the previous version |
| 09:59 | A test payment works. Support is informed |

**Why it happened**

- **What started it:** The new setting was added on the test system only.
- **Why our tests or reviews did not catch it:** Nothing compares the settings of the two systems.
- **Why it took as long as it did to notice:** We have alerts for a slow site, and none for failed payments.
- **Why it took as long as it did to fix:** Going back to the old version needed a manual step that only two people knew.

**What went well:** Support had a direct line to the developer on call.

**Where we were lucky:** It was a quiet Tuesday. The spring sale started on Thursday.

| Action | Prevents it, finds it sooner or fixes it faster? | Owner | Date | Done? |
|---|---|---|---|---|
| The app refuses to start if a required setting is missing | Prevents it | Lead, shop team | 14 March | Yes |
| Alert when more than 5 payments fail in 5 minutes | Finds it sooner | Developer on call | 10 March | Yes |
| One command to go back to the previous version | Fixes it faster | Lead, platform | 28 March | No |

</details>

## What usually goes wrong

The review stops at "human error". Someone typed the wrong thing, and they will be more careful next time. But people type the wrong thing every day, and usually nothing breaks. So ask why it could do so much damage this time. That question leads you to the missing check or the confusing screen, which you can fix.

And sometimes the review is excellent and the actions are never done. Look at your last three reviews. If most of the boxes are still open, do not write a fourth one yet. Finish the old ones first.

## Learn more

- [Example postmortem](https://sre.google/sre-book/example-postmortem/) from Google. Shows a longer, more technical review.
- [Postmortem best practices](https://docs.pagerduty.com/ops-guides/postmortem-best-practices) from PagerDuty. Helps you run the meeting without blame.
- [Incident postmortem templates](https://www.atlassian.com/incident-management/postmortem/templates) from Atlassian. Gives you other formats to compare.
