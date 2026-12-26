# Incident review

**Use it when:** something broke, customers noticed or could have noticed, and you want to stop it happening again.
**Time:** a meeting of 45 to 60 minutes, within a few days of the incident.

## How to use it

1. Fix the problem for customers first. Write the review afterwards.
2. One person fills in the timeline from logs and chat before the meeting.
3. Start the meeting by saying: "Everyone did what made sense with what they knew. We are here to fix the system."
4. Leave with three actions or fewer. Each one needs an owner and a date.
5. Share the review with everyone who was affected inside the company.

Write roles instead of names: "the developer on call" and not a person's name. If people fear blame, they will leave out the part you need to hear.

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
