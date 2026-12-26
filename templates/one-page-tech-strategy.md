# One-page tech strategy

You probably need this page when three people ask you the same question in one week: what is the tech team going to do next, and why that? If you answer each of them separately, you will give three slightly different answers. Write it down once.

The writing takes an afternoon. The listening before it takes a week or two, and that is where the value comes from. You can look at a [filled-in example](#filled-in-example) from a made-up online shop.

## How to use it

Start by talking to people. Ask the CEO or your boss what the company has to get right this year. Ask sales and support what they are tired of explaining to customers. Ask your developers what they would fix if nobody was watching. You will hear some things more than once, and those belong on the page.

Then fill it in and keep it to one page. If it does not fit, you still have a decision to make about what to leave out.

Before you publish it, give it to someone outside engineering and say nothing while they read. Watch where they stop. Those are the sentences to rewrite.

After that, use it. When you turn down a request, point to the line that explains why. Go through it every three months and change what is no longer true.

One test helps with every sentence: could a sensible person disagree with it? Nobody will argue against "we will write high-quality code", so it does not tell anyone what to do. "We will not build a mobile app this year" will start a discussion, and that is a discussion you want to have now and not in October.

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

This example is made up, including all the numbers. "Example Shop" is an online shop with 12 people in technology, and until now it has sold mostly to private customers.

**1. What the company needs**

1. Win larger business customers. The CEO's words were: "We lose them at the point where a second person has to approve the order."
2. Spend less on each order. Too many of them are touched by hand.

**2. Where we are today**

**What works well:** The shop is stable. There was one short outage last year, and most customers did not notice it.

**What slows us down:** We release once a month, because someone has to click through the whole shop before each release, and that takes four days. Small fixes wait for weeks.

**Our biggest risk:** The invoice code. Maria wrote it, Maria understands it, and Maria has six weeks of holiday this year.

**3. Our priorities**

| Priority | Which company goal it helps | What we will do | How we will measure it | Owner |
|---|---|---|---|---|
| 1. Company accounts | Larger customers | Let a company have several users, and let one of them approve the orders of the others | From 0 to 10 business customers using it by September | Lead, shop team |
| 2. Release every week | Both | Automatic tests for checkout and invoices, so that the four days of clicking go away | From 1 to 4 releases a month by June | Lead, platform |
| 3. Fewer orders fixed by hand | Cost per order | Check the address and the stock before the customer pays | From 60 to 20 corrections a week by December | Lead, orders team |

**4. What we will not do**

We will not build a mobile app this year. Marketing would like one, and it is a reasonable wish, but business customers order from a desk and they come first. We will talk about it again in January.

We will not move to another programming language. Some of us would enjoy it. It helps neither of the two goals.

**5. How we decide**

If a customer never sees it, we buy it. And the invoice code is only changed by two people together, until at least three of us can work on it alone.

**6. What we need**

| Need | Cost or time | What happens without it |
|---|---|---|
| A tester who can write automatic tests | One salary from March | The developers write the tests, and weekly releases come next year instead of in June |

**7. What could prove us wrong**

If the first three business customers have company accounts and nobody uses the approval step, we misunderstood why we were losing them. In that case we stop and go to visit two of them before we build anything else.

</details>

## What usually goes wrong

The section on what you will not do stays empty, because it is unpleasant to write. Someone in the company wants each of those things. Tell them in person before they read it on the page.

Or the document gets written, praised in a meeting, and never opened again. You can prevent this by using it out loud. The first time you say "this is a good idea and it is not one of our three, so not this quarter", people will understand what the page is for.

## Learn more

- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) by Will Larson. Explains how to build a strategy from choices you already make.
- [Crafting Engineering Strategy](https://craftingengstrategy.com/) by Will Larson. Goes deeper, with cases from real companies.
