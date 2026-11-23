---
# REQUIRED FIELDS
title: "Crossfire Loop: You Are the Bottleneck"
slug: "crossfire-loop-multi-model-review"
permalink: /posts/{{ slug }}/
date: 2026-09-08
draft: true
layout: layouts/post.njk

# STANDARD FIELDS
tags: ["post", "ai", "agents", "code-review", "multi-agent", "workflow", "llm"]
author: "Jordan Mack"
id: "crossfire-loop"  # Used for image folder: /assets/images/posts/crossfire-loop/

# OPTIONAL FIELDS
# pinned: true  # Uncomment to pin post
# updated: 2026-09-09  # Only add when post is actually updated
post-image: "/assets/images/posts/crossfire-loop/post-image.jpg"
---

Software engineering used to operate at a slower pace. Difficult architechtural decisions followed by an extended period of implementation and testing. AI is taking over the implementation and testing part. Now the job of a software engineer is purely the difficult parts, condensed into a non-stop mentally taxing stream.

You are the bottleneck.

The Crossfire Loop is the agentic engineering solution we use at Sōnami. Several AI models review the work, attack each other's findings, and work together to get the resulting work as far as it can go before a human ever looks at it.

## Different Models, Different Blind Spots

Every model has strengths and weaknesses. One model is good at finding race conditions, another notices a missing test, and a third reads the spec more closely. When one model reviews its own work, it tends to miss the same things it missed while writing.

![Six bugs in one change. Each of three models catches three bugs, but different ones. Together they catch five of the six.](/assets/images/posts/crossfire-loop/blind-spots.svg)

In my use, their blind spots differ, so a panel from different model families catches more. That has a cost. A panel uses several times the tokens of a single reviewer. But tokens cost less than your attention.

## The Loop

![One model builds. Models from three companies review the change on their own. They look for bugs, scope creep, and over-engineering. Then the same models attack each other's findings, and two of five findings fall. One judge model asks of each remaining issue: is it real, is it in scope, and is the fix over-engineered? Then it rules fix, reject, or defer. Fixes go back to the implementer and the loop repeats. When nothing serious is left, the work goes to human review.](/assets/images/posts/crossfire-loop/loop-cycle.svg)

1. **Build.** The implementer writes the change. Tests must pass before any review.
2. **Review.** The panel reviews the change, each model with a fresh context. They look for bugs, scope creep, and over-engineering. Extra complexity counts as a defect.
3. **Refute.** More reviewers also mean more false alarms. So the same panel tries to prove each finding wrong.
4. **Judge.** One agent checks each finding against the code. Is it real? Is it in scope? Is the proposed fix over-engineered? Then it rules: fix, reject, or defer. Deferred items go to human review.
5. **Fix.** The implementer makes the simplest fix that works and runs the tests again.

The loop repeats until a round finds nothing serious.

## Who Builds, Who Reviews

The loop has two jobs, and they need different models. The **implementer** writes and fixes the code. It does most of the work, so it uses most of the tokens. It needs to be capable, but premium models are not worth the cost here. The **panel** reviews. Its models must be strong, and they must come from different companies, so their blind spots differ.

**Implementers**

| Work | Model |
|---|---|
| Most issues | Claude Opus, GPT Sol, or Grok. Open-weight models also work well here: Kimi, GLM, DeepSeek, Qwen, MiniMax, etc. |
| UI and visual work | Claude Opus |
| Long-form writing, such as blog posts and page content | Claude Opus |
| Small, non-functional fixes, such as labels, comments, and typos | A smaller model, such as GPT Luna or Claude Sonnet |

**Panel**

A normal panel has three seats: one each from Anthropic, OpenAI, and SpaceXAI. One seat goes to a premium model. For a hard problem, I seat all five.

![Three panels. The Astra Panel has three seats: Claude Opus at high effort, GPT Astra at low effort, and Grok at high effort. The Fable Panel has three seats: Claude Fable at low effort, GPT Sol at high effort, and Grok at high effort. The Hard Problems panel has all five seats: Claude Opus, GPT Sol, and Grok at high effort, plus Claude Fable and GPT Astra at low effort. Claude Fable and GPT Astra are the premium models.](/assets/images/posts/crossfire-loop/review-panels.svg)

The tag on each seat is the thinking effort. Premium models are stronger but cost much more, so they run at low effort. The others run at high. If the panel still disagrees after three rounds, a Fable round breaks the tie. If the disagreement survives that, it goes to human review. The names change as new models ship. The pattern stays the same: strong reviewers from different companies, with at least one premium seat.

**Why not only premium models?** It is a fair question. Premium models are the strongest, so one premium model, or a panel of only premium models, might seem just as good. When I tested this directly, the lighter models still paid for their seats. They caught issues the premium models missed, often enough to keep them.

**Why these three companies?** I also tested open-weight models from Chinese labs. On reviews and hard problems, they rarely found anything that the OpenAI, Anthropic, and SpaceXAI models had not already found. These three companies gave the best coverage together.

## Not Just Code

The same loop works for design. One model drafts a plan, a design, or a recommendation. The panel attacks it, the judge rules, and the draft improves until nothing serious is left. The next chart started this way. Three models each proposed a design, then debated the best approach until they agreed unanimously after six rounds.

## What Reaches Human Review

![Both setups start with the same 6 bugs and 4 decisions. One model reviewing itself resolves 3 bugs and 1 decision, but its fixes add 4 new bugs, so 7 bugs and 3 decisions go to human review. Crossfire resolves 5 bugs and 2 decisions, and its fixes add 1 new bug, so 2 bugs and 2 decisions go to human review.](/assets/images/posts/crossfire-loop/what-reaches-you.svg)

The last column is what goes to human review. Crossfire does not empty it. People still set the direction and make the calls that need a human. An intake agent turns each blocker into one plain question, so reviewers can answer fast. Most of the rest is settled before a human looks.

It costs more tokens. You get fewer bugs, better code, and most of all, you move significantly faster.
