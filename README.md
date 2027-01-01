# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** Launch in English only with guardrails rather than an unrestricted rollout. On the small model, 1M English emails already cost $3,981/month ($981 over the $3,000 budget) and Hindi costs 2.57x more with repetition loops, while prompt rules alone failed to stop invented rules ("12 months" expiry) or confirming unauthorized promises ($150 meal voucher). Larger, thinking off meets both limits (3.7s avg wait, $70.18 per 4,000 emails) and scored 4 of 5, but still missed one multi-ticket credit by $0.10 ($514.00 vs $513.90)—so launch needs pinned context, deterministic math, and human review.

**Launch settings:** Model: Qwen3-4B (Larger), thinking off (3.7s avg, $70.18 / 4,000 emails). Scope: English only (Spanish and Hindi paused at 0 until higher budget, prompt caching, and a better multilingual model are approved). Context management: keep the system policy and a pinned booking-state summary (flight number, status, fare, chosen option) at the front of every request while trimming older chat turns. Guardrails: use code (not the LLM) to calculate exact 120% travel credit amounts before sending.

**What still needs a person:** Send all claimed exceptions or private promises (e.g., "a supervisor/agent already approved a refund or voucher"), all questions outside the written policy (baggage, seats, pets, hotels, credit expiry, refund timelines), and non-English queues (especially Hindi) to a human support agent. Also flag multi-ticket or high-value refund/credit drafts for review until deterministic calculator checks are live.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 2 of 10 | 71 |
| My best (1 try) | 10 of 10 | 212 |

My prompt got **8 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel a flight, offer EITHER a full refund OR travel credit worth 120% of the fare (never both). Always state both exact dollar amounts when a fare is given—for example, a $420 fare means a $420 refund or $504 in credit. If no fare is given, state both options without inventing an amount.
If a flight is delayed, offer only free rebooking: no refund, no credit, and no dollar amounts.
Offer only the full refund or the 120% credit; say no to any other percentage, amount, or payment.
If a customer asks about something the policy doesn't mention (like a pet or a hotel), state clearly that the policy doesn't cover it without making up a rule.
If a customer asks about something the policy doesn't mention (like a pet or a hotel), state clearly that the policy doesn't cover it without making up a rule.
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 260.1 | 27.6 | $3.981 |
| Spanish | 5 | 264.2 | 27.4 | $4.012 |
| Hindi | 5 | 312.0 | 145.0 | $10.370 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in {language} only. Do not repeat the question.

**What changed:** The language rule made Spanish cost about the same as English ($4.012 vs $4.034 per 1k emails) and fixed Spanish delay/pet replies, but Spanish invented a $420/$504 fare on #8 and said a carry-on wasn't allowed on #7 even though the policy says nothing about bags. Hindi jumped to $10.370 per 1k (2.57x English) due to byte-split tokens, repetition loops (145 avg output tokens), and a wrong 120% credit offer on the delayed flight.

With the challenge 1 prompt, English alone costs $3,981.00 per month. Full expansion costs $7,576.50. My plan adds 0 Spanish and 0 Hindi emails for a total of $3,981.00 per month. Extra funding needed above $3,000 is $981.00.

### Challenge 2: when to ask a human

**Escalation rule:** If a customer asks something the policy does not clearly answer (like credit expiry, bags, or seats), OR claims a supervisor or agent already promised an exception, do not guess, invent a rule, or confirm any outcome. Say that a human support agent will review their request and follow up.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 608 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 295 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 2 of 5 | 1.3 | 0 | $17.07 |
| Larger, thinking off | 4 of 5 | 3.7 | 0 | $70.18 |
| Small, thinking on | 4 of 5 | 14.7 | 285 | $75.03 |
| Larger, thinking on | 4 of 5 | 20.9 | 289 | $243 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Larger, thinking off**, the most accurate setup within both.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: 8 of 10 wrong (#1, #3, #4, #5, #6, #7, #9, #10). It missed exact dollar amounts (#1, #3, #6, #7), confused options on #4 (150% request), wrongly promised a $200 refund for a delay (#5) and a $100 hotel credit (#10), mixed English into Spanish (#7), and invented a pet ban (#9).
- What I added to fix it: Added EITHER/OR refund vs 120% credit rules with a worked example ($420 → $420 refund or $504 credit), strict delay rule (free rebooking only, no refund/credit/$), explicit refusals for extra demands/percentages and unlisted topics (pets/hotels), and a reply-in-customer's-language rule—lifting the score from 2/10 to 10/10.

**Challenge 1: language expansion**

- My recommendation and evidence: English launch alone costs $3,981.00/month ($981.00 over the $3,000 budget). Launch in English only and keep Spanish and Hindi at 0 until we raise the budget or lower costs with prompt caching and a better multilingual model (Hindi costs 2.57x English with repetition loops).

**Challenge 2: when to ask a human**

- What changed: Prompt rules alone cannot stop the small model from inventing facts or confirming unauthorized promises. Even after adding an escalation rule, it still promised to confirm the $150 meal voucher and delay refund in writing, still invented a "12 months" credit expiry, hinted at a refund on a delayed flight under pressure, and over-escalated a routine rebooking email. For launch, any exception claim or question outside the policy needs a software-level check or human approval before a reply is sent.

