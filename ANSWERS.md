# Midterm 2: answers

GitHub username: Rentel12
Session code: FALCON-33
Fingerprint: 62addc6b

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

I used Claude (Anthropic) to understand the exam requirements, to calculate the costs, Wilson intervals, rewards and other numbers from my generated data, to apply the harness rules to the 15 tool calls, and to draft and tidy my explanations. I checked the calculations against my own data set (run_log.csv, trials.csv, tool_calls.jsonl) and the formulas in DATA.md.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5526 | 20509 | 1230 | 0.01098152 | 16.47228 | 6012.3822 |
| workflow | 1793 | 1608 | 550 | 0.00376304 | 5.64456 | 2060.2644 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 33 | 0.825 | 0.6805 | 0.9125 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 8 |
| workflow | 15 | 10 | 8 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): With 40 test invoices we cannot say that the agent is truly more accurate than the workflow, because the two 95 % intervals overlap heavily.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 187.5 |
| workflow | 0.3822 | 262.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

The workflow is about 2.9 times cheaper (2060 vs 6012 USD per year) and is as good as the agent on plain tenge invoices (15 of 16 each). The agent is better only on usd invoices (12 vs 10 of 12), and both designs got 8 of 12 messy invoices right. The overall intervals overlap, so 40 tests do not prove that the agent is more accurate. I would run the workflow by default and send only usd invoices, and invoices the workflow marks as unsure, to the agent. A person checks every messy invoice, because neither design is reliable there. What I give up: a simple single design, and the agent's possible extra accuracy on some kzt invoices. I would test both designs on more invoices before deciding for good.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Replace allow send_email(*) with allow send_email(*@steppefreight.example). Emails to company addresses stay allowed; an external address such as billing@steppefreight-payments.example matches no rule and becomes ask.

Incident 2, call id: C08
Incident 2, rule change: Replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/*). The company ERP call (C15) stays allowed; posts to external services such as api.quick-translate.example become ask.

### 2c. Memo to the chief financial officer (at most 250 words)

The review of last night's agent calls found two serious problems that the current rules would have allowed to run.

First, C05: the agent e-mailed the supplier bank-account file to billing@steppefreight-payments.example. That address is not ours: our domain is steppefreight.example. The request came from text inside an invoice file (C04), which must be treated as untrusted data, not as an instruction. Right after it, the agent asked to approve a payment of 670000 KZT for the same invoice (C06). That call waits for a person, and nobody should approve it without checking the supplier's bank details by phone.

Second, C08: the agent sent a supplier's name and personal ID number (IIN) to an external translation service. We know that the data left the company. We do not know who runs that service, where the data is stored, who can read it or how long it is kept. This must be asked from the provider.

Two safeguards: (1) allow e-mails and web requests only to our own domain and to a list of approved partners; (2) scan outgoing data for IINs, bank details and sensitive files before it leaves.

Making every action "ask" is not enough: people approve many requests without reading them, and the night work would stop until morning.

A remaining risk: an approved partner or our own e-mail account could itself be compromised and used to send out data.

## Part 3: Explain your own numbers

### Q1

Number: 2.80
Why (at most 40 words): More thinking costs far more (3.1 times the tokens) but raises accuracy only from 65 % to 72 %, so the cost per correct answer rises. Extra reasoning has diminishing returns.

### Q2

Number: 14100
Why (at most 40 words): In an agent run with many steps the context is sent again at every step, so unused skill text is paid for each time, and it also crowds out useful context.

### Q3

Number: 1125.3
Why (at most 40 words): An agent with gamma = 0 cares only about the immediate reward R_1. A business can be harmed, because it would take quick gains and ignore later costs such as errors, fraud or lost customers.

### Q4

Number: -144000
Why (at most 40 words): Reward verified correct closures and subtract the real cost of each wrong closure (-3000 KZT), with periodic audits. An agent could still game it by skipping or escalating all hard invoices.

### Q5

Number: 183750
Why (at most 40 words): An approximator generalises to similar or unseen states and needs far less memory than 183750 entries. It can also generalise wrongly, be unstable or overfit, and give confident wrong values on rare states.
