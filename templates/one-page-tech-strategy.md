# One-page tech strategy

You probably need this page when three people ask you the same question in one week: what is the tech team going to do next, and why that? If you answer each of them separately, you will give three slightly different answers. Write it down once.

The writing takes an afternoon. The listening before it takes a week or two, and that is where the value comes from. You can look at a [filled-in example](#filled-in-example) from a made-up online shop.

## How to use it

Start by talking to people. Ask the CEO or your boss what the company has to get right this year. Ask sales and support what they are tired of explaining to customers. Ask your developers what they would fix if nobody was watching. You will hear some things more than once, and those belong on the page.

Then fill it in and keep it to one page. If it does not fit, you still have a decision to make about what to leave out.

Before you publish it, give it to someone outside engineering and say nothing while they read. Watch where they stop. Those are the sentences to rewrite.

After that, use it. When you turn down a request, point to the line that explains why. Go through it every three months and change what is no longer true.

One test helps with every sentence: could a sensible person disagree with it? Nobody will argue against "we will write high-quality code", so it tells nobody what to do. "We will not build a mobile app this year" will start a discussion, and that is a discussion you want to have now and not in October.

---

# Technology strategy: [company or department], [period]

**Owner:**
**Last updated:**
**Next review:**

### 1. What the company needs

The two or three company goals that technology must support, in the words of the CEO.

1.
2.
3.

### 2. Where we are today

Use facts and numbers that you can show.

- **What works well:**
- **What slows us down:**
- **Our biggest risk:**

### 3. Our priorities

Three at most. Put the most important one first.

| Priority | Which company goal it helps | What we will do | How we will measure it | Owner |
|---|---|---|---|---|
| 1. | | | From ___ to ___ by ___ | |
| 2. | | | From ___ to ___ by ___ | |
| 3. | | | From ___ to ___ by ___ | |

> Example with made-up numbers. Priority: "Release without fear." Goal: "Keep large customers." Action: "Automatic tests for checkout and one-click rollback." Measure: "From 1 release a month to 1 a week by June."

### 4. What we will not do

This part makes the page useful. Name real things that people have asked for.

- We will not ______, because ______.
- We will not ______, because ______.

### 5. How we decide

Two to four rules that help people choose without asking you.

> Examples: "We buy anything that customers do not see." "We add a new language only when we remove an old one."

-
-

### 6. What we need

| Need | Cost or time | What happens without it |
|---|---|---|
| | | |

### 7. What could prove us wrong

What would make us change this plan? For example: a large customer leaves, or a test shows the idea does not work.

-

---

## Filled-in example

<details>
<summary><b>Open the example</b></summary>

This example is made up. "Example Shop" is an online shop with 12 people in technology. All numbers are made up.

**1. What the company needs**

1. Win larger business customers.
2. Lower the cost of handling each order.

**2. Where we are today**

- **What works well:** The shop is stable. We had one short outage last year.
- **What slows us down:** We release once a month, because testing by hand takes four days.
- **Our biggest risk:** Only one person understands the invoice code.

**3. Our priorities**

| Priority | Which company goal it helps | What we will do | How we will measure it | Owner |
|---|---|---|---|---|
| 1. Company accounts | Win larger customers | Several users per customer, with approval of orders | From 0 to 10 business customers using it by September | Lead, shop team |
| 2. Release every week | Both | Automatic tests for checkout and invoices | From 1 to 4 releases a month by June | Lead, platform |
| 3. Fewer orders fixed by hand | Lower cost per order | Check addresses and stock before payment | From 60 to 20 fixes a week by December | Lead, orders team |

**4. What we will not do**

- We will not build a mobile app this year, because business customers order from their desks.
- We will not change the programming language, because it does not help either goal.

**5. How we decide**

- We buy anything that customers do not see.
- Invoice code is always changed by two people together, until three people know it.

**6. What we need**

| Need | Cost or time | What happens without it |
|---|---|---|
| One tester with automation skills | One salary from March | Weekly releases move to next year |

**7. What could prove us wrong**

- Our first three business customers do not use order approval.

</details>

## What usually goes wrong

The section on what you will not do stays empty, because it is unpleasant to write. Someone in the company wants each of those things. Tell them in person before they read it on the page.

Or the document gets written, praised in a meeting, and never opened again. You can prevent this by using it out loud. The first time you say "this is a good idea and it is not one of our three, so not this quarter", people will understand what the page is for.

## Learn more

- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) by Will Larson. Explains how to build a strategy from choices you already make.
- [Crafting Engineering Strategy](https://craftingengstrategy.com/) by Will Larson. Goes deeper, with cases from real companies.
