# AI agents in production, not in a demo

> A fixed-scope sprint: we pick one to three workflows, put agents on them in your systems, measure them with tests and numbers, and train your team to run them.

Web version: https://palo-alto.ai/ai-native/ai-agent-deployment/

## Workflows we usually start with

- Engineering: coding agents with review gates, tests written by a different model than the code, release checks.
- Quality: agents that run the regression suite, read the failures and file the bug with a reproduction.
- Support and operations: first-line answers from your own documentation, with a human approving anything that leaves the company.
- Sales operations: a CRM that updates itself from calls and messengers, and drafts follow-ups for a person to send.
- Shared memory: one context for all your AI tools and people, see [shared agent memory](https://palo-alto.ai/solutions/shared-agent-memory/).

## What makes it production

Every agent we ship has four things: memory of your company, permissions enforced in code rather than in the prompt, a written rule file it loads every time, and tests for the failure modes we agreed on up front. In our experience, an agent missing any of the four tends to become a demo that quietly stops working. No system is perfect, so every workflow also gets monitoring and a human escalation path. We have the scars to prove it: our [casebook of control-plane failures](https://github.com/tonydzi/agent-control-plane-casebook) is public.

## Steps

Week 1: choose workflows and the number that defines success. Weeks 2 to 4: build in your systems, with your engineers next to us. Final week: measure against the baseline, hand over code, rules and runbooks, train the team.

## What it costs

| Step | Price | Terms |
|---|---|---|
| Proof of concept | $7,500 | two weeks, one workflow built in your environment and measured against the baseline, whatever the result |
| Deployment sprint | $15,000-$40,000 | four to six weeks, aiming to put one to three workflows into production; the timeline is fixed in the written scope; handover and training |
| Ongoing care | $2,000-$6,000 / month | model updates, new workflows, monthly quality audit |

## Questions

**Which models do you use?**

Whichever fits your data and budget: Anthropic, OpenAI, Google and open models. Our own fleet runs 32 models, so we choose from measurements, not loyalty.

**Who owns the result?**

You do. Code, prompts, rule files and documentation live in your repositories and accounts.

## Contact

- Book a call: https://calendly.com/paloaltolab/1-on-1
- WhatsApp: https://wa.me/13412229178

Anton Dziatkovskii, Palo Alto AI Research Lab. Last updated 2026-12-04.
