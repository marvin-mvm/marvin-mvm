# Marvin Mata

**AI Product Engineer · Licensed Mechanical Engineer · AI agents, API integrations and automation**

I build with AI every day, and I test my own ideas, not just new features.

**My story.** I came into software after 10 years managing engineering projects and running my own import and e-commerce business end to end. That background shaped how I build with AI: fast execution, backed by tests, guardrails, and real business math. I placed in the top 3% of ~6,000 entrants in Lovable Shipped Season 1 and launched two SaaS products solo. Two months after I finished the second, a US company brought me on as a contract AI Product Engineer within 48 hours of our first interview. I'm also completing the Generative AI and Agentic AI program at the Asian Institute of Management (AACSB-accredited) to pair daily shipping with formal study.

**How I think.** I'm a mechanical engineer, so I approach AI as a system: inputs, failure points, and safety limits. Most of what I build is the part that makes AI safe to leave running: human approval steps, spending limits, accuracy checks, and logs of what was decided.

**What I do now.** I lead the AI and automation work for two US companies under one owner: internal tools, integrations with warehouse, CRM and payment APIs, and AI agents that wait for a person before any step that costs money or breaks a rule. I build with Claude Code: I design the system, research and test the APIs, direct the code, and check the result before it goes live, with 1,500+ automated tests guarding production.

## Selected work

- **[takatax](https://github.com/marvin-mvm/takatax):** reads receipts, invoices and tax forms and turns them into a small business's tax figures. A fast model reads each field with a confidence score, doubtful documents escalate to a second model, and a tested rules engine does the math. 423 unit tests and CI. Live at [takatax.netlify.app](https://takatax.netlify.app). It started as a Python prototype: [takatax-python](https://github.com/marvin-mvm/takatax-python).
- **[content-engine](https://github.com/marvin-mvm/content-engine):** an agent pipeline for a regulated industry. Every stage is checked by a compliance rules engine, nothing is spent or published without human approval, and spend caps and a kill switch keep it safe to leave running.
- **[commerce-engine](https://github.com/marvin-mvm/commerce-engine):** a warehouse (3PL) integration over SOAP. It discovers operations from the WSDL at runtime, turns irregular XML into stable JSON, and records every order state change in an audit log.
- **[data-report-engine](https://github.com/marvin-mvm/data-report-engine):** turns government open data into published research reports, with a playbook of the data traps that produce wrong numbers and how each one is caught.
- **[photon-nexus](https://github.com/marvin-mvm/photon-nexus):** my own layered memory engine for LLMs, started Dec 2025: knowledge shards, cross-checked retrieval, and cached reasoning that's dropped when evidence contradicts it. A similar idea to Andrej Karpathy's LLM Wiki (Apr 2026).
- **[aimeo](https://github.com/marvin-mvm/aimeo):** AI personas from public profiles. Top 3% in Lovable Shipped Season 1.
- **[resinmind](https://github.com/marvin-mvm/resinmind):** full SaaS for resin artists, built solo: AI assistant, image AI, calculators, and payments.

*Most of my daily work is in my clients' private repositories; it shows as the green squares on my contribution graph. The repos here are my own projects and cleaned-up public editions with full write-ups.*

**Stack:** Claude Code · Claude API · Gemini · OpenRouter · TypeScript/React · Python · SQL (Postgres, pgvector) · Supabase · Cloudflare Workers · GitHub Actions · Lovable
