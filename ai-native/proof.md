# Proof you can check before we talk

> No testimonials on this site: I do not publish quotes you cannot verify. Instead, here is the AI-native lab I run, in public, with links.

Web version: https://palo-alto.ai/ai-native/proof/

## Case: our own lab runs on agents

The Palo Alto AI Research Lab is my working example of an AI-native company. Agents on several machines work through 32 models from several vendors; the fleet has processed 147.4 billion tokens ([public ledger](https://palo-alto.ai/fleet/tokens/), 2026-11-29). Thirteen daily autonomous lanes do code review, documentation checks and bug reports, with a human approval gate on anything that leaves the lab.

The CRM is fed by agents from messengers and calls: 14,210 contacts and 12,343 two-way conversations (internal measurement, 2026-12-03). Rules for every model live in one versioned file, and every failure is written down.

## Case: code accepted by strangers

Since 2026-08-01 the fleet has produced 135 pull requests merged into 88 other people's repositories ([re-measured 2026-12-04](https://palo-alto.ai/fleet/code/)). Among the maintainers who accepted the work: Microsoft Semantic Kernel (a fix to an anti-SSRF validator), Google ADK for Go, the Gemini cookbook, Alibaba Qwen Code and UK AISI inspect_ai. [Repository-by-repository list](https://github.com/tonydzi/github-evidence).

## Case: the hard lessons, published

- *Keeping Agents on a Leash: An Eight-Domain Control Model for AI Agents with Delegated Authority* · [DOI](https://doi.org/10.5281/zenodo.22691782) · [code](https://github.com/tonydzi/agent-leash)
- *Silent by Construction: A Casebook of Control-Plane Failures in a Production LLM Agent Fleet* · [DOI](https://doi.org/10.5281/zenodo.22688465) · [code](https://github.com/tonydzi/agent-control-plane-casebook)
- *Rules as Files: Governing the Behaviour of LLM Agents Across Sessions, Machines and People* · [DOI](https://doi.org/10.5281/zenodo.22694070) · [code](https://github.com/tonydzi/claude-bible)
- *Operating a Human-Governed Multi-Machine LLM Agent Fleet: An Experience Report* · [DOI](https://doi.org/10.5281/zenodo.22639714)

## Contact

- Book a call: https://calendly.com/paloaltolab/1-on-1
- WhatsApp: https://wa.me/13412229178

Anton Dziatkovskii, Palo Alto AI Research Lab. Last updated 2026-12-04.
