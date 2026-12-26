# Hiring scorecard

After an interview, two people who sat in the same room can come out with opposite opinions. Often they were not even looking at the same thing. One was impressed by how the candidate spoke, and the other was waiting for a word about tests. This page makes you agree on what you are looking for before the first candidate walks in.

The first part takes about an hour, once for each role. After that, plan ten minutes after every interview. There is a [filled-in example](#filled-in-example), and the full process is on the [hiring page](../topics/hiring.md).

## How to use it

Fill in part 1 with the people who will work with the new colleague, and do it before you publish the ad. You may find out that you do not agree on what the job is. It is much better to find this out now.

Give each interviewer one or two skills to check. Otherwise everyone asks about the last project, and the candidate tells the same story three times.

After the interview, each of you fills in part 2 alone, on the same day. Do not talk about the candidate before that, not even on the way to the coffee machine. Then put the scores next to each other and talk about the differences in part 3.

What you may ask and what you may keep on file is regulated in most countries. Check the rules where you are.

---

## Part 1. The role

**Role:**
**Why we need this person now:**

**After six months, this person has:**

1.
2.
3.

**Skills we will check.** Five at most.

| Skill | Must have, or can learn here? | How we check it | Who checks it |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

**What a good answer sounds like.** Write this now, so that you do not change the bar later.

| Skill | Weak answer | Good answer |
|---|---|---|
| Example: finding bugs | "I try things until it works" | Describes a real bug, how they narrowed it down and how they stopped it coming back |
| | | |

---

## Part 2. One interview

**Candidate:**
**Interviewer:**
**Date:**

| Score | Meaning |
|---|---|
| 1 | Clear gap |
| 2 | Some gaps, below what we need |
| 3 | Meets what we need |
| 4 | Clearly above what we need |
| ? | I did not find out |

| Skill | Score | What they said or did (facts, close to their own words) |
|---|---|---|
| | | |
| | | |

**What would they need from us to do well?**

**What did I not find out?**

**My answer:** Hire / Do not hire

There is no "maybe". If you are unsure, write what you would need to know, and find that out.

Check your notes before you send them. Remove words such as "good fit" or "nice" and write what the person did.

---

## Part 3. The decision

| Skill | Interviewer 1 | Interviewer 2 | Interviewer 3 |
|---|---|---|---|
| | | | |

- **Where do we differ, and what did each of us see?**
- **Does the person meet every "must have"?**
- **Decision and main reason:**
- **Who tells the candidate, and by which date:**

## Part 4. Six months later

- **Did the person reach the three results in part 1?**
- **What did our interviews get right?**
- **What did they miss, and what will we ask next time?**

---

## Filled-in example

<details>
<summary><b>Open the example</b></summary>

This example is made up, and so is the candidate. It is the same online shop as in the other templates.

**Role:** Backend developer, orders team

**Why we need this person now:** Sam looks after the supplier import alone, and four more suppliers are coming this year.

**After six months, this person has:**

1. Taken over the supplier import, so that Sam can go on holiday.
2. Added two suppliers without help.
3. Handled one production problem from the alert to the fix.

| Skill | Must have, or can learn here? | How we check it | Who checks it |
|---|---|---|---|
| Finds the cause of a bug step by step | Must have | Ask about a real bug, then keep asking | Interviewer 1 |
| Writes code that others can read | Must have | Work sample: review and fix a small import | Interviewer 2 |
| Explains problems to people outside technology | Can learn here | "Now explain that bug to someone in purchasing" | Interviewer 1 |
| Knows our framework | Can learn here | Comes up in the talk about the work sample | Interviewer 2 |

**What a good answer sounds like, for the bug question:** a weak answer is a list of things they tried. A good one tells us what they thought was wrong, how they checked it, and what they changed so that it stays fixed.

**Notes from interviewer 1**

| Skill | Score | What they said or did |
|---|---|---|
| Finds the cause of a bug step by step | 3 | Some orders were saved twice. First suspected the payment provider and was wrong. Then compared the logs of two requests, saw that they were 200 milliseconds apart, and understood that people were double-clicking. Added a unique index and a test |
| Explains problems to people outside technology | 2 | Said "race condition" twice. When I asked for an example, compared it to two people grabbing the last item on a shelf, which was good. Needed the push |

**What would they need from us to do well?** Someone at their side for the first few calls with purchasing.

**What did I not find out?** If they have ever been on call. I ran out of time, and I should have asked earlier.

**My answer:** Hire

**The decision**

Interviewer 2 gave a 3 for the work sample, so both "must have" skills are covered. We talked for a while about the 2. Interviewer 1 was worried about it, because purchasing can be impatient. In the end we agreed that the shelf comparison showed that the person can do it with some practice, and the lead offered to join the first calls.

Decision: hire. The lead calls the candidate tomorrow and asks about on-call work in the same conversation.

**Six months later**

Sam went on holiday in week 20 and nobody had to call. Two suppliers were added, the second one without help. What we missed: the new colleague had never been on call and found the first night very stressful. That question is now part of interview 1.

</details>

## What usually goes wrong

Everybody gets a 3. It feels polite, and it does not help you to decide. If that keeps happening, your description of a weak and a good answer in part 1 is too vague, so make it more concrete before the next interview.

It also happens that you like someone very much and start to move the bar. You notice it when you read your own notes and find sentences like "seems really motivated" where a fact should be. Go back to what the person said or did.

Part 4 is the one that nearly everyone forgets. Put a reminder in your calendar for six months after the start date. It is the only way to find out if your interviews tell you anything.

## Learn more

- [Structured Interviews](https://www.opm.gov/policy-data-oversight/assessment-and-selection/structured-interviews/) from the US Office of Personnel Management. Explains why the same questions for everyone are fairer.
- [GitLab interviewer preparation](https://handbook.gitlab.com/handbook/hiring/interviewing/). Shows how one company trains its interviewers.
