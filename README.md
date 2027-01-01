# How to Improve Self-Control? (CTDP & RSIP)

**English** | [中文](README.zh-CN.md)

> **Author**: edmond (Ph.D. candidate in Physics, Technical University of Munich)  
> **Source**: [Zhihu Answer — How to Improve Self-Control?](https://www.zhihu.com/question/19888447/answer/1930799480401293785)  
> **Published**: 2025-07-21 (Last edited: 2026-12-27 05:20 · Germany)  
> **License**: Open-sourced under an MIT-style license at the end of the original post (free to use, copy, modify, and distribute with attribution to the original author).

---

### **I hope this article becomes the most hardcore technical discussion on self-control on the Chinese internet to date (2025)—bar none.**

Perhaps that goal sounds a bit bold, but if you're skeptical, let me invite you to skim quickly down the page to get a feel for the style and substance—it might boost your confidence just a little. :)

**The core idea I want to convey in this article is this: self-control doesn't have to be purely a psychological or physiological problem. It may also be an interdisciplinary engineering problem—one we can tackle using ideas from mathematics, physics, and complex systems science.**

**—Guided by that premise, a fascinating possibility emerges: even without deadlines (DDLs), environmental constraints, or any external supervision whatsoever, you can exert lasting, profound control over your own behavior—and even reshape the long-term steady state of your entire life—using just a few abstract yet ingenious thought experiments.**

**(Of course, I should make one important disclaimer: even the most powerful methodology can only partially address behavioral challenges. Many severe neurological or pathological conditions still require professional medical care.)**

To test this idea, as someone who has struggled with severe ADHD and self-control issues since childhood, I spent more than a decade—from elementary school all the way to my Ph.D.—enduring countless rounds of trial and error before gradually uncovering the two generations of self-control technology presented here. With zero external constraints and no medication, they helped me go from "struggling endlessly yet unable to focus for a single hour" to "studying focused at home all day for months on end, without a single DDL."

**That's why writing this article has long been a wish I felt compelled to fulfill: I want to offer it as a gift to everyone who, like my former self, has been tormented by ADHD and executive dysfunction. Dear stranger, I only hope this helps you—and anyone else who is suffering—even if it eases just a tiny fraction of the pain that poor self-control brings.**

Next, I'm going to walk you through these two methods step by step. **They are called the Chained Time-Delay Protocol (CTDP) and the Recursive Stabilization Iteration Protocol (RSIP). Their angle is quite different from the popular internet advice focusing on "putting down your phone," "making a plan," "breaking down goals," "reward-and-punishment systems," "delayed gratification," "intrinsic motivation," or "habit trackers."**

**—What I want to do is abstract out the underlying mathematical and physical mechanisms of everyday behavior, drawing on behavioral economics, physics, and psychology to crack (at least in part) those familiar self-control nightmares: procrastination, difficulty getting started, quitting halfway, and slumps in form.**

Of course, along the way I'll introduce a few basic mathematical and physical concepts; fully grasping every detail might take a touch of first-year college calculus. Don't worry, though—I'll do my best to use clear, accessible popular-science language, giving qualitative and semi-quantitative conceptual explanations. On top of that, to make sure fellow readers with attention difficulties can actually make it through, this piece is written in an ADHD-friendly conversational style, interspersed with illustrations and organized into numbered sections.

**One quick tip: as you read, all sorts of questions will probably pop into your head (for instance, when you hit the Sacred Seat Principle, you might wonder, "What if I cheat?" or "What if I become reluctant to even sit down in it?"). Please don't panic—usually the very next section addresses those exact doubts. And many limitations of the first-generation method will be examined and solved in the second-generation method introduced after Section 13. So take your time, read slowly, and don't rush. :)**

### **1**

**Before we dive into the formal discussion, let's consider the most everyday scenario imaginable:**

Suppose it's 7:00 p.m. You've just finished dinner and sat down at your desk. In front of you sits the homework you planned to finish or a paper you wanted to read. At that exact moment, your phone screen lights up—you catch a glimpse of an intriguing notification from Xiaohongshu. Now you face two choices:

- **Play on your phone:** You get instant relaxation and pleasure. However, it threatens to derail tonight's study plan and will likely leave you feeling anxious and guilty afterward.
- **Go study:** You face instant boredom and fatigue. However, it will ease the pressure of your recent workload and actually help your academics.

Faced with this exact choice, almost everyone with weak self-control ends up scrolling through videos all night and hating themselves for it later. Why on earth does that happen?

This is the single most classic toy model in the entire problem of self-control. People have thrown endless concepts at it: willpower models, dopamine, reward-and-punishment schemes, goal decomposition, delayed gratification, environmental design, psychological priming, identity framing, to-do lists—an ocean of academic jargon, rules of thumb, and folk remedies.

**In this article, however, I'm going to try explaining it with one clean mathematical model.**

### **2**

**Here is the first assumption of this article: when a person faces a behavioral choice, their true inclination toward any given option can be decomposed mathematically into the integral—from right now (** $\tau=0$ **) out to infinity—of the product of that behavior's Future Value Function** $V(\tau)$ **and a Weight Discounting Function** $W(\tau)$ **:**

$$I=\int_0^{\infty}V(\tau)\cdot W(\tau)d\tau$$

where:

- **The Future Value Function** $V(\tau)$ **represents the value that you, right now, perceive this behavior as bringing at each future moment** $\tau$ **;**
- **The Weight Discounting Function** $W(\tau)$ **represents how heavily you weight the value arriving at each future moment** $\tau$ **.**

**If you know even a little behavioral economics, you'll recognize this immediately as the equivalent integral form of the classic Hyperbolic Discounting model. What it reveals is that when we make a choice, we don't simply sum up all "future values" equally and decide—we act on a weighted sum across all future moments. Generally speaking, immediate value gets a much higher weight, while distant future value gets a much lower weight.**

![Figure 1](images/fig_00.jpg)

Take that exact "study vs. scroll your phone" example:

- **If you choose to study**, in the short run you face Switching Cost and boredom, so $V(\tau)$ is negative; in the medium term, the stress relief and satisfaction of making progress turn $V(\tau)$ positive; and further into the future, the impact of a single study session gradually fades away, so $V(\tau)$ drifts back toward 0.
- **Scrolling your phone is the exact opposite:** short-term instant gratification makes $V(\tau)$ positive; in the medium term, derailing your plans triggers anxiety and guilt, flipping $V(\tau)$ negative; and in the end, one evening wasted on your phone won't ruin your life, so $V(\tau)$ slowly returns to 0 as well.

Ideally, if the weight function $W(\tau)$ were a flat constant, the net total value of studying would obviously crush playing on your phone.

**Unfortunately, our brains tend to be extraordinarily shortsighted: the weight function** $W(\tau)$ **is sky-high in the near term and plummets rapidly toward zero in the long term.**

**Under this myopic weighting, scrolling your phone scores a massive advantage when its short-term pleasure gets multiplied by a huge weight. Its integral ends up towering over studying—and that's why we pick up the phone.**

**Note 1: Many people wonder about the scope of this model. Truth be told, it's fundamentally just a straightforward temporal weight decomposition of hyperbolic discounting. That decomposition is mathematically trivial; even so-called "complicated situations" are naturally absorbed right into the functions themselves. For example:**

- **Low energy or physical exhaustion → $V(\tau)$ for studying/working shrinks sharply because you have to fight through fatigue;**
- **An unmovable commitment → $V(\tau)$ for any action that conflicts with it plummets because the cost of skipping it is too high (otherwise it wouldn't be unmovable).**

**Note 2: Throughout this article, we treat these two functions as "defined conceptually without solving for explicit forms," using only qualitative analysis to guide strategy design. In fact, because precise quantitative measurement is unrealistic in many real-world settings, qualitative models like this are standard tools across economics and psychology.**

**For instance, when microeconomics uses utility functions to explain consumer behavior, it doesn't need to calculate the exact "happiness score" of eating one apple—proving that the marginal utility curve slopes downward is enough to build a decision model. Similarly, the payoff matrices used in game theory are often hard to quantify precisely, yet as long as the structure holds, they yield plenty of classic conclusions.**

### 3

In fact, you'll discover that this seemingly simple mathematical model can explain almost every classic scenario in daily life:

![Figure 2](images/fig_01.jpg)

**Take the phone-scrolling example again. Say you finally caved and picked up your phone, telling yourself you'd only play for a minute. What happens next?**

The moment you pick it up, the exact same story loops endlessly:

- After finishing short video A, the immediate temptation of watching short video B beats putting down the phone;
- After finishing short video B, the immediate temptation of watching short video C beats putting down the phone...

From your perspective at every single moment, $I(\text{short videos}) > I(\text{put down phone})$ holds true—so at every single moment, you choose to watch just one more video.

And just like that, you scroll the entire night away until 2:00 or 3:00 a.m., when the cost of staying up too late finally grows steep enough to offset the allure of another video—and you crawl into bed filled with regret.

(Of course, for some people, the anxiety and self-loathing of staying up late grow so unbearable that the psychological cost of *putting the phone down* keeps climbing, and they end up pulling an all-nighter.)

**Now flip it: what if you had chosen to study from the very start? You might be surprised to find that once you genuinely get absorbed, continuing to study actually feels easier and easier—you even lose interest in checking your phone.**

**This is the classic "Switching Cost" phenomenon:** whenever we switch from one task to another, the act of "switching" itself naturally carries psychological resistance. In our model, that's easy to picture: to pull yourself out of your current activity, you have to halt what you're doing, flush the working memory already loaded in your brain, and forcibly spin up a brand-new behavioral pipeline.

**Mathematically, that cost acts like inserting a negative impulse function right at the most sensitive spot:** $\tau=0$ **!**

That's why once you sink into indulgence it's so hard to climb out—and why once you start working it's so much easier to keep going.

(To keep future diagrams tidy, I won't draw this switching-cost impulse separately; I'll automatically fold it into the value function $V(\tau)$.)

![Figure 3](images/fig_02.jpg)

**Still, there *are* times when we effortlessly resist the temptation of our phones—like exam week, or the night before a major DDL.**

As mentioned earlier, on a normal day the short-term pleasure of scrolling only causes some medium-term anxiety; it doesn't truly change the course of your life.

Exam week is a different animal—if you keep bingeing short videos now, you'll fail the course, trigger a chain of serious consequences, and maybe genuinely alter your life trajectory.

Suddenly, the long-term negative value of scrolling balloons so massively that even multiplied by a tiny weight, it bulldozes the short-term temptation! That's why exam-week scripts usually feature a razor-sharp threshold: cross a certain point in time, and your hours invested shoot straight up. The old saying that "the DDL is the number-one productive force" comes straight from this mechanism.

(Of course, for some people, the sheer gravity of those consequences makes "going to study" feel crushing too—raising the switching cost so high that the closer the DDL looms, the more paralyzed they become, until they really do fail.)

**There are countless examples like this. For any single behavior, it's fair to say our self-control succeeds or fails based on one thing only: whether the temporal distribution of the value function** $V(\tau)$ **works in our favor.**

### 4

Since $W(\tau)$ captures humans' innate "shortsightedness"—stubbornly hardwired on short timescales and difficult to rewrite at its root—**we can ask a Kantian question: how is self-control "even possible"?**

That brings us to the second assumption of this article:

**Every effective short-term self-control strategy humans have ever invented essentially constructs a transformation of the value distribution function,** $V(\tau)\rightarrow V'(\tau)$ **, nudging our behavioral inclination closer to what a rational decision would pick.**

Here are a few examples:

- **Useless Method 1 (Distant Rewards):** Self-motivation, visualizing "your glamorous future life after succeeding," or "gamification" where you award yourself points for every study session. This merely adds a positive linear nudge onto the far tail of studying's $V(\tau)$—and because distant weights are minuscule, it's all effort and no payoff, usually completely useless.
- **Useless Method 2 (Distant Punishments):** Promising to punish yourself if you scroll your phone, or forcing yourself to go for a run or write a self-criticism essay afterward. That inserts a negative value far out on scrolling's $V(\tau)$—equally useless.
- **Slightly Useful Method 3 (Near-Term Punishments):** Locking your phone away, or getting someone to supervise you. This raises the immediate switching cost of indulging—inserting a negative dip near the front of its $V(\tau)$. This actually helps a little.
- **Useful Method 4 (Nonlinear Compression):** Take the familiar Pomodoro Technique. Under the hood, once a study block starts, it transforms the $V(\tau)$ of "quitting halfway": it bundles the sunk cost of the entire Pomodoro together and nonlinearly compresses it right into the present moment. That's a genuinely useful approach—and we'll unpack it in detail shortly when we introduce CTDP (our first-generation technology).

To measure how effective these methods are more intuitively, we can even define a metric: the Gain ($G$) of a self-control strategy:

$$G=\frac{I'(\text{rational})}{I'(\text{indulgence})}/\frac{I(\text{rational})}{I(\text{indulgence})}$$

Put simply, it's the ratio of rational-to-indulgent inclination after applying the strategy divided by the ratio before (assuming both are positive). Test the vast majority of mainstream "self-control hacks" on the market with this metric, and you'll find their Gain is pathetically low. **Either they fiddle exclusively with the near-zero-weight distant tail, or they don't even act on the value function** $V(\tau)$ **at all!**

Clickbait motivational slogans like "Just do it," "Remind yourself you always have a choice!", or "Ask yourself what you *truly* want" somehow rack up tens of thousands of likes on Zhihu and Douyin—which tells you just how dismal the average level of discourse around self-control really is.

And the people who *do* manage to stay disciplined using those self-help fluff platitudes (many of whom are genuinely impressive individuals) aren't succeeding because the slogans are brilliant. They already possess strong habits, supportive environments, and favorable baselines—they're just one tiny nudge shy of self-control, so even a feather-light push tips them into positive action.

Tragically, precisely because those built-in advantages carry so much weight in personal achievement, the people who have them rarely need to hunt down truly potent self-control strategies. When they succeed and share their shallow tips, those tips become the most widely circulated popular wisdom—a counterintuitive form of Survivorship Bias that we'll examine much more deeply at the end of this article.

### 5

**Now, here's where things get fun.**

**With this mathematical foundation in hand, we can engineer an extraordinarily clever strategy that applies nonlinear compression and linear shifting to** $V(\tau)$ **at different points in time—extracting astonishing positive Gain for a single rational action.**

Better yet, it knocks out the three most stubborn diseases of self-control in a single stroke: **quitting halfway, the Broken Windows Effect, and difficulty getting started.**

And the whole thing rests on three core principles.

**The first core principle is the "Sacred Seat Principle."**

Let's run a quick thought experiment:

Imagine you're in a study room filled with plenty of open seats. One day, on a whim, you designate *one* specific chair as the "Sacred Seat," and decree the following game rule for it:

> **Sitting in any other seat comes with zero restrictions—do whatever you want. But the instant your butt touches this "Sacred Seat," you must study with 100% focus at your absolute best for one full hour. Conversely, if you aren't confident you can stay focused, you are flat-out forbidden from sitting there—pick an ordinary seat instead.**

In short, this "Sacred Seat" must never be defiled by an unfocused butt.

**Of course, merely daydreaming about a rule like this doesn't magically grant it real authority. But what if you actually follow through once?**

**One day, you really sit down—and the second your butt hits the cushion, you genuinely study with razor-sharp focus for a full hour.**

**Then something remarkable happens: from the very moment you successfully execute that rule once, this purely imaginary seat actually acquires value in your mind! From then on, the odds that you'll carelessly plop down in it and scroll your phone plummet below where they were before!**

Now add one more game rule:

> Record that first focused session as #1—your "Genesis Block." From then on, every full hour of successful focus serves as Proof of Work, appending a numbered record to this "Sacred Seat": the second success is #2, the third is #3, the Nth is #N... But if you fail even once—say you scroll your phone in that seat, or get up and leave after ten minutes—the entire record is wiped clean, and next time you must start over from #1.

**As this chain grows longer and Proof of Work piles up**, the value of this fictional seat compounds again and again. By the time your Task Chain reaches **#10, #20, #30**, the constraint of the rule feels practically physical—you might even walk on eggshells, barely daring to breathe out of respect for the rule.

**Yet here's the paradox: as the chain lengthens and you slowly get used to the rule (and as accumulated "Mandatory Precedents" later soften its edges), you may look ultra-cautious on the outside—but inside, this strong constraint brings not fear or stress, but an unprecedented sense of calm and security.**

**That's a deeply counterintuitive psychological phenomenon:** because "zoning out in this seat" now feels unthinkable, your brain stops burning willpower in a tug-of-war between "keep going" and "give up." You only feel anxious in that purgatory of being "unable to grind hard enough to succeed, yet unable to lie flat in peace." When you have *no choice*, you actually relax—just like reading on a plane with no Wi-Fi or taking an exam in a silent hall. Forced into focus, you effortlessly slip into flow.

Note: The "Sacred Seat" is only an example. In practice, it can be *any* distinctive object or cue: a stool, a hat, even a message sent to your alt WeChat account.

In real life, a visible, tactile, portable cue works best. Right now, my own Sacred Seat is "taking three deep breaths and putting on a blue cap." Once I do it, I *must* focus for one full hour.

**Tip: If you've read this far, why not try launching your very first Sacred Seat task right now—with the goal of "finishing the rest of this article"? You might be surprised how effortlessly you breeze through a long read~**

**(Sharp reader that you are, you've probably already spotted two glaring issues: "What if the rule collapses?" and "What if I refuse to sit down?" Relax—those are literally what Sections 8 and 9 are here to solve.)**

### 6

**This uncanny constraining power actually taps into a very human obsession: keeping a streak alive.**

Tons of fitness and learning apps feature "daily streak" counters. Plenty of people force themselves to grind out five minutes of vocabulary flashcards even when half-asleep, just to protect a "365-day streak" on Duolingo. Someone ten days into quitting smoking or drinking finds it noticeably harder to cave than they did on Day 1.

**—A purely imaginary streak is enough to wield almost absurd authority.**

**Look closer, and that authority really comes from two sources:**

- On one hand, the longer the streak lasts, the more real time and energy you've poured into protecting it. Behind every successful node in the chain sits authentic, decentralized, tamper-proof "Proof of Work."
- On the other hand, the streak also generates a wonderfully self-reinforcing "expected future value": you believe the streak is valuable → you fear losing it → so it constrains your behavior → that constraint helps your future self-control, which now relies on it → making the streak even *more* valuable. Higher value builds stronger constraint; stronger constraint boosts future expectations; higher expectations push value even higher...

**Crucially, every "streak" carries an inherent all-or-nothing fragility: the second you break it, every ounce of that hard-earned sunk cost and expected future value vanishes instantly and completely at** $\tau=0$ **!**

![Figure 4](images/fig_03.jpg)

That is the mathematical essence behind the "Sacred Seat Principle": **a nonlinear compression transformation of** $V(\tau)$ **.**

**The moment you sit in that seat, the past value invested across every node in the entire chain—plus its expected future value—gets violently compressed inside the value function of "quitting focus," coalescing into a razor-sharp negative spike right near the origin (** $\tau=0$ **). Any short-term temptation trying to break the rule has to go head-to-head immediately with the entire accumulated *and* future value of the chain.**

**And the real beauty is that this holds continuously at *every single second* of the focus session. Once enough sunk cost accumulates, no short-term temptation on earth can clear a barrier that massive.**

**At that point, the gap between sticking with it and quitting becomes so astronomically wide that "quitting" doesn't even register as an option. You bypass the internal wrestling and willpower drain entirely, gliding naturally and frictionlessly into flow.**

**(Note: Mileage varies by person. If you're completely indifferent to sunk costs—or overwhelmingly sensitive to them—this method may not be the right fit.)**

### 7

**This "all-or-nothing" value-bundling mechanism is also why many classic self-control techniques actually work:**

Take the Pomodoro Technique. Each Pomodoro timer acts like a "mini Sacred Seat": it packages and binds the sunk cost and expected value of the entire focus block into a single "tomato." Slack off or quit mid-Pomodoro, and you instantly eat the full loss of throwing away the whole tomato.

That shifts every moment's mental trade-off from "immediate temptation vs. this one second of work" to "immediate temptation vs. the compressed total value of the entire tomato"—which is one of the Pomodoro Technique's sharpest hidden engines.

Here's another familiar experience:

One day you stumble across a brand-new self-control method. It sounds brilliant, so you jump in eagerly. At first—even if the method is secretly garbage—it feels like pure magic.

Then, strangely, a few days later the novelty wears off. You start bending the rules, the method's power evaporates, and you eventually toss it in the trash.

That's a kind of "beginner's grace period" illusion: **almost any self-control technique looks like it works during its first few days, but what's really doing the heavy lifting often isn't the method itself—it's your *expected future value* for it.**

**When you pin your hopes for future discipline onto a new method, that very expectation briefly breathes real authority into it.** If the underlying method is flimsy, however, that borrowed authority can't survive the messiness of real life for long. The first slip-up or bit of wear and tear sets off the Broken Windows Effect, collapsing its credibility and value overnight.

And here's the single prettiest feature of the "Sacred Seat" design: across time, it is naturally **distributed and decentralized**. It is only accountable for the hand-picked, purified state when you're actually sitting in that seat—never exposed around the clock to the fluctuations of your day-to-day mood. That keeps wear and tear to an absolute minimum.

In other words, after completing node #1 at peak focus, you can go out to dinner, have a few drinks, play video games, and slack off for days or even a whole week. When you finally walk back into the study room to start #2, the Sacred Seat is still the Sacred Seat—its authority hasn't faded a millimeter.

### 8

**Still, even inside this curated state, the "Sacred Seat Principle" isn't completely airtight.**

Earlier I said that once you sit down, you have to focus at your "absolute best" for an hour. Fair question: how on earth do you define "absolute best"?

- If I step out for a bathroom break, does that still count as "absolute best"?
- If I answer a phone call or grab a delivery, does that still count?
- If someone texts me and I fire off a quick reply, does that still count?
- And if *all* of those count... surely scrolling my phone for two quick videos still counts as "absolute best," right?

You quickly realize the "ideal state" doesn't exist. The moment any self-control system hits the real world, it has to confront messy, ever-shifting edge cases.

**At its core, self-control is an arms race—a game of offense and defense between "rational you, who writes the rules" and "impulsive you, who faces temptation." Any self-imposed constraint dreamed up by rational you is really equivalent to a huge bundle of tiny, implicit "sub-constraints." Across countless repeated rounds, every single sub-constraint will get poked, tested, and challenged:**

- If you grant yourself flexible discretion, the rule's authority erodes away in an endless parade of "just this once, never again" rationalizations—triggering the Broken Windows Effect until the whole thing is riddled with holes.
- Yet if you allow *zero* exceptions, the rule becomes rigid and brittle—and the first time you hit an unbearable situation, the entire system shatters instantly and completely.

A classic case in point: during my senior year of high school, I used a wildly dramatic, *chuunibyou* "legislation" tactic—swearing or amending solemn oaths before bed each night to bind my daytime self. It carried me through high school's heavily structured environment, but the second I hit the freedom of college, a few violations shattered it completely and I abandoned it.

**Soft rules rot; rigid rules snap. This "progressive Broken Windows Effect" is the root reason why the vast majority of "gamification" and "rule-setting" systems are doomed to fail sooner or later. What game the player is playing doesn't matter—what matters is separating the player from the referee.**

**So our second core principle introduces an overt, game-theoretic masterstroke: the "Mandatory Precedent Principle."**

**(Note the Chinese pun: it's *xià bì wéi lì*—"always from now on"—not the usual idiom *xià bù wéi lì*—"never again"!)**

Since you already know deep down that a single "never again" inevitably breeds a thousand future excuses—

why not invert the logic and force yourself into "always from now on"? In other words, **legally obligate your future self to keep cheating the exact same way!**

![Figure 5](images/fig_04.jpg)

Specifically, whenever you face a judgment call over a suspected violation, just like classic Anglo-American common law (case law), you are permitted to pick *only one* of two verdicts:

1. Declare the "Sacred Seat" rule completely violated right then and there: snap the chain, wipe *every* recorded node to zero, acknowledge that its authority is totally reset, and honestly restart from #1 next time;
2. Declare the behavior *allowed*—with the binding stipulation that whenever the same situation arises in the future, it *must* be allowed universally. For the rest of this chain's entire lifetime, the rule permanently forfeits all authority over that behavior.

**Your "absolute best" is no longer dictated by any rigid subjective or objective standard—it emerges dynamically from an accumulation of "legal precedents":**

- Does a bathroom break still count as "absolute best"? Sure—but if it counts today, it *must* count every time hereafter.
- Does replying to a text still count? Sure—but if it counts today, it *must* count every time hereafter.
- Does two minutes of short videos still count? Sure—but if it counts today, it *must* count every time hereafter.

Suddenly, you're no longer weighing a single isolated slip-up. You're deciding whether to permanently surrender the rule's authority over that behavior *right now*. Staring you dead in the face is **the true long-term cost of legalizing it.**

Look how the landscape shifts in your head:

- For behaviors rational you knows shouldn't be allowed (like scrolling your phone), sitting in that seat makes one thing crystal clear: grant this "exception" today, and on every future visit you'll cite today as "binding precedent" to slack off (in fact, the rule *orders* you to!), with no way to ever outlaw it again.
- For behaviors rational you knows genuinely *should* be allowed (like using the restroom), future you can step out with a clear conscience and zero fear of damaging the rule's credibility.

In the end, the ruling you hand down actually converges on the smartest long-term rational choice. From a game-theoretic perspective, present-focused you (the player) and future-focused you (the referee) arrive at a remarkable truce—**you and yourself strike an intertemporal Nash equilibrium.**

Run this mechanism long enough, and instead of corroding and collapsing like conventional systems, your rule's boundary tightens slowly, in an $\epsilon-n$ fashion, with a precision that is "always just good enough"—steadily converging toward the true rational boundary: flexible enough for genuinely necessary exceptions, ironclad against needless self-indulgence.

**That is the sheer elegance of the Mandatory Precedent Principle.**

### 9

Great—now we have a pristine "Sacred Seat." Except a brand-new problem immediately rears its head:

**The more sacred the seat becomes, the more terrified you are to sit in it.**

Sure, the state you hit *while* in the Sacred Seat is glorious. Problem is, the seat has grown so lofty and demanding that the commitment implied by sitting down feels crushing. You grow increasingly reluctant to ever plop down—the classic "difficulty getting started" trap.

That's also why people love saying "perfectionism causes procrastination" ("perfectionism" here is simply sky-high expectations inflating the Switching Cost).

**Enter our third core principle: the "Linear Time-Delay Principle."**

**Mathematically, it gives us a wonderfully elegant way to outsmart the discounting function** $W(\tau)$ **—killing the age-old curse of "difficulty getting started" in one clean shot.**

Let's run one more quick thought experiment:

- Grab a textbook procrastinator and ask, "Do you feel like starting to study *right this second*?" Nine times out of ten, they'll shake their head and refuse.
- Now rephrase: "Okay, would you be willing to start tomorrow afternoon?" Or even closer: "How about 15 minutes from now?" **This time, they'll probably say yes! And the longer the delay, the higher the odds they agree.**

![Figure 6](images/fig_05.jpg)

**Why does this bizarre shift happen?**

Let's plug it right back into our mathematical model:

- When you debate "should I start studying *right now*?", as we saw earlier, the negative upfront dip of $V(\tau)$ sits smack in the ultra-high-weight zone of $W(\tau)$—triggering fierce resistance.
- When you debate "should I start *15 minutes from now*?", the math transforms completely: you are literally **shifting $V(\tau)$ 15 minutes down the timeline** into a **relatively flatter stretch of $W(\tau)$!** Compared to the indulgent option, that nearly erases its massive short-term handicap.

This also explains a shockingly common everyday quirk: our blind, starry-eyed optimism about our future self-control.

Under hyperbolic discounting, the weight drops steeply at first and flattens out later—the weight 10 minutes from now and 1 hour from now might be worlds apart, yet the weight 1 day + 10 minutes from now and 1 day + 1 hour from now are practically identical.

Whenever we choose on behalf of future us, we're effectively integrating a shifted $V(\tau-\Delta\tau)$ against $W(\tau)$, neatly sidestepping the razor-sharp cliff near zero. The farther we push the shift, the flatter the slice of $W(\tau)$ involved, and the closer our verdict slides toward pure rationality. That's why we draft wildly ambitious summer plans and innocently pick up our phones swearing we'll stop after five minutes.

**Now comes the grand finale of the whole method:**

Alongside our Main Task Chain, we construct a parallel "Auxiliary Chain"—**equally protected by the Sacred Seat Principle, equally governed by "Mandatory Precedent" in every situation**—defending one absurdly simple rule:

1. Define a tiny, effortless reservation cue—for example, snapping your fingers;
2. The instant you trigger that cue, within the next 15 minutes you must— **SIT! YOUR! BUTT! IN! THAT! SACRED! SEAT!**

In self-control, channeling a flood beats trying to dam it up. The best way to defeat procrastination is to first acknowledge and respect it.

Since the threshold for "booking a start 15 minutes from now" is vastly lower than for "starting right now," present you fires off the reservation with zero stress.

Fifteen minutes later, all the past and future value of that Auxiliary Chain compresses and crystallizes at $\tau=0$ into a sky-piercing firing pin—slamming straight through the door of "Switching Cost" and "difficulty getting started."

(Quick embarrassing confession: right after I invented this, I couldn't sleep one night and accidentally snapped my fingers. Long story short, I had no choice but to drag myself out of bed at 3:00 a.m. and study for an hour.)

Now, combining all three core principles, we finally arrive at the complete first-generation self-control technology:

**The Chained Time-Delay Protocol (CTDP)**

### 10

**Here is the complete specification of the Chained Time-Delay Protocol (CTDP):**

CTDP is a behavioral constraint strategy built from three core principles (the Sacred Seat Principle, the Mandatory Precedent Principle, and the Linear Time-Delay Principle). In practice, it asks you to maintain two parallel chains (a Main Chain and an Auxiliary Chain) and strictly follow the steps below:

### **Main Chain (Task Chain):**

1. **First, designate a specific object or cue as your "Sacred Seat"** (remember, "Sacred Seat" is just a metaphor—it can be anything: a particular chair, a special pen, a hat, even a message sent to your alt WeChat account).
2. **The instant you trigger that cue, you must complete a clearly defined focus task at your "absolute best."**
3. Every time you finish a focus task successfully, log a new node on the Main Chain: your first success is #1, your second is #2, your third is #3, and so on.
4. If at any point mid-task you appear to do something incompatible with your "absolute best," you must pick exactly one of two options (the "Mandatory Precedent" principle):
   - Declare the entire Main Chain immediately failed, wipe all currently accumulated node records clean, and restart from #1 next time;
   - Declare the current behavior allowed—with the condition that from now on, it must be *permanently* allowed in all future sessions and can never again be treated as a violation.

### **Auxiliary Chain (Reservation Chain):**

1. **Define a simple reservation cue—such as snapping your fingers or setting an alarm—signaling that a main task will begin in 15 minutes.**
2. Once you trigger this reservation cue, within the next 15 minutes you must trigger the cue corresponding to your Sacred Seat and start a Main Chain task.
3. If 15 minutes pass without you triggering the Sacred Seat cue, the exact same "Mandatory Precedent" principle applies:
   - Either wipe the Auxiliary Chain's entire record clean and accept that it failed;
   - Or allow the current circumstance—permanently stripping the Auxiliary Chain of all authority over that circumstance from then on.

**And there you have it: by combining nonlinear compression (Sacred Seat) + case-law enforcement (Mandatory Precedent) + linear time shifting (reservation mechanism), we drag distant value into the present and shove immediate costs into the future—neatly hacking difficulty getting started, the Broken Windows Effect, and myopic decision-making.**

Early in a chain's life, every node is nearly spotless, so "expected future value of this chain" supplies the constraining force.

Later in a chain's life, even though individual node quality may dip slightly as precedents accumulate, the positive feedback of a long winning streak—backed by the sheer sunk cost behind it—more than offsets that erosion.

**Using nothing but a handful of thought experiments, we've engineered a self-control strategy that conjures huge Gain for rational action almost out of thin air—even with no external supervision and depleted willpower. Better yet, its authority comes entirely from each node's Proof of Work, accountable only to these distributed, hand-picked nodes rather than exposed to the daily noise of fluctuating mood (which is precisely why streak-style "daily check-ins" mathematically tend to collapse).**

**With CTDP, any task that matters becomes simultaneously easy to start, easy to stick with, and resilient over the long haul—that seemingly impossible trinity? We take all three.**

### 11

**Of course, the version of CTDP described so far is mostly the idealized edition. In real life, applying it is far more flexible—and way more fun.**

For instance, **does the "Sacred Seat" really have to be a physical chair?**

Not necessarily. It can be any concrete, easily distinguishable marker. The one I personally use in daily life is a dedicated secondary WeChat account: every time I start a task, I send it a message to trigger the session, while also logging the node and my target statement.

![What CTDP looks like on the surface](images/fig_06.jpg)

*What CTDP looks like on the surface*

**Second, the task chain itself doesn't have to march strictly linearly (`#1`, `#2`, `#3`…). You can build a top-down hierarchical structure instead:**

- For example, three unit-level nodes can form a 3-hour Task Group, denoted `##1`;
- Three Task Groups form a day-level Task Force, denoted `###1`;
- Three Task Forces form a three-day Task Column, denoted `####1`;
- Two to three Task Columns can then be managed under a week-level Task Cluster, denoted `#####1`.

**And each level can have its own rules. For instance, a `##` Task Group can require that once each of its first two `#` units finishes, you fire a reservation signal—chaining all three `#` units together. Just like a military chain of command, this "three-by-three" organization arranges a sprawling task chain cleanly from the top down!**

By the same token, a task unit doesn't have to consist solely of monotonous deep study. To lean into the slightly chuunibyou vibe, you can even divide them into different "branches of the armed forces":

Studying, running experiments, reading papers = **"Assault Unit"**; gathering information = **"Recon Unit"**; making plans = **"Command Unit"**; handling odds and ends = **"Special Ops Unit"**; working out = **"Engineering Unit"**; meal prep and cooking = **"Mess Unit"**…

**And a larger Task Force or Task Column can be composed like a modern combined-arms formation, blending multiple branches together—**

A main-battle Task Force focused on work might combine 7 Assault Units + 2 Recon Units;

A weekend logistics-and-recovery Task Force might combine 1 Command Unit + 3 Special Ops Units + 2 Engineering Units + 1 Mess Unit;

During a holiday, a three-day Task Column balancing exercise and self-study might be organized as 6 Assault Groups + 3 Engineering Groups.

![What CTDP actually looks like in practice](images/fig_07.jpg)

*What CTDP actually looks like in practice*

You'll notice that this task-chain structure naturally accomplishes what people always call "goal decomposition"—and the "gamification" doesn't even need to be bolted on artificially. Because when you're actually staring down a massive project, the vibe looks like this:

**Schedule, take this down—I'm making the following deployment adjustments:**

> **Reinforce the deadline defense line for next week's assignments with Task Force 4, Task Force 11, plus independent Recon Groups 15 and 16;**
> **Task Forces 2, 3, 7, 8, and 9, together with Assault Group 17 of Task Force 6, concentrate force to finish the notes;**
> **Assault Force 10 plus one Assault Group hold the TOEFL and GRE front, intercepting vocabulary due for review;**
> **Task Force 12 coordinates with twelve independent units to encircle and wipe out the knowledge gaps spotted earlier;**
> **Task Force 5 and the two Recon Groups of Task Force 6 run intel searches; Task Force 14 stays in place as the General Reserve—do not move them!**

![Figure 9](images/fig_08.jpg)

**Beyond that, there are a few other fun add-on tactics:**

**[Heir-Apparent Succession System]** To solve the classic problem of saying "screw it" and giving up entirely once a focus chain collapses (known in psychology as the **"What-the-Hell" Effect**), you can use a clever anti-collapse strategy to boost fault tolerance—creating different focus chains for different states:

- **Elite Focus Chain** (executed only when you're in peak form, your environment is friendly, and motivation is strong, ensuring as flawless a run as possible);
- **Standard Focus Chains** (several of them, executable in any state—including when you're tired, working in fragmented pockets of time, or unsure you can finish).

You only activate the Elite Focus Chain when you feel sharp and nearly guaranteed to nail it. If the Elite Focus Chain unexpectedly collapses, the Standard Focus Chain with the best record ascends the throne as the new Elite Focus Chain—neatly sidestepping the post-collapse spiral into giving up.

**[Two-Stage Reservation Signal]**

In real combat, relying on a single reservation signal can still be too fragile—sometimes the 15 minutes are up while I'm in the bathroom or outdoors, so starting immediately isn't realistic. So I built in two trigger signals as a buffer:

- **Reservation Trigger Signal:** a single finger snap. Once triggered, you must execute the "Instant Trigger Signal" within 14 min 30 s (keeping a buffer so you don't accidentally blow past the full 15 minutes);
- **Instant Trigger Signal:** three finger snaps. Once triggered, you must begin the task **as soon as possible** given your current conditions.

**[Recon Task]**

What if start-up resistance is still too high even with a reservation chain? You can also set up a lightweight **"Recon Task"**: you only need to focus for 5 minutes to count it as complete, and if you catch your groove, you have the option to extend it to 60 minutes.

That keeps the friction to start a Recon Task dirt-low. Once you've genuinely focused for 5 minutes, you'll probably want to keep going; and if you truly hit a terrible state where you can't push through, you can abandon it guilt-free without leaving a scratch on your task chain.

Finally, this combination of "Sacred Seat + Mandatory Precedent + Linear Time-Delay" can easily be generalized to virtually any corner of life:

- To start a run, for instance, you could use a specific hand gesture as your reservation signal—perform it `n` times, and you're committed to running `5 × n` minutes;
- To tackle the classic ADHD struggles of procrastinating on showering or leaving the house, you can set up dedicated shower reservation signals and leave-the-house reservation signals.

**Taken to its logical conclusion, you can practically "remote-control" your own daily life with simple gestures or actions—defeating procrastination in an extraordinarily effortless, elegant way.**

---

### 12

**Up to this point, the first generation of self-control technology has been laid out in full.**

Looking back, whether in terms of underlying principles, practical execution, or sheer cleverness of design, this toolkit already far surpasses the surface-level motivational slogans, to-do lists, and gimmicky gamification apps floating around out there.

Sure enough, in the years right after CTDP was born, it produced astonishing results in my own life.

To be completely honest, my baseline self-control was abysmal: from elementary school through high school I was glued to video games day and night, plagued by ADHD for years, with messy study habits and chaotic daily routines. I couldn't pay attention through a single class my whole life, yet somehow still scraped into a top-tier (Project 985) Chinese university. In my early college years, once the external structure loosened, I couldn't even make myself study during finals week. That example earlier—the closer the DDL gets, the harder it is to study—was literally the old me. Rock bottom for self-control.

But once CTDP came along, for the first time in my life I achieved sustained self-discipline stretching across weeks and even months. With it, I could launch into tasks effortlessly and maintain intense focus for an entire day without feeling drained; my ADHD symptoms seemed to fade almost overnight. Not only did my grades climb dramatically in the latter half of college, I also went on an exchange program abroad, published a paper, conquered the TOEFL and GRE, and eventually completed a rigorous master's program.

During my peak stretches (like preparing for the TOEFL and GRE), it let me efficiently mobilize 8–10 hours every single day for two straight months—directing large-scale operations of a dozen-plus Task Clusters and hundreds of task units, executing every order on cue, advancing and retreating by the book, responsive as an extension of my own arm, seamless down to the last detail.

There was even one exam-prep stretch when I caught a cold for three days straight—and still managed to calmly calculate its exact impact on the exam fifteen days out, then smoothly pull eight or nine `##` Task Groups out of my General Reserve deployed seven days ahead to plug the gap.

![Figure 10](images/fig_09.jpg)

*(For instance, here's a schedule from over a month before one exam—each cell represents one `##`-level Task Group.)*

Faced with such unprecedented, high-octane discipline, I optimistically assumed the fortress of self-control was already built, and all that remained was minor touch-ups and maintenance.

Yet it didn't take long before I noticed CTDP wasn't working all the time. Specifically, I saw a stark polarization:

- When my overall state already favored self-control—especially when there was clear pressure and concrete goals like a DDL, such as exam-review season packed with urgent tasks—CTDP truly squeezed every drop out of that pressure, pushing my discipline to unprecedented heights. Nearly every hour obeyed like an extension of my own hand, effortlessly under command.
- When my overall state worked *against* self-control—like idle days at home, physical and mental exhaustion, or periods with no clear target—I often lacked even the willingness to fire the reservation trigger signal. Even when I forced myself to launch repeatedly, the whole thing collapsed after just a handful of `#` tasks.

So over the next three or four years, I tried countless times to patch and upgrade it. **Yet CTDP seemed to have exhausted the theoretical ceiling of self-control strategies operating from the microscopic lens of "a single 1-hour-scale behavior." No matter how I tweaked it, for years it didn't budge an inch; my self-control remained strongly episodic and environment-dependent.**

That bottleneck haunted me for years. It wasn't until five years later that I finally stumbled onto a deeper perspective that explained everything—and this is the most profound part of the entire essay:

**—shifting our gaze away from traditional ideas like "motivation," "rewards and punishments," and "constraints," and instead viewing the entire system through the paradigm of complex systems science, from the perspective of "scale."**

### 13

**From this new vantage point, the behaviors in our lives aren't made up of simple, isolated decision nodes described solely by the immediate** $V(\tau)$ **in front of us. Rather, they resemble a vast "Behavior Tree" woven from countless continuous, interlocking decision nodes.**

**In this Behavior Tree, the direction of every node depends heavily on the choices made at the nodes preceding it; and its macroscopic trajectory across every time scale is powerfully governed by factors operating at all sorts of scales, large and small, across our lives.** Crucially, the vast majority of those nodes are precisely the ones ill-suited for intervention by our bounded free will—or by self-control strategies driven by free will.

Think back to that phone-trap example from the very beginning:

One evening after dinner, telling yourself you'll "just scroll for a little bit," you flop onto the couch and reflexively open a short-video app.

Just as we analyzed earlier, after every single video you finish, you face the microscopic choice between "swipe to the next video" and "put the phone down." Unfortunately, $I(\text{short videos}) \gg I(\text{putting down the phone})$ holds at every single microscopic node—so at every single node, you can't put the phone down.

If you tallied up your entire history of past choices and calculated the probability of taking each branch, you'd find a staggering gap—maybe something like 99% to 1% (just a conceptual illustration here; no actual statistics required).

![Figure 11](images/fig_01.jpg)

Now we can introduce a pivotal assumption—the **"Bounded Free Will"** hypothesis:

> **Free will exists, but it is limited.** The smaller the gap in inclination between options, the higher the probability that free will can intervene effectively. At 60% vs. 40%, free will still has a fighting chance; when the gap grows massive—say 99% vs. 1%—free will is practically powerless.

In truth, the exact instant you flopped onto the couch and opened the short-video app, your behavioral state became like a fighter jet locked on by a missile radar—trapped inside a **"No-Escape Zone."** Once inside, the tiny flailing of free will cannot pull you free from within; **statistically speaking, you're a sitting duck.**

It isn't until anxiety about staying up late slowly builds and numbness from scrolling gradually creeps in—narrowing the preference gap back into the range where free will can actually intervene—that you finally manage to break out of the state.

In other words, the moment you chose to pick up your phone and lie down on the couch, **you had already decided—at a much larger scale—to flush away the next several hours.**

**Building on this observation, we can offer a sharper definition:**

> Whenever the probability gap across a sequence of decision nodes exceeds a certain threshold (say, 90% : 10%), we can approximately treat it as beyond the reach of free will. We then drop the low-probability option as negligible and coarse-grain those microscopic nodes together into a single composite **"No-Escape Zone."**

![Figure 12](images/fig_11.jpg)

Viewed from a larger scale, inside these "No-Escape Zones," those seemingly independent decision nodes have already been statistically pre-decided by larger-scale factors—immediate temptation, current mood, physical fatigue, and deeply ingrained habits. Meanwhile, smaller-scale "free-will" choices—like scrolling videos versus playing a game, or which specific clip to watch—fade into irrelevance.

### 14

**This phenomenon—where the relative importance of different influencing factors waxes and wanes depending on the scale—isn't unique to self-control. It shows up everywhere across complex systems.**

In statistical physics, there is an elegant and profound framework called **Renormalization Group Theory** that captures this exact idea. In 1966, American physicist Leo Kadanoff proposed a central insight:

> As you change the scale of observation, a system's internal degrees of freedom are repeatedly merged (coarse-grained); its macroscopic behavior gradually comes to be dominated by a small handful of key variables, while vast numbers of microscopic variables fade into irrelevance.

To grasp this intuitively, imagine a simple little game:

![Source: Olena Shmahalo/Quanta Magazine](images/fig_12.jpg)

*Source: Olena Shmahalo/Quanta Magazine*

In front of you lies a huge checkerboard grid. Each square holds an arrow pointing either up (↑) or down (↓). We can invent some rules governing how the arrows point—for example:

- Add a rule making each arrow prefer to align with its neighbors;
- Or the reverse, making each arrow prefer to oppose its neighbors;
- Toss in some local noise and random jitters;
- Or occasionally apply an external nudge across the whole board.

**Under this dense web of interlocking local rules, tiny disturbances—even a flip in a single square—can ripple outward and trigger complex chain reactions.** You might assume that to uncover the overall pattern, you'd have to track every single arrow with painstaking precision.

Kadanoff said: **It doesn't have to be that complicated. As long as we're willing to "blur" our vision a little and zoom out, the laws emerge all by themselves.**

He devised a clever "coarse-graining" game rule:

1. Merge each adjacent 2×2 cluster of small squares into a single large block;
2. Apply "winner-take-all" to assign the new block's direction (e.g., three ↑ and one ↓ means the whole block becomes ↑; on a tie, pick randomly or apply a simple tie-breaker);
3. Repeat the exact same merging operation on the newly formed larger blocks…

![Source: Olena Shmahalo/Quanta Magazine](images/fig_13.jpg)

*Source: Olena Shmahalo/Quanta Magazine*

After round after round of merging and coarse-graining, our vantage point pulls farther back and grows blurrier. What began as a chaotic tangle of arrows collapses into just a few vast regions—perhaps most of them now pointing the same way.

What happened during this process?

- First, local rules that act over short distances and pull in conflicting directions get swamped during merging or average each other out, vanishing completely at large scales. The structures they produced gradually fade away.
- Conversely, broader, more consistent trends survive every round of coarse-graining and stand out ever more starkly at larger scales.
- **So coarse-graining doesn't just transform the grid—it transforms the effective strength of the *rules* themselves! Whether a rule matters depends on the scale at which you observe it.** A factor that looms huge at the microscopic scale may leave zero trace at the macroscopic scale, whereas a subtle but persistent trend can ultimately become the system's ruling force.

Let's look at a simple example.

Suppose two forces are playing tug-of-war on this checkerboard:

- A **short-range exchange interaction**: extremely strong, but affecting only nearest neighbors, nudging adjacent arrows to point the same way;
- A **long-range dipole interaction**: comparatively weak, but reaching across much greater distances, trying to make distant regions point in *opposite* directions. *(Note: in real materials, factors like anisotropy energy, thermal fluctuations, defects, and stress also complicate the picture; this is purely a simplified heuristic illustration.)*

![Heutling, B., Uebrig, A., & Awerbuch, M. (2023). Wirbelstromprüfung von ferritisch-austenitischen Duplexwerkstoffen und Nickel mit Phasenauswertung in der Wärmetauscherrohrprüfung. DGZfP Jahrestagung 2023, Friedrichshafen, May, Germany](images/fig_14.jpg)

*Heutling, B., Uebrig, A., & Awerbuch, M. (2023). Wirbelstromprüfung von ferritisch-austenitischen Duplexwerkstoffen und Nickel mit Phasenauswertung in der Wärmetauscherrohrprüfung. DGZfP Jahrestagung 2023, Friedrichshafen, May, Germany*

With no outside interference, these two forces lock into a tug-of-war:

- The exchange interaction tries to pull local squares into alignment, forming clusters of like-minded neighbors;
- The dipole interaction refuses to let the whole system point one way for too long, pulling from afar to force alternating, mutually canceling alignments.

Ultimately, through **competition and compromise**, they strike a delicate equilibrium: vast swathes of arrows spontaneously gather into alternating "islands" of different sizes and orientations. Inside each island, everyone agrees; between neighboring islands, directions oppose. Interlocking together, they settle into a complex yet stable patchwork.

In the real world, this phenomenon is called **Magnetic Domains**—the textbook outcome of short-range exchange vs. long-range dipole competition.

### 15

So what happens when we observe this same checkerboard at different scales?

- **At the microscopic scale, we mostly see crisp pockets of uniform alignment:** here, the exchange interaction dominates, snapping neighboring squares into lockstep, while the dipole interaction is so faint it's barely detectable.
- **Once we coarse-grain up to larger scales, however, we see giant alternating blocks pointing opposite ways:** even though the exchange interaction is fiercely strong, its reach is too short—it can only enforce local uniformity inside small neighborhoods, and **its clout doesn't grow with coarse-graining.** By contrast, the dipole interaction reaches far enough that its weak influence accumulates layer by layer across large scales, gradually seizing control and sculpting unmistakable macroscopic structure. **This is the deepest revelation of renormalization group thinking.**

**How much a factor matters often hinges on the scale of observation—a rule that dominates up close can average out to nothing from afar, while a long-range trend almost invisible at the micro level can compound through successive layers of coarse-graining until it governs the system's macro trajectory.**

![Applications of renormalization group thinking across different research subjects. Source: Klemm K. A zoom lens for networks\[J\]. Nature Physics, 2023, 19(3): 318-319.](images/fig_15.jpg)

*Applications of renormalization group thinking across different research subjects. Source: Klemm K. A zoom lens for networks[J]. Nature Physics, 2023, 19(3): 318-319.*

**In the "Slaving Principle" formulated by German physicist Hermann Haken, the rule is stated plainly: "slow variables enslave fast variables." Examples abound in the real world:**

- Microscopically, a glass of water is a chaotic swarm of colliding molecules; macroscopically, it's completely described by just a few simple variables—temperature, pressure, and volume.
- At the atomic scale, a bar magnet holds countless tiny magnetic moments; macroscopically, they condense into crisp north and south poles.
- Every atom in a spring obeys dizzyingly complex quantum mechanics; from the outside, it simply follows Hooke's law: $F = kx$.
- Gravity is virtually negligible at the atomic scale, yet at astronomical scales it becomes the variable that rules almost everything.
- In financial markets, however wildly short-term fluctuations whip back and forth, they ultimately bow to the script written by the longer-cycle trend.

As the observation scale zooms outward, most local fluctuations, short-range ripples, and micro-level rules automatically merge, cancel out, or get absorbed into higher-level variables. **In the end, a system's macroscopic behavior rests on a tiny handful of wide-ranging, consistent variables capable of surviving and compounding across scales.**

*(Note: these last two pop-science sections are just a playful way to illustrate how complex systems are governed by different variables at different scales—a heuristic metaphor for life, definitely not a rigorous proof.)*

### 16

**What's even more fascinating is that the intuition behind renormalization groups can help us re-examine life itself.**

**Now let's apply a "winner-take-all" coarse-graining rule to our own timeline, just like we did with the little checkerboard squares: whenever the probability gap between competing behavioral options over a stretch of time exceeds a threshold (say, 90% : 10%), we approximately treat free will as unable to intervene—then merge that span and coarse-grain it into a single "No-Escape Zone."**

**—And what you discover is that most of our lives appear to be stitched together, like Magnetic Domains, out of No-Escape Zones large and small.**

Lying in bed late at night scrolling short videos? That's a negative No-Escape Zone—odds are you won't suddenly drop your phone halfway through.

Eating a meal? Also a No-Escape Zone—odds are you won't abruptly abandon your plate mid-bite to sprint to the library.

Deep in study? That's a benign No-Escape Zone—once you're locked in, you won't easily stop unless you hit friction.

**Maybe you're thinking: "Hold on—surely there are always *some* moments where we still have a choice?"**

**Unfortunately, when you zoom out to a larger scale, even that apparent freedom sits nested inside an even bigger No-Escape Zone:**

- If you only got three hours of sleep last night, your script is almost certainly shot for the whole day. Even if you force yourself to start studying, you'll struggle to stick with it—converging back into a trap where, half-asleep, you ping-pong between short videos and games just using high-stimulation screen time to stay awake. That whole day coarse-grains into a day-scale No-Escape Zone.
- If you have zero deadlines this week, a flipped sleep schedule, and nothing to do cooped up at home, your behavior converges into a vicious loop of chronic fatigue → slacking off → messed-up sleep → even worse fatigue. That's a week-scale No-Escape Zone.
- As final-exam deadlines bear down, your monthly script reliably unfolds the same way: start off procrastinating and coasting → effortlessly flip into study mode in the last few days → end up kicking yourself for not starting sooner. Looking back, you realize that every single semester end, you've been neatly choreographed by this month-scale No-Escape Zone.

![Under boundary conditions of fatigue and no deadlines, cycling back and forth between scrolling videos and playing games coarse-grains into a day-scale steady state](images/fig_16.jpg)

*Under boundary conditions of fatigue and no deadlines, cycling back and forth between scrolling videos and playing games coarse-grains into a day-scale steady state*

**My friend, these scripts, loops, and No-Escape Zones—nested layer inside layer like Russian nesting dolls—are the true fabric of our lives.**

How many ways can you spend a single minute? Probably hundreds or thousands: watching short video A, watching short video B, reading a paragraph, working on one problem.

Pull the time scale out a touch, and an hour only has a few dozen modes: scrolling, studying, commuting, eating.

At the scale of a day, maybe a dozen or so; a month, perhaps seven or eight recurring patterns; zoom out to a whole year, and you might be startled to discover your entire year boils down to just three or four rough scripts.

As we zoom out and coarse-grain the event chain level by level, the influence of tiny details shrinks and averages away, while the entire system falls increasingly under the sway of matching large-scale factors—environment, job, habits, personality, and so on. Small-scale variables govern small-scale scripts; large-scale variables govern large-scale scripts:

- Your momentary attentional state steers your thoughts from second to second;
- Whatever you're currently doing tugs your attention from minute to minute;
- Today's schedule determines what you're doing from hour to hour;
- Your energy and mood over the past few days shape each day's agenda;
- Higher up, your sleep schedule, emotional cycles, environment—even your room layout—govern your overall stretch of recent life;
- And your identity, personality, and social circumstances set your long-term rhythm, ultimately sculpting the shape of your entire life.

**At every scale, once the relevant factors are fixed, they act as sturdy "Boundary Conditions," causing the system to spontaneously settle into the handful of behavioral patterns most capable of sustaining themselves at that scale—the system's current "Steady States."**

**Inside these Steady States, we always slip into the exact same patterns, for the exact same reasons, following the exact same steps:**

- Once the Boundary Condition "only slept three hours last night" is locked in, the *Couch Indulgence Script*—bouncing between the two mini steady states of scrolling videos and gaming—becomes the most stable pattern at the day scale. At this scale, a few minutes of attention or one hour's intention stops mattering.
- Once "no deadlines lately," "flipped sleep schedule," and "cooped up at home" are locked in, the *All-Day Rot Script*—cycling through late nights, fatigue, and couch indulgence—becomes the most stable pattern at the week scale. At this scale, one productive afternoon or a good day or two stops mattering.
- Once "exam date," "personal habits," and "outside environment" are locked in, the *Last-Minute Cramming Script*—combining early all-day rot with late-stage emergency sprints—becomes the most stable pattern at the month scale. Now, a few sharp days or a week of ambition stop mattering.
- Zoom out all the way to personality: if "setbacks" are a person's main fuel for motivation, that Boundary Condition locks them into the lifelong loop of *"the arrogant army is doomed to lose, the defeated army falls into grief, the grieving army rises to win, and the victorious army grows arrogant again."* Without changing that underlying trait, no amount of resolve or willpower breaks the cycle.

Inside this multiscale nesting doll, look downward and every Steady State is built out of smaller Steady States; look upward and several Steady States repeat and alternate to compose an even larger Steady State.

**Every single one is remarkably stable, remarkably repetitive, and tightly tethered to the Boundary Conditions of its scale. Together, these Boundary Conditions and Steady States—large and small—interweave into the entire "ecosystem" of our daily lives.**

**Seen this way, the "free will" sitting at the very bottom truly is life's grandest illusion.**

**We possess complete free will every second, apparent free will every minute, moderate free will every hour—and by the scale of days and weeks, barely any at all. Macroscopically, we're just duckweed drifting helplessly across a vast ocean formed by environment, habits, circumstances, personality, and incentives.**

**And the essence of every human self-control strategy is using the tiniest scale of free will, propped up by whatever rules we can muster, to push back *bottom-up* against unfavorable large-scale forces and pry loose bigger-scale behavior. Needless to say, that is brutally hard.**

**Every ounce of effort, every slogan—even CTDP itself—is ultimately just trying to kick up a pale, feeble little ripple across that boundless ocean. That is the tragedy built into being someone with weak self-control.**

### 17

**At long last, we can look back with crystal clarity at the exact bottlenecks that local behavioral interventions like CTDP inevitably slam into.**

**The first bottleneck is the "Scale-Limitation Problem": CTDP can naturally only touch local behaviors; it can't move the long-term factors driving them.**

CTDP works by using ingenious mechanisms to amplify rational inclination and lower start-up friction over a short window (say, a one-hour focus task), dramatically boosting single-action execution. At the microscopic scale, its effectiveness really is jaw-dropping.

The catch is that our lives aren't cobbled together from isolated hours. **"Not wanting to start right now" is only the surface symptom; the larger-scale factors causing it—energy levels, emotional swings, a clear sense of purpose, life rhythm, and long-term habits—are the real root.**

When those macro factors are stacked against you, even the fiercest strategy forcing you to study for one hour right now yields meager returns:

- If you've been staying up late and running on fumes, even your rational mind won't want to keep studying—and CTDP can't fix the late nights themselves.
- If you currently have no clear assignment and no pressing deadline, CTDP can't make you proactively self-study either—not when you've never built the habit of self-study in the first place.

So CTDP's first fatal limitation is that **it can only nudge micro nodes; it cannot reach upward to shake the macro factors that set the tone of our lives—it can't give you abundant energy, steady your emotions, or uproot your entrenched habits and lifestyle.**

**The second bottleneck is the "Steady-State Fallback Problem": even if we briefly alter our state, the system spontaneously snaps back into its old stable pattern.**

As discussed earlier, once large-scale Boundary Conditions like energy, daily rhythm, mindset, and habits are fixed, the system naturally settles into highly stable behavioral patterns. Say you've just come home for vacation: "gaming" and "scrolling videos" might be the easiest lifestyle to sustain, so your days predictably loop between those two.

The problem with CTDP is that it can only temporarily hijack a few nodes. **Even if you muscle through a handful of ultra-productive hours, so what?**

**The system's Steady State is still the exact same Steady State! Zoom the timeline out, and those few productive hours vanish completely into an ocean of gaming and scrolling. Whether those hours happened or not makes virtually zero difference at the macro scale.**

To a larger-scale (day- or week-level) Steady State governed by habits, sleep schedules, and mood, a couple of sharp hours barely raise a ripple—let alone change the Steady State itself. That kind of microscopic resistance is as feeble as trying to flip an entire Magnetic Domain using the strength of a single tiny arrow.

This spontaneous fallback mechanism is the root cause behind all those endless cycles of "rebounding," "reverting to old ways," and "intermittent productivity."

**The third bottleneck—the most fundamental and despairing of all—is the "Constraint Dissipation Problem": any attempt to stray from a Steady State burns limited resources (like willpower) just to prop up a Metastable State, which cannot last.**

Once a person's behavioral system locks into a stable large-scale structure, it acts like a self-sustaining ecosystem with natural "steady-state gravity." Any push to break free inherently demands a continuous burn of resources:

- Maybe your precious willpower;
- Maybe the sunk cost accumulated inside CTDP;
- Maybe all sorts of constraint rules, check-ins, and accountability partners.

The brutal truth is: **these resources are finite.** When you try to hold up a Metastable State far from your natural Steady State, even a wildly successful opening gets worn down by relentless negative pressures until the constraint snaps and everything crashes right back to baseline. And trying to force a radical, all-at-once overhaul demands more power and stamina than any human can sustain.

Could there be a "next, better Steady State" sitting above the current one?

Sure, it's possible. Sometimes, even under lousy large-scale conditions, you might stumble into several unexpectedly productive days in a row. Sadly, those streaks are rare strokes of luck—before long, your life slides right back into its old grooves.

What's saddest of all is that **virtually no self-control method possesses the force to shift the entire Steady State permanently, holistically, and all at once.**

Every method just pours finite resources into propping up a tiny patch of local constraints, powerless to migrate the whole system.

Battered by the rampaging disruptions of a negative Steady State, these strategies get trapped in a game of whack-a-mole—one rule locks down studying, only to collapse when daily life falls into chaos; another rule fixes your sleep schedule, only to shatter during a sudden mood swing and fizzle out.

**That's because a negative Steady State that has dug in at a large scale is usually reinforced by a tangled, deeply rooted web of negative factors: staying up late kills your energy; being exhausted makes you more susceptible to gaming; gaming chases stimulation; chasing stimulation pushes you to stay up even later.**

**These factors intertwine like the legendary serpent of Mount Chang: strike its head and its tail strikes back; strike its tail and its head strikes back; strike its middle and both head and tail strike back together. Any attempt to change one piece gets slowly, ruthlessly yanked back into place by the coupling and chain reactions linking it to all the rest.**

![Any local self-control strategy tends to face a Sisyphean fate in the long run](images/fig_17.jpg)

*Any local self-control strategy tends to face a Sisyphean fate in the long run*

In the end, you're forced to confront a cruel reality:

**Given finite resources, virtually every effort to break free of your current ground state faces a Sisyphean fate—brief triumph followed by swift fallback, unable to achieve a true steady-state transition.**

Taken together, these three bottlenecks form the insurmountable theoretical ceiling of CTDP. To break through them at the root, we inevitably need a brand-new, more holistic, second-generation approach.

**Now, we can pose that Kantian question a second time: if all of that is true, then how is long-term self-control *even possible*?**

It took me several more years to find the answer.

### 18

It was a rainy night. I had just gotten a PhD offer, only to be stuck waiting on visa issues. Out of sheer boredom, I clicked on a Xiangqi (Chinese chess) commentary video. It was about the famous "Lone Horse Captures the King" game between Li Yiting and Chen Deyuan, played during a 1960 exhibition match when Sichuan players visited Wuhan.

Toward the end, the commentator remarked:

> From this position, Red has already forced a "mate in three."

![Figure 19](images/fig_18.jpg)

**What does "mate in three" actually mean?**

It means that once Black lands in this position, Black is already completely doomed. No matter how Black responds, Red can checkmate within three moves. Every desperate struggle Black puts up can only delay the inevitable checkmate—and if Black defends poorly, it might even hasten it.

![Figure 20](images/fig_19.jpg)

So how did Black end up in such a hopeless spot?

Obviously, because of a bad move on the previous turn. If Black could take that move back and rewind one step, it might avoid falling into the "mate in three" death trap. And if rewinding one step still left Black facing a "mate in four" with no escape, that would simply mean the move *before* that was already a mistake—and so on.

**What you'll notice is that if you keep backtracking long enough, you are bound to reach a move where Black's hope of winning reappears!** (At least within the computer's search horizon, Red has no forced win.)

**And that exact insight is the breakthrough key to the second-generation method.**

![Figure 21](images/fig_20.jpg)

Let's go back to our original example of lying on the couch scrolling on your phone.

Once you're lying on the couch watching short videos, you've basically already locked yourself into an infinite loop. But what if we backtrack earlier in the chain?

- To avoid starting to scroll (99%:1%), we have to avoid holding the phone on the couch (80%:20%);
- To avoid holding the phone on the couch, we have to avoid bringing the phone to the couch in the first place (60%:40%);
- And we can keep going—to avoid bringing the phone to the couch, we have to avoid slipping into a state where we're likely to bring it to the couch (50%:50%)...

More often than not, as you backtrack along this chain of events, **the earlier the node you backtrack to, the smaller the gap in pull between the two choices becomes.**

From this, we get an exhilarating rule:

> **For any seemingly inescapable "No-Escape Zone," there usually exists a node where the pull gap between the two options is small enough to fall right back inside the effective intervention window of free will.**

**In other words, every massive, large-scale negative Steady State can be mapped onto a tiny, small-scale "Effective Intervention Node." That node is the true boundary of the "No-Escape Zone"—and it is your best shot at amplifying small-scale willpower to push back against large-scale unfavorable forces.**

(To be clear, backtracking here is only a thought tool used to show that "such a node really exists." As for how to actually construct one, backtracking is just one option—and often not even the best one. That's the topic of the next section.)

**Now, through this new lens of "scale," we can sort every self-control strategy into one of two categories:**

- **Relevant Strategies:** Strategies that act like a lever, amplifying the power of free will and transmitting its influence upward to a larger scale. The rule "no phone on the couch" is a classic example: it starts with a microscopic action, yet still holds up when you zoom out to the macroscopic view. Therefore, it is "relevant" to the macro state;
- **Irrelevant Strategies:** Strategies that only fight back in vain within their own tiny scale. For instance, trying to resist the temptation of your phone while already lying on the couch, or hyping yourself up to study with motivational slogans and pep talks. They might work once in a while on the micro scale, but as you zoom out, their effect decays rapidly until it is completely smoothed out. Therefore, they are "irrelevant" to the macro state.

**We can say this with certainty: if you want small-scale inputs (willpower, plans, habit trackers, and so on) to intervene upward on a large state, there may be countless possible strategies out there—but the ones that actually stand a chance of working can only come from the solution set of "Relevant Strategies."**

**Only they can survive "Coarse-graining," earn a place among the Boundary Conditions at larger scales, and gain a real voice in shaping the macroscopic Steady State.**

**【Wait! Let's clear up a common misconception here. Many people think the second-generation method is just about "backtracking." In reality, backtracking is only the most superficial 10% of it. The real core lies in Sections 20–21: the synergy between multiple *Joseki* patterns, and borrowing the Recursive Backtracking Algorithm to naturally organize them and gradually reshape your macroscopic Steady State.】**

### 19

**By now, some of you might be thinking: isn't this just common sense that anyone could figure out? You threw all these fancy theories at us—renormalization groups, behavioral Steady States, No-Escape Zones—and at the end of the day, all you're saying is "don't bring your phone onto the couch."**

**That's been beaten to death already! Today some influencer tells you leaving your phone out of the bedroom will change your life; tomorrow some self-help guru says turning your life around starts with small things. People figured out "stay away from temptation" and "nip problems in the bud" thousands of years ago. Pulling out a pile of physics theory just to say that—isn't that using a cannon to shoot a mosquito, just trying to sound deep?**

**Hold on, my friend—don't jump ahead. This is only our first building block.**

**As we just saw, for any negative state, we can always map it onto an Effective Intervention Node and tailor a "Relevant Strategy" for it. If we invest our limited self-control right into that strategy, we get massive leverage—using four ounces to deflect a thousand pounds. That single constraint serves as the local optimal solution for that particular situation.**

**So how do we find these local optimal solutions? "Backtracking" is actually just one way:**

- **You can use "backtracking" to seal off the entrance:** For example, "taking a shower right after getting home when you have nothing else to do" is many times easier than "forcing yourself off the couch to shower after you're already scrolling on your phone." So a rule like "when my phone detects I'm home, it automatically starts a 15-minute countdown during which I must go shower" becomes the optimal solution to shower procrastination;
- **You can use "decomposition" to lower the difficulty of a single transition:** For instance, "no phone after 11:00 PM" sounds simple, but it's tough to execute. Why not step back and only require "after 10:30 PM, you're only allowed to use your phone while standing," or switch your screen to grayscale? After all, jumping from "scrolling" to "not scrolling" is hard, whereas going from "scrolling" to "scrolling while standing," and then from "scrolling while standing" to "putting the phone down," is vastly easier;
- **You can borrow the power of environment:** Staying focused all day in a study room is usually way easier than doing it at home. Investing your limited willpower into the single act of "getting yourself out the door to the study room" pays off far better than pouring it into "forcing yourself to stay focused at home all day";
- **You can also improve the overall state instead of targeting a specific bad state:** You've probably noticed that the first thing you do after waking up often sets the tone for the entire day. Simply requiring "no phone for the first 30 minutes after waking up—only productive stuff" is enough to dramatically improve your whole day;
- **And there are clever little tricks that rely on neither backtracking nor decomposition:** Borrowing from the earlier reservation principle and pairing it with human physiology, you can design a playful rule called "Hold-Your-Breath-to-Surface": anytime you want, you can hold your breath, and before you're allowed to breathe again, you have to put your phone down first. **(Where the binding force of all these rules comes from is something we'll explain shortly.)**

**Look closely, and you'll spot what all these wildly different strategies have in common: they are all amplifiers with built-in "leverage."**

In physics, **an amplifier is a device that loads a tiny, weak signal onto a much stronger flow of energy, borrowing that energy to blow itself up.** A valve steering a rush of water, a field-effect transistor controlling electrical current, a steering wheel turning an entire car—it's always the same principle. Through switches, field effects, or mechanical linkages, a negligible little signal shapes an enormous force into its own image.

![The essence of an amplifier is finding a strong enough source of energy and letting a tiny signal dictate its shape](images/fig_21.jpg)

*The essence of an amplifier is finding a strong enough source of energy and letting a tiny signal dictate its shape*

And the local optimal solutions we're hunting for work the exact same way:

- Showering right after getting home borrows the power of **causal chains**—a tiny investment at the Effective Intervention Node prevents a much larger negative state;
- Staying off your phone for the first 30 minutes after waking up borrows the power of **behavioral inertia**—a small 30-minute investment buys a better state for the whole day;
- Heading out to a study room borrows the power of **environment**—the small act of "deciding to leave" buys hours of environmental support;
- Only using your phone while standing after 10:30 PM borrows the power of **physical posture**—the small act of standing up gives you a standing discount on the threshold to "put the phone down," lasting every single minute afterward;
- The hold-your-breath rule borrows the power of **physiological instinct**—the tiny commitment of accepting a game rule unleashes a physiological pressure that climbs steeply over time until it overpowers your resistance to putting the phone down;
- Looking back at CTDP, it even borrows the power of **mathematical structure**—every single one of its principles is engineered around the convexity of the hyperbolic discounting function.

Traditional self-control narratives—from the "willpower muscle" theory to "discipline equals freedom" and every flavor of motivational pep talk—all share a hidden assumption: that free will is a *force*, meant to go head-to-head against temptation until whoever is stronger wins. So all their advice boils down to "make that force stronger": force yourself to wake up early, take cold showers, train your willpower, boost your energy, awaken your mindset. And in doing so, they churn out an endless pile of inefficient "Irrelevant Strategies."

**The "Relevant Strategies" above take the exact opposite view. They assume free will is not a force, but a *signal*. A signal's job was never to shove the system directly—its job is to plug into forces that already exist, ride them through stage after stage of amplification, and steer the whole system from there.**

**And now comes the very best news.**

**Since our daily lives are so stable and repetitive that at every scale there are only a finite number of recurring situations, it follows that the "local optimal solutions" for those situations are also finite—and reusable!**

**In board games like Xiangqi and Go, a repeatable, locally optimal sequence of moves designed for a specific recurring situation is called a *Joseki* (定式).**

A *Joseki* is really a local optimal solution distilled through deep study by countless players before us: in a given local position, both Black and White must follow the *Joseki* strictly; whichever side goes off-book inevitably leaves an opening.

Even in the endlessly shifting landscape of a full game, mastering these individual local *Joseki* dramatically boosts a player's overall strength.

And we can do the exact same thing—using a "divide and conquer" mindset to crack the negative states in our lives one by one:

- First, we identify the recurring negative problems in our lives;
- Each problem can be broken down into several negative Steady States;
- Each negative Steady State can be mapped onto its corresponding Effective Intervention Node;
- Finally, for each intervention node, we tailor a **precise *Joseki* to crack it.**
- Every *Joseki* amplifies our free will to some degree, sustainably steering us clear of one negative Steady State. That way, we can concentrate our limited stock of self-control right on the most critical, fragile, highest-leverage nodes—landing scale-dropping strikes on those endlessly repeating negative states, one at a time.

**If four ounces can deflect a thousand pounds, why not use eight ounces to deflect two thousand, twelve ounces for three thousand, and sixteen ounces for four thousand?**

### 20

**Even better: eight ounces might end up moving more than two thousand pounds.**

Suppose we actually find a local *Joseki* and invest some resources (designing the rule, spending a bit of willpower, or setting up an external constraint) to put it into practice, successfully reshaping one small corner of your life—say, never taking your phone onto the couch again, or showering immediately whenever you get home.

**Because its operating scale is long enough, once that *Joseki* survives, it effectively introduces a "perturbation" into your macroscopic Steady State—hammering itself in like a beachhead and becoming one of your Boundary Conditions!**

**At that point, is your Steady State still the same old Steady State?**

Obviously not.

If we label your initial Steady State as $E_0$, then once the first *Joseki* is locked in, your life gradually settles into a slightly improved Metastable State $E_1$. Inside this new Steady State $E_1$, because things as a whole are just a tiny bit better, the difficulty of introducing a *second* *Joseki* drops slightly.

By the same logic, once the second *Joseki* joins, you move into an even better Metastable State $E_2$, and inside $E_2$, introducing a *third* *Joseki* becomes easier still.

Why does this happen?

Earlier, we saw that a big negative Steady State is woven together by a tangled web of negative factors reinforcing one another in chain reactions. Try fighting any single factor head-on, and the whole chain reaction pushes back.

**Flip that around, though: once you cleanly knock out one negative factor, that very same chain reaction starts weakening all the others.**

- For example, if you succeed at "no phone on the couch," your tendency to procrastinate on showering might drop from 81% to 62%, and your tendency to scroll in bed before sleep might tag along, sliding from 95% down to 87%;
- Next, if you also lock in showering right after you get home and end up feeling fresh, your urge to scroll before bed might drop again from 87% to 73%, and your urge to hit snooze the next morning might ease from 67% to 60%.

**On the surface, these events look unrelated. Underneath, though, they are indirectly coupled through hidden variables like mood, mindset, and daily rhythm. Every new *Joseki* you add interacts with the existing ones, creating a "1+1>2" synergy and making future *Joseki* easier to install.**

**After adding a dozen or so *Joseki*, a few distant problems that looked completely unrelated may—thanks to upgrades in large-scale conditions like energy and habits—shrink from an impossible 99:1 chasm down to a paper-thin 60:40 barrier, or even quietly dissolve on their own.**

It's just like a game of Jenga: every wooden block you pull out makes the other blocks looser and easier to pull. Pull enough of them out, and the next single block might suddenly send a whole cluster tumbling down at once.

As *The Art of War* puts it: "Those who excel at warfare win where victory is easy."

Solve the easy problem, and what used to be medium becomes easy. Knock down that new easy problem, and what used to be hard turns easy too.

From start to finish, all you ever solve are easy problems.

![Figure 23](images/fig_22.jpg)

**Wait—is it really going to go that smoothly?**

**Sure, in theory we can find a string of *Joseki* and, like "salami-slicing," keep introducing small perturbations until the entire Steady State undergoes a phase transition. In reality, though, as the number of *Joseki* grows, we still run straight into the most fundamental bottleneck of all: limited binding force.**

As we analyzed earlier, every self-control strategy is ultimately propped up by finite resources holding a local rule in place. That creates a classic whack-a-mole dilemma: moving from $E_0$ to $E_1$, and $E_1$ to $E_2$, pulling Jenga blocks one by one—it all sounds lovely on paper, **until reality hits and you simply don't have enough energy to keep all those *Joseki* alive.**

For instance, the moment you try to bolt on a new *Joseki*, one of your old ones suddenly collapses;

Or you get impatient and pull the seedlings to make them grow, forcing in an overly ambitious *Joseki* right at the start—and maintaining it drains all your resources before it ever has a chance to improve the broader state;

Or you accidentally introduce a new *Joseki* that clashes with an existing one, crashing the whole system on the spot.

**Put together, every *Joseki* we add brings the following gains:**

- **Steady State improvement:** After adding a new *Joseki*, the system shifts into a slightly healthier Steady State, making the next *Joseki* easier to adopt;
- **Path exploration:** Stripping away one problem with a *Joseki* simplifies previously tangled mega-problems and exposes deeper root causes;
- **Habit internalization:** The longer a *Joseki* lasts, the more it settles into automatic habit. Its upkeep shrinks, freeing up resources to develop new *Joseki*.

**At the same time, it brings the following costs:**

- **Maintenance cost:** Keeping a *Joseki* alive draws on the system's limited binding force; harder *Joseki* cost more;
- **Collapse risk:** The more *Joseki* you stack up, the higher the risk that a chaotic, shifting macro state snaps one of them—potentially triggering a domino collapse of several others, leaving you frustrated and ready to throw in the towel.

**In the end, the problem turns into a race between "how fast your Steady State improves" and "how fast your maintenance costs climb." So the order in which you add *Joseki* matters enormously—not every sequence lets you "win where victory is easy" and reach the next Steady State. On top of that, where on earth do we get the binding force to sustain so many *Joseki* at once?**

**And now I'm thrilled to tell you: this entire cluster of problems can be solved by borrowing a remarkably elegant algorithm—the "Recursive Backtracking Algorithm."**

### 21

**The Recursive Backtracking Algorithm is a classic idea widely used in computer science.** It's built for exactly this kind of problem: when you're staring down a system with a staggering number of possibilities (like navigating a maze or playing chess), how do you find a workable—or even optimal—path with finite resources?

The textbook example is **solving a maze**:

Imagine you're trapped inside a maze with no map and no idea which corridor leads out. All you can do is systematically test paths:

- Whenever you hit a fork, pick a path and try it;
- If it turns out to be a dead end, **backtrack** to the previous fork and try **another** branch;
- If that one also dead-ends, keep stepping back and switching directions until you finally find a path straight to the exit.

**That is the core loop of recursive backtracking: try → fail → undo → switch paths → try again, until you succeed. It's like playing chess with an undo button, taking back bad moves until you uncover a winning line.**

(Quick note: "backtracking" here is used to search for the *order* in which to add *Joseki*. The "backtracking" earlier was a technique for designing a *single* *Joseki*. Don't mix the two up.)

![Figure 24](images/fig_23.jpg)

So how do we apply recursive backtracking to design the addition order of our *Joseki*?

Suppose we've crafted a batch of *Joseki* targeting various negative states in our lives:

- *Joseki* A: Always shower right after getting home;
- *Joseki* B: Never bring the phone onto the couch;
- *Joseki* C: No scrolling Xiaohongshu at night;
- *Joseki* D: Wash the dishes as soon as possible after eating;
- ...

Here comes the magic—we organize them as a **Joseki Tree**, governed by just two simple rules:

- **Addition rule: If you successfully meet a *Joseki*'s requirement today, you may add it as a child node in the Joseki Tree—at most one new node per day.** For example, if *Joseki* H feels closely related to your existing *Joseki* F, you can attach H as a child of F. If *Joseki* E feels like a completely new domain, you can start a fresh branch from the top.
- **Deletion rule: Manage the tree like a stack—the moment you delete a *Joseki*, you delete all of its descendant nodes along with it.** For instance, if *Joseki* C breaks even once, that tells you C and the downstream combo of F and H aren't stable yet—so generously prune C right out, taking F and H down with it. (Of course, you're always free to try re-adding C at the tip of the tree later.)

**That's literally it.**

![What RSIP looks like on the surface](images/fig_24.jpg)

*What RSIP looks like on the surface*

**Yet with just those two rules, we've created a self-organizing, evolutionary search algorithm that simultaneously solves both the "addition order search problem" and the "source of binding force problem"!**

- **First, the more "natural" and effortless a *Joseki* is to maintain, the more reliably it stays near the root of the tree.**

**Over repeated iterations, any *Joseki* whose upkeep is too high to survive in your current state will naturally break and get knocked back to the fringes. Meanwhile, only the *Joseki* that are easy to adopt, painless to maintain, and sturdy enough to survive both good days and bad—the ones that can weather both bull and bear markets—end up sticking near the root.**

Under this natural selection, the nodes closest to the root turn out to be seemingly trivial little rules that deliver outsized positive payoffs. Guess what one of my own root *Joseki* is right now? Literally just "wash the dishes as soon as possible after eating at home." Sounds underwhelming, right? Yet it cleanly heads off a much bigger downward spiral of sloth.

- **Second, this stack structure automatically pumps powerful binding force into your root *Joseki*.**

Think about it: since every new *Joseki* costs a full day's effort to install, if a *Joseki* sitting under four child nodes suddenly fails, five entire days of work—five working self-control rules—vanish in an instant. And that loss lands the exact second you think about giving up.

**That's the second stroke of genius: the root *Joseki*, which were already the easiest to keep alive, end up doubly protected by the sheer cost of losing their whole branch.**

Better yet, as those deeply buried root *Joseki* keep running day after day, they slowly internalize into genuine habits. Their upkeep drops closer and closer to zero, freeing up the saved binding force to build out new *Joseki*.

Step by step, as stacks of small, easy upgrades pile up at the root, the "win where victory is easy" pathway evolves all on its own—just like stacking passive buffs in a video game, methodically transforming the entire macro state of your life.

This method is called the **Recursive Stabilization Iteration Protocol (RSIP).**

For anyone struggling with self-control, life feels like playing chess against an opponent (your negative Steady State) who has a better position and higher skill—so you keep losing, game after game.

**What RSIP tells you is this: in this strange match, you aren't playing with "a single hour of focus" or "a single isolated action." You're playing with the system's *Boundary Conditions* as your chess pieces.**

And then it hands you unlimited take-backs. Using one carefully designed *Joseki* after another, you lure in and capture a pawn, trade your elephant for their knight, and pin their cannon in place. Gradually the board tilts in your favor, deploying more *Joseki* gets easier, and winning lines multiply.

And if you realize a move was premature or a *Joseki* pushed too hard? No big deal. Against this formidable opponent, you get unlimited undos—until you finally deliver checkmate.

**That's how we pull off the miracle of self-control: integrating a heap of local optimal solutions into a Joseki Tree and "encircling the cities from the countryside," steadily accumulating small wins until tiny-scale free will is amplified enough to reshape the entire board.**

From there, you can truly start overhauling your sleep schedule, building energy, improving your health, tuning your daily rhythm, dropping the habits you want gone, and locking in the ones you want to keep—turning massive factors that once felt immovable into tools that work *for* you.

### 22

**Of course, if you want to gamify RSIP in practice, it's ridiculously easy.**

Because out in the real world, this system already has an almost identical twin—the **National Focus Tree** from the famous grand strategy game *Hearts of Iron*:

![What RSIP actually looks like](images/fig_25.jpg)

*What RSIP actually looks like*

In the game, every nation has a sprawling "National Focus Tree" packed with different focus nodes:

- Some expand industry;
- Some strengthen the military;
- Some steer diplomacy.

Each focus grants its own set of buffs, and choosing and shaping your country's focus tree is easily half the fun of the game.

In day-to-day life, I manage my own National Focus Tree using mind-mapping software (like MindMaster). Here's a peek at part of the tree I'm currently running:

![Figure 27](images/fig_26.jpg)

- **And what makes it even cooler is that it's an "open-source framework" compatible with basically everything.**

If you've ever followed self-control discussions online, you've probably noticed that almost all of it consists of scattered, unsystematic, bite-sized "local tips."

Today some clickbait account tells you locking your phone in a box keeps temptation away; tomorrow a creator makes an entire video just explaining how to break a goal down. Plenty of bestselling self-control books love padding out chapter after chapter with endless anecdotes, all just to hammer the exact same single point a hundred times over.

To be fair, most of those tips do help at least a little. The catch is that they usually only touch a tiny sliver of daily life—and they come with zero binding force to make you actually stick with them.

**In RSIP, we don't reject any of that wisdom. Instead, we provide a framework that turns all those common self-control tips into individual "National Focuses," welcoming them into the system in a playful, structured way.**

**Let's look at how a few classic "self-discipline tips" get converted into "National Focuses":**

**Common Tip #1: Keep a gratitude journal and record happy little moments every day**

Lots of self-help articles solemnly preach that you should "practice gratitude" and log small daily joys to fill yourself with positivity. When you're exhausted, though, formal journaling quickly turns into just another chore.

So instead, we can design a fun National Focus:

> **【Big Win Log ("Winning Big")】** Whenever you finish a task or something good happens during the day, log it as good news on your summary schedule. During your nightly review, name the day after your biggest win—for instance, naming February 18 "Great Chicken Soup Success Day" or "Conquered Calculus Chapter 3 Victory Day." Finally, grade it as a "Small Win," "Medium Win," or "Big Win." Reading back through the log delivers emotional fuel, boosts morale, helps you unwind, eases anxiety, and improves sleep.

**Common Tip #2: Accept your imperfections and make room for unexpected disruptions**

Plenty of creators love saying "don't beat yourself up over one failure—give yourself permission to get sick or rest." That's totally true, yet in practice a vague policy of "acceptance" easily snowballs via the Broken Windows Effect into total abandonment.

So we build a standardized fault-tolerance mechanism for black swan events like illness or business trips, stopping the entire National Focus Tree from collapsing (and because it logically *cannot* collapse, this is actually my #1 root focus):

> **【Watertight Bulkheads】** When an unavoidable *force majeure* event disrupts your life for more than a day, you may actively trigger this focus, set a temporary time limit, and mark which focuses are affected—temporarily "freezing" their pass/fail checks for that period. (What counts as *force majeure* is strictly governed by the Mandatory Precedent Principle.) On the day the period ends, you must satisfy every frozen focus all at once: any you meet that day "thaw" back to normal, while any you miss are strictly extinguished according to the rules.

**Common Tip #3: How you start the morning sets the tone for the whole day**

Many people try to "set the tone" by scheduling a brutal morning boot camp (wake up at 6 AM, run 5 km, memorize flashcards)—and burn out in under three days. We can settle for one lightweight boundary constraint instead:

> **【First Strike】** No matter what time you wake up that day, phone use is strictly banned for the first 30 minutes after waking. Only productive activities are allowed—washing up, tidying, eating breakfast, or checking email—to kick-start your day's state.

**Behind these three focuses lies the entire design philosophy of RSIP: taking piles of locally optimal tactics, reshaping them into crisp, standardized, executable rules, and plugging them right into the system.**

**And if you want to have even more fun with it, you can "upgrade and enhance" your focuses just like RPG gear.**

For instance, an upgradeable focus called the **Sleep Schedule Reserve Plan** can hang right beneath your early-to-bed, early-to-rise focus, gradually pushing your phone curfew and wake-up time earlier—succeed at 22:45⁄7:45 one day, and mark it "+1"; pull off 22:40⁄7:40 another day, and level it up to "+2."

Upgradeable focuses like this build a buffer of slack that shields the base node. Even if life forces you to stay up late one night, you can simply discharge the buffer back to +0—keeping your baseline rhythm from snapping suddenly and dragging all its child nodes down with it.

**As for where you take these extensions from here—explore freely, my friends.**

### **23**

In the three months since this article was published, I have received an enormous amount of feedback. One widespread pattern stands out: many readers still harbor quite a few misconceptions about RSIP. In practice, they also commonly run into the problem of impoverished "National Focus design" — they can usually only think of vague, high-resistance, low-efficiency goals like "go to bed early and wake up early" or "keep exercising," which neither align with the principles of RSIP nor hold up in execution.

So, I am adding two sections here to share some practical playbooks and systematically summarize the thinking behind RSIP, in the hope of sparing more people some unnecessary detours. (Another tip: if any part feels hard to grasp, you can also paste this article into AI tools like ChatGPT, Gemini, or DeepSeek to help you work through it.)

**RSIP Practical Playbook: How Do You Design a "Good National Focus"?**

**Many people fall into the same trap when designing National Focuses: subconsciously, they only think of sweeping, one-size-fits-all mandates like "go to bed early and wake up early" or "exercise for an hour every day." Unfortunately, those are textbook examples of terrible National Focuses.**

Because they are merely blunt "demands" and "metrics," not interventions at an Effective Intervention Node — they don't even qualify as concrete actions. Their resistance and risk are sky-high, while their leverage is rock-bottom.

So what does a good "National Focus" look like? We can look to the following principles:

### **Playbook 1: Chipping Away Bit by Bit (*"Zero-Chipping Taffy"*) — Start with "Trivial," Foolproof National Focuses**

**As *The Art of War* puts it: "The good fighters of old first put themselves beyond the possibility of defeat, and then waited for an opportunity of defeating the enemy." Whether a National Focus can survive in a volatile environment — and whether its risk and maintenance cost stay manageable — will always matter more than the result it aims to achieve.**

**Especially in the early stage, when your National Focus Tree has just been planted and your overall state hasn't improved yet, the single most important rule is this: only a National Focus that can easily survive your worst, sloppiest, most uphill day belongs at the root.**

**If we compare your life's condition to the stock market, a qualified early-stage National Focus needs the ability to "weather both bull and bear markets." Grand ambitions like sleeping early and waking early, keeping a daily journal, or exercising an hour a day tend to shine only during a "bull market," when everything is going well. The moment your overall state (work, health, mood) fluctuates even slightly, they collapse immediately and trigger a chain-reaction toppling of the entire National Focus Tree.**

**By contrast, the ones that manage to scrape by during a miserable "bear market" are always the most trivial, foolproof, lowest-profile micro-rules. Unimpressive as they look, these rules protect the floor of your National Focus Tree, keeping the whole system from crashing down during an unexpected bad patch.**

**So how do you craft this kind of foolproof National Focus? A great method is to break the goal down into several tiny, ultra-low-difficulty National Focuses.**

**Sticking with "go to bed early and wake up early," here is what a bad National Focus looks like:**

- National Focus 1 (Sleep Early, Wake Early): Go to sleep by 23:30 every night and wake up by 8:30 every morning.

**A far more scientific design breaks the whole into parts, splitting it into the following five mini-Focuses, unlocked one by one:**

- National Focus 1 (First Strike): No matter what time you wake up, do not use "Restricted Group" apps (such as Xiaohongshu or Douyin) for the first 30 minutes after waking.
- National Focus 2 (Nightfall): Set an automation rule on your phone to automatically switch the screen to grayscale from 23:00 to 07:00 the next day.
- National Focus 3 (Preparation Ritual): After 23:00, you may still use your phone — **but only while standing up.**
- National Focus 4 (Digital Curfew): After 23:30, do not use "Restricted Group" apps like Xiaohongshu or Douyin.
- National Focus 5 (Sleep Schedule Reserve Plan): Wake up at 8:30 every day. This Focus can be upgraded: with each level-up, your wake-up time and the timestamps in Focuses 1–4 all shift 15 minutes earlier.

![Figure 28](images/fig_27.png)

You will notice that once split up this way, each individual mini-Focus is absurdly easy to execute.

Demanding "go to sleep by 23:30" outright means that at 23:29, you have to jump straight from the massive inertia of "lying in bed scrolling your phone" to the massive resistance of "putting the phone down and going to sleep." That is hard.

However:

- Switching from "scrolling your phone" to "scrolling your phone standing up" is **very easy**;
- Switching from "scrolling standing up" to "scrolling a black-and-white phone standing up" is **also very easy**;
- Switching from "scrolling a black-and-white phone standing up" to "putting the phone down and going to sleep" is **still very easy**!

In this way, through a string of tiny "wins where victory is easy," with minimal maintenance cost, you achieve the hardest transition without shedding a drop of blood. One of them — "Nightfall" — is even purely passive, with practically zero maintenance cost; you couldn't figure out how to fail it even if you tried.

At the same time, the **overall fault tolerance** of these five Focuses is remarkably high. Suppose a deadline hits one day, forcing you to pull an all-nighter, sleeping late and waking late once. What happens?

- The single "Sleep Early, Wake Early" Focus **collapses outright**.
- Among these five mini-Focuses, **only Focus 5 collapses** — Focuses 1–4 all survive! With Focuses 1–4 still standing, adding Focus 5 back in is a breeze.

**This is the single most important principle of National Focus design: just like the People's Volunteer Army's *"zero-chipping taffy"* tactic on the Korean battlefield — better to sever one of the enemy's fingers than to bruise all ten — never gamble on succeeding in one sweeping stroke. Use concrete, foolproof "small, certain wins" to dismantle a big goal step by step. If you can split it into three National Focuses, don't settle for two; if you can split it into two, don't settle for one.**

### **Playbook 2: Encircling the Cities from the Countryside — Instead of Ramming Your Head into a Hard Problem, Go Around It First**

Another classic "cautionary tale" in RSIP practice is repeatedly "bashing your head" against the same high-difficulty National Focus.

For instance, someone keeps trying to set "go to sleep by 23:00" as their root National Focus, and it keeps collapsing. Refusing to accept defeat, they reset their tree the next day and set "go to sleep by 23:00" as the root again… round and round, sinking into crushing frustration.

**Yet if a National Focus keeps failing, the system is using "collapse" as a signal to tell you: now is not the time! Under the system's current Boundary Conditions, that Focus simply does not fit.**

The right tactic is: **Encircling the Cities from the Countryside.**

> Strike the dispersed and isolated enemy first; strike the concentrated and strong enemy later.

**When an important "city" National Focus refuses to fall after repeated assaults, leave it alone for now. Shift into guerrilla warfare, maneuvering around it to unlock seemingly unrelated, simple "countryside" Focuses, gradually tilting the balance of power in your favor through mobile warfare.**

For example, what does a grand goal like "go to bed early and wake up early" have to do with a Focus like "wash the dishes right after eating"?

On the surface, nothing at all. Yet in reality, they are indirectly coupled through underlying variables like mood, mindset, and daily rhythm.

**As RSIP evolves naturally, every "mini-Focus" you manage to establish — no matter how trivial — becomes a new, positive "Boundary Condition" for the system. It subtly improves the overall "ecosystem" of your life, slightly lowering the introduction and maintenance cost of every other Focus.**

You might spend a few weeks lighting up a dozen seemingly unrelated "countryside" Focuses:

- "Wash the dishes immediately after eating at home"
- "Take a shower within 15 minutes of getting home"
- "Don't use your phone on the sofa"

You never once touched that hard "go to bed early, wake up early" problem. Yet once you have captured all this "countryside" and turn back to look at that once-impregnable "city," you may be amazed to find that after your Boundary Conditions have shifted dramatically, it tears open as easily as wet paper.

Let's run a quick thought experiment: in which scenario is it easier to pull off "go to bed early, wake up early"?

- **Scenario A**: Trapped inside a negative Steady State — groggy from morning to night, procrastinating on dishes, procrastinating on showering, sprawled on the sofa scrolling your phone — while forcing yourself to "go to bed early, wake up early."
- **Scenario B**: Carried along inside a positive Steady State — backed by a dozen "small, certain win" Focuses from morning to night, life in order, surroundings fresh and tidy — and riding that momentum to "go to bed early, wake up early."

The answer speaks for itself.

### **Playbook 3: Winning Without Fighting — Add as Few "Active" National Focuses as Possible, and More "Passive" or "Semi-Passive" Ones**

Another classic misconception is attacking on all fronts at once, adding to-do-list-style Focuses with broad conditions and heavy initiative demands, like "memorize vocabulary for an hour every morning" or "exercise for at least 5 minutes every day." Anyone can think of these ideas, yet in practice they are ground zero for stress and collapse.

**These "active National Focuses" suffer from two fatal flaws:**

- **First, vague trigger conditions create a "tragedy of the commons" for your time.**

Suppose you require yourself to "exercise for 5 minutes every day." Where exactly are those 5 minutes supposed to go?

Your morning self thinks you'll do it in the afternoon; your afternoon self punts it to the evening; and by evening, you're wiped out and don't want to touch it at all. Just like that, a supposedly simple task gets kicked around like a soccer ball — when your ally cries for help, you stay as immovable as a mountain. The moment life gets slightly bumpy, an active Focus like this comes crashing down.

- **Second, active effort means more options and constant decision load.**

Even if we step back and suppose you manage to stick with one such Focus — what about three, five, or ten? Maintaining ten active Focuses means waking up every morning to ten "to-do tasks requiring active initiation" lined up and waiting for you.

This triggers a classic psychological dilemma: **the more options you have, and the closer their appeal, the heavier your cognitive load.**

Every to-do item spawns two competing options: "do it now" or "don't do it now." Every single second those options remain open, they act as a polling loop draining your willpower. Do it, and you have to overcome startup resistance; don't do it, and it keeps generating self-attack and emotional friction.

As these Focuses pile up, you sink into the anxiety of being "herded around by tasks" and "crushed under endless demands."

**Therefore, a good National Focus should subtract options from your life, not add them. They are usually "passive" or "semi-passive":**

- **Passive National Focuses: requiring you *not* to do something under specific conditions, or serving as rule signposts that require no execution at all.**

For example, "Trap Avoidance" (no using your phone on the sofa) or "First Strike" (no entertainment apps for the first 30 minutes after waking). The reason these Focuses can be stacked in large numbers without fear is that they "chop off options" in specific scenarios, freeing up decision load and bringing relief rather than pressure.

Or take "Watertight Bulkheads" (allowing you to freeze Focus settlement during emergencies) and "Heir-Apparent Succession System" (building redundancy into your focus chain). Mechanism-type Focuses like these don't even require execution — they just stand there like signposts reminding you, "Hey, you can use this technique." Logically speaking, they can't even collapse, and their maintenance cost is zero, making them ideal choices for root National Focuses.

- **Semi-passive National Focuses: hooking a behavior onto an everyday trigger condition that is almost guaranteed to happen.**

Examples like "Fresh & Clean" (start a 15-minute alarm upon walking through the front door, and put your change of clothes in the bathroom during that window) and "Quick Cleanup" (wash the dishes immediately after eating at home) are both great instances.

Through an "if A, then B" conditional rule, they attach the behavior to an unmistakable trigger, cleanly locking down your options in that scenario. That saves you the agonizing over *when* to do it, lifts the decision load, and brings a sense of certainty and control.

Even better, they are remarkably resistant to volatility. Even if you lie sick at home for three days, "Fresh & Clean" will not collapse — because the trigger "walking through the front door" never happened, so the rule was never broken. This is the exact "anchor" effect championed by many classic habit-building theories (such as *Atomic Habits*).

### **Playbook 4: Breaking the Whole into Parts — Using "Focus Groups" to Increase Fault Tolerance**

Still, even if we rely on lots of lightweight mini-Focuses, we can't guarantee they will be bulletproof in every circumstance. In real life, a tiny, unavoidable accident (getting sick, going on a business trip) can trigger a cascading collapse of the entire tree — and weeks of effort along with it. Meanwhile, a huge pile of mini-Focuses also makes the list sprawling and hard to manage.

**That's where another neat trick comes in: Focus Groups.**

The rules of "Focus Groups" work like this:

- You can bundle several related National Focuses (such as the five sleep-schedule Focuses above) into a single "Focus Group."
- As a whole, the Focus Group acts like one oversized node and can serve as the parent node for other nodes.
- Every Focus Group comes with a **"Fault-Tolerance Quota."** For instance, a group made of five Focuses can be configured to "allow one Focus to go dark." As long as at least four remain lit, the entire Focus Group still counts as lit, and **its child nodes will not go dark.**

This not only makes it far more intuitive to organize your National Focus Tree by category (e.g., Morning Focus Group, Energy Focus Group, Safety Focus Group), it also massively boosts the system's fault tolerance, ensuring a single "black swan" event won't wipe your progress back to zero.

### **Playbook 5: Keep the People, Lose the Land — Both Will Remain — Collapse and Reconstruction Are the Lifeblood of RSIP**

Another headache-inducing challenge in RSIP is that over time, some National Focus nodes inevitably collapse, forcing the system to roll back — which tends to feel deeply discouraging.

**Yet this is unequivocally a good thing. We should let it collapse openly, gladly, and without hesitation.**

**The first piece of good news: collapse is the most efficient "debugger."**

Whenever a National Focus node collapses — for whatever reason — it proves one thing with 100% certainty: the path represented by that node was not "natural" enough to survive stably over the long term. And "long term" means every circumstance, every state, and every fluctuation has to be accounted for.

Only a collapse like this acts like a missed question on an exam, letting us spot where a path is unstable and how to improve it:

- If the maintenance cost is too high, can we split it into several simpler mini-Focuses?
- If it collapsed when you were exhausted, can we place a fatigue-prevention Focus ahead of it?
- If you simply forgot, can we add a "reminder" Focus to keep yourself out of "forget-prone states"?
- If it's flat-out impossible, should we replace it with a more reasonable demand?

In fact, the author's own current 30 National Focuses only emerged after four or five rounds of collapse and over a hundred days of exploration. Every collapse uncovered a new flaw and a new fix, eventually shaping the system into what it is today.

**The second piece of good news: your habit's "internalization progress bar" never gets wiped.** As time passes, the nodes lit up in your National Focus Tree gradually internalize into habits, and their maintenance cost steadily drops. And that internalization "progress bar" **is NOT lost when the National Focus Tree resets!**

For example, if a 20-node National Focus Tree collapses, yes, that means it will take another 20 days to rebuild it. Yet it also means Node 1 has likely been kept up for 19 days, Node 2 for 18 days, and so on. By the time of the collapse, the progress bar for turning those nodes into habits has already come a very long way.

![Figure 29](images/fig_28.jpg)

This diagram shows a simple model: the darker the green, the more ingrained the National Focus has become as a habit.

If this National Focus Tree collapses on Day 6, all the Focuses return to your "hand" (your Focus library) — yet their habit-formation progress bars remain intact! In your second run through the tree, even if you take a different route, re-introducing and maintaining those old Focuses will be much easier, allowing you to explore even deeper.

It works just like a popular **roguelike game**: after dying on a run, you retain part of the stats and buffs you earned along the way, making it easier to push into deeper levels next time. Players never expect to beat the game on their first run. **Moving forward step by step through the loop of "fail — grow stronger — try again" is the true essence of RSIP.**

### **24**

**First, let's recap the overall logic. Quite a few people assume RSIP is nothing more than "backtrack to the easiest point to fix, then build up habits gradually." That is a classic misunderstanding.**

In reality, "backtracking" and "habit building" are not the most important parts of RSIP's framework. Backtracking is merely a small trick for selecting *Joseki*; in that sense, it accounts for less than 10% of the entire RSIP system.

**The true core of RSIP is an evolutionary system that uses a recursive backtracking algorithm to integrate and organize a large number of local optima (National Focuses) in order to intervene in macroscopic Steady States.** Under finite resources, it solves the race between "the rate of Steady State improvement" and "the rate of rising maintenance cost," systematically searching out a path that transforms the Steady State as a whole.

**Put directly, RSIP can be summarized as the following ten-step chain of reasoning:**

**Question 1: Why is fighting a "macroscopic negative state" almost guaranteed to fail?**

- **Renormalization Group Theory inspires us to notice that the same system, viewed at different scales, is dominated by different-scale factors — forming nested, multi-layered "Magnetic Domain-like" structures. Many factors that look crucial at small scales average out at large scales, and vice versa.**
- Examining life through this lens, we see the exact same phenomenon: factors at different scales — mood, environment, habits — act as Boundary Conditions at their respective scales, producing Steady States large and small, i.e., "No-Escape Zones." Each No-Escape Zone is locked in by those Boundary Conditions and is statistically resistant to being changed by willpower alone.
- Whether it's sheer willpower or a local self-control tactic like CTDP, both are powerless — even negligible — in the face of a macroscopic negative Steady State. Trying to resist with these microscopic forces is like trying to brute-force a magnetic moment to flip inside an already formed Magnetic Domain: in the long run, it is doomed to fail.

**Question 2: What kind of strategy actually stands a chance of cracking a "macroscopic negative state"?**

- Yet we are not without hope: no matter how impregnable a macroscopic "No-Escape Zone" looks, tracing backward along the timeline almost always **maps** it onto a micro-scale "Effective Intervention Node" where willpower still has leverage. Only at these nodes does willpower stand a chance of blocking the negative Steady State.
- **This lets us apply a filter: any strategy capable of reliably and reproducibly leveraging microscopic force to pry open a macroscopic Steady State can only come from the solution set of "intervening at Effective Intervention Nodes." That solution set is our search space.**
- We call such a strategy a "*Joseki*" (National Focus). Each Focus is a local optimum that amplifies our willpower by "deflecting a thousand pounds with four ounces," reproducibly neutralizing a negative state — just like fighting a boss in a video game: attacking the boss's phantom decoy (struggling inside the macroscopic Steady State) will only miss; only by finding the real body (the Effective Intervention Node) and striking it cleanly (introducing a National Focus) do you actually chip away at the boss's health bar.

**Question 3: So how do we organize these strategies together?**

- **The good news is: adding National Focuses often creates a 1+1>2 synergy!** Every Focus that successfully holds acts like a tiny perturbation added to your macroscopic Boundary Conditions, nudging the system into a slightly improved "Metastable State." Within this friendlier Metastable State, introducing other Focuses indirectly becomes easier. In theory, using the principle of "winning where victory is easy," we can introduce a host of tiny Focuses and dismantle the negative Steady State piece by piece like a game of Jenga.
- **The bad news is: maintaining these Focuses also consumes self-discipline resources.** Some Focuses are too hard; some offer poor return on effort; some clash with one another. If introduced in the wrong order, **maintenance costs rise faster than the Steady State improves, and the entire Focus system collapses in an instant.** **Therefore, the order in which Focuses are added — and how they are structured — is the heart of the problem.**
- To solve this, we borrow the logic of a "recursive backtracking algorithm" to explore the insertion order: organize all Focuses into a "National Focus Tree." Add at most one new Focus per day as a child node; whenever any node fails, you must extinguish that node and recursively extinguish all of its child nodes, rolling the system back as a whole.
- Like natural selection, this algorithm self-organizes a path that obeys "winning where victory is easy": the higher a Focus's cost-effectiveness and the lower its maintenance cost, the more naturally it settles down toward the root of the tree. Root-level Focuses enjoy the strongest protection because the cost of failing them is enormous. Conversely, overly difficult Focuses naturally get pruned and pushed out to the tips of the branches, waiting until the system improves enough for them to survive stably.

---

### **Epilogue**

### 25

This article was sparked by a post about ADHD by @Allvinn that I stumbled across on Xiaohongshu. At the time, moved by my own years of bitter struggle with ADHD and self-control, I casually left a few comments — never expecting that it would plant the seed for gathering all those years of thinking into this piece.

To be completely honest, I am nothing special. I was just an ordinary student who grew up spoiled by my parents and addicted to video games, dogged for years by terrible habits and severe self-control problems. Throughout my past, my grades constantly yo-yoed between the bottom of the class and the top. Luckily, stumbling along the way, I somehow made it into grad school and a PhD program, becoming an unremarkable lab grunt who gets to sit quietly at a bench doing work I actually love.

In truth, most people start thinking about "self-discipline" in one way or another from the moment they first gain a bit of awareness; I just happened to keep thinking about it a little longer than most.

Still, now that we've reached the end of this article, there is one message I care about conveying even more:

> **I deeply despise how so many marketing accounts and "knowledge influencers" today wildly overhype and deify "self-discipline" and "methodology" — as if simply learning their framework or signing up for their bootcamp will make you disciplined, hardworking, ready to rewrite your destiny and stage an epic comeback.**

I don't buy that for a second.

**In reality, self-control methods are never a magic pill that puts life on cheat mode.**

**Even if you achieved absolute self-discipline — so what? It is still just one piece among countless puzzle pieces in your life, and not even necessarily the most important one.**

There are so many other pieces that matter just as much or more: physical and mental health, family environment, social resources, personality, relationships, elusive luck, even the era you happen to live in. Like reefs of fate, like pins on a Galton board, they can deflect the efforts of even a brilliant, disciplined young person toward completely unknown destinations.

Yes, plenty of people in our era suffer from a *lack* of self-discipline; yet plenty of others suffer just as much from *excessive* self-discipline, crushed by rat-race pressure and an obsession with being "excellent." **Self-discipline has never been something everyone needs. What many people need far more is rest, health, and the freedom to do what they love.**

**So the effort behind this article is really just trying to help some people, to some extent, solve some of their problems.**

Not everyone needs self-discipline;

Not everyone who needs self-discipline will suit the methods proposed here;

Not everyone whom they suit will understand them;

And not everyone who understands them will truly benefit from them.

Yet I know firsthand — from over a decade of living through it — the regret, the missed opportunities, the mental friction, and the helplessness that come from lacking self-control.

Out in this vast sea of people, could there be another me? If someone like that really is out there, I would like to hold up a small umbrella for them.

Even if this umbrella helps just one person in a thousand — someone who resembles who I used to be — then all of this will have been more than worth it.

### 26

**Having talked about the personal, let's talk about society.**

**Today, society has finally developed a certain degree of understanding and compassion for depression. Yet by comparison, our understanding and compassion for "lack of self-control," "procrastination," and "ADHD" remain woefully inadequate.**

Nowadays, more and more open-minded people recognize that depression is a real mental illness, not just "being melodramatic" or "dwelling on things." They are beginning to try to understand the real suffering caused by shattered attention, anhedonia, sleep disorders, emotional numbness, and even physical somatization.

Yet toward people with ADHD and chronic self-control difficulties, society's attitude often remains blunt, harsh, and devoid of empathy:

- Their procrastination, sluggishness, and difficulty taking action are mocked as "lazy people making excuses";
- Their scattered focus and vulnerability to addictive patterns are brushed off as "weak willpower" and "having no self-restraint";
- Even when people with ADHD fight tooth and nail to improve themselves, grieving every slip out of control, what they get back is often cold ridicule: "self-indulgent pity," "restless and unfocused," "just pretending to try," "better off working on an assembly line."

**In a cultural climate like this, people refuse to respect an objective fact: human self-control has limits.** Many are unwilling to admit that human agency is not infinite — it is bounded by neural architecture, hormone levels, psychological state, environment, long-standing habits, and countless other objective factors.

A "lack of self-control" has never been a mindset problem that you can fix with pep talks and persuasion. It is an objective engineering problem, a systems problem, and even a medical problem.

Trying to solve it with slogans, chicken soup, motivational whipping, and lectures about "just tell yourself X, Y, Z" is just as absurd as comforting someone with depression by saying, "You're too fragile," "Just be more optimistic," or "Why don't you just look on the bright side?"

I love that line from *The Great Gatsby*:

> "Whenever you feel like criticizing any one, just remember that all the people in this world haven't had the advantages that you've had."

**Just as human joys and sorrows are not mutually intelligible, neither are the conditions people start with when it comes to self-discipline.**

- Some people grew up building strong baseline habits inside an encouraging, driven environment; for them, writing down a schedule and smiling at themselves in the mirror a few times a day might be enough to achieve Easy-mode self-discipline;
- Others grew up addicted to their phones, mired in sluggish habits, surrounded by a demoralizing home environment; starting from there, achieving self-discipline can be a Hard-mode chasm.

Because self-control is something almost all of us face from childhood, nearly everyone has thought about it at least a little. So what happens when all these different people think about "how to control yourself"?

**It produces society's prevailing understanding of "self-discipline" — some stop after fifty steps, others after a hundred.**

**In essence, self-control methods are simply prosthetics compensating for a deficit in self-control — just as crutches and wheelchairs compensate for a deficit in mobility. Healthy people don't need crutches or wheelchairs, and once a patient's injury heals, they stop needing them too.**

The moment the gap is filled, people stop looking for better crutches or wheelchairs. So the advice turns into the fable of the little horse crossing the river: Easy-mode players tell you to smile in the mirror; Medium-mode players suggest putting your phone away and making a plan; Hard-mode players insist you need external accountability, maybe even livestreaming yourself studying.

**And out of this springs a deeply counterintuitive social phenomenon.**

Self-discipline is only one among many ingredients of personal achievement. Easy-mode players don't just achieve self-discipline more easily — they also tend to enjoy better baseline habits, supportive environments, and richer social resources, which makes achievement come more easily to them too. So if you look at successful people, odds are they came from "Easy mode." In their eyes, self-discipline was always as effortless as doing push-ups in an elevator.

This creates a bizarre **Survivorship Bias** — **the more accomplished a person is, the more likely they are to have relied on inefficient self-discipline techniques.** Just as the healthiest people have the least real experience using crutches and wheelchairs.

**Even more frightening, when Meritocracy holds these Easy-mode players up as role models for everyone and hands them supreme authority to speak on the subject, it breeds a cruel, "let them eat cake" atmosphere toward people who genuinely struggle with self-control.**

I've lost count of how many comments I've scrolled past from so-called "been there, done that" veterans sneering at self-control methodology: "Back in our day there was just one road up the mountain — you put your head down, worked hard, and got it done. What's with all this overthinking?"

I've also lost count of how many times I've brought this up with elite friends with spotless résumés, only for them to shrug with that breezy, enlightened air and lecture me sarcastically: "Honestly, self-discipline is a fake problem. Life is an open field — eat when you want, sleep when you want, scroll when you want. Isn't it better to just live however you like?"

To elites like these, it's as if the only real suffering is the anxiety of overwork. They have never known the crushing real-world weight of lacking self-control, so to them, the regret and struggle of chronic underachievers looks like nothing more than a misguided obsession with hustle culture — not even worthy of a shred of empathy.

Another time, I watched an interview with a *gaokao* top scorer. When the host asked what he thought about so many students feeling lost, depressed, unmotivated, and unable to discipline themselves, the top scorer paused briefly, tilted up a proud, youthful face, and said with earnest bewilderment:

> "To be honest, I can't really understand how someone could just have no motivation at all."

Perhaps in his world, self-discipline is as simple as breathing and walking, and motivation as reliable as the morning sun. So he probably meant no malice — he just genuinely could not comprehend it.

Even more often, we see marketing accounts and influencers draped in gleaming credentials sharing their so-called "self-discipline secrets." Click in, and the whole post is actually about "because of love" or "because of high energy." And those are the relatively normal ones! Plenty of others are busy selling courses, endlessly spouting "mental models" and "cognitive upgrades," mixing in Taoism, Zen, energy ascension, and spiritual healing.

**I am not blaming the people who have had smooth sailing. It isn't their fault.**

I am simply pointing out a fact: human experiences are not automatically interchangeable, and subjective effort can never exist in isolation from objective conditions.

Of course, we can't expect everyone to understand intricate psychological mechanisms or behavioral science — we can't even expect everyone to be kind.

Still, beyond those who walked fifty steps or a hundred, I was willing — as someone with ADHD starting from terrible baseline self-control — to set out from the very lowest starting line on a Long March spanning over a decade.

Behind these two generations of methods lie hundreds of failed ideas. Of the hundreds and thousands of frameworks floating around the internet and in books, I thought through, tested, and analyzed every single one. Only after all of that did I finally reach the finish line — finally attaining the self-discipline level of a normal person.

Maybe — just maybe — this road only works for me. Yet dear stranger, if it can help even one person, even just you, then I believe every bit of it was worth it.

I hope that amidst today's dazzling jumble of vague "advice" — endless permutations of "put down your phone," "make a plan," "imagine the future," "tell yourself" — this charts a genuinely different path, one belonging to "technology."

> "Genghis Khan's cavalry had an attack speed comparable to that of twentieth-century armored forces; the Northern Song dynasty's bed crossbow had a range of 1,500 meters, roughly comparable to a twentieth-century sniper rifle. Yet these were still merely ancient cavalry and crossbows, incapable of standing against modern forces. Fundamental theory determines everything, and the Future History School saw this clearly."

That is the truest reason I wrote this article.

### 27

One final note: the author will never monetize this content itself, will never create a paid community, and does not ask for follows or tips.

**Money can be earned and spent; attention can gather and scatter; but ideas and technology endure forever.**

If this article is fortunate enough to help you, my sole wish is not your likes or repayment — it is simply that more people will offer an extra measure of respect and empathy to those whose circumstances, habits, achievements, or degrees fall short of their own; that you will be willing to stand up for the vulnerable and speak up for those who have fallen behind. That would make me more than content.

(Of course, leaving a comment is even better — I read every single one carefully.)

**Finally, allow me to close in the style of an MIT License:**

> Anyone is granted the right to freely and without restriction use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the content of this article, and to use this content for commercial purposes, without seeking permission from the author or paying any fees, provided that the original author is credited. All revenue generated from adapting this article into videos, comics, posts, or other formats belongs entirely to the adapter; the author takes not a single penny. Furthermore, all revenue from tips, gifts, and similar donations will be used solely to promote this content itself. However, if the author personally contributes labor to participate in a commercial project based on this article (such as planning, co-development, etc.), the relevant rights and terms shall be negotiated separately according to standard commercial practice.

**The purpose of this article is precisely what I wrote at the end of [this answer](https://www.zhihu.com/question/22164041/answer/148128347) — Workers of the world, unite!**
