# Hi, I'm Neha Shaah 👋

**GenAI & Applied ML | AI Consulting | 11+ years turning messy industrial data into decisions people actually act on**

I build AI systems that sit next to the people doing the work — technicians on the shop floor, quality engineers, warranty analysts, claims reviewers — and make their next decision easier. My background is in engine calibration and automotive diagnostics, which I've carried into applied ML and generative AI: I care less about model architecture for its own sake and more about whether the output changes what someone does in the next five minutes.

I'm currently focused on AI consulting for automotive, manufacturing, and sustainability-driven businesses — helping teams go from "we have a lot of data" to "we have a system that makes the right call, reliably, in production."

---

## What I work on

**Diagnosing failures, not just detecting them.** Modern electronic engines throw multiple simultaneous fault codes, and neither technicians nor service manuals agree on which to chase first. I designed a GenAI-based fault-prioritization system that ranks fault codes, generates failure-mode explanations, produces a consolidated checklist, and renders an interactive fault tree that eliminates impossible failure modes for the specific vehicle. In production, it cut roughly 100 technician-hours/day and lifted field productivity ~10%.

**Closing the loop between detection and prevention.** I've shipped systems across the full maturity curve — descriptive (what happened), predictive (what's likely to fail), and now prescriptive/preventive (how do we stop it recurring). That includes an LLM + RAG based anomaly detection system for warranty claims that cross-references field attachments (photos, scans, OBD/app exports) against telematics and CRM data to catch duplicate or fabricated reports — saving an estimated ₹2–3 crore annually on a single claims category, with a caching layer (Redis response + LLM caching) to keep it cost-sane at scale.

**Making analysis a conversation, not a spreadsheet chase.** I built a Six Sigma "ask-me-anything" quality insights agent on Databricks (Genie + Unity Catalog + a custom Databricks App), unifying SAP, CRM, Salesforce, and telematics data behind one conversational and agentic interface. Hypothesis testing that used to take a quality engineer a week now takes ~10 minutes — a ~100x productivity gain for that workflow.

**Making GenAI cheap enough to run on every line.** For a high-frequency, cost-sensitive translation workflow (English ⇄ colloquial, code-mixed Hindi with automotive terminology preserved), I evaluated and fine-tuned local LLMs (IndicTrans-family, AI4Bharat, and Meta/Llama-family models) to avoid recurring inference costs, landing on a memory-constrained local deployment. Currently scoping the same approach across 22 Indic languages.

**Beyond automotive**, I've worked on topic modeling, route/logistics optimization, recommendation systems, and forecasting — including production use of AutoGluon for fast, high-quality time-series forecasting baselines.

---

## How I think about this work

- **Adoption over accuracy.** A model that's 2% more accurate and never opened by a technician loses to a checklist that's 90% accurate and used every shift.
- **Cost discipline in GenAI.** Recurring LLM cost is a design constraint, not an afterthought — caching, local/open models, and right-sizing the model to the task are part of the architecture, not an optimization pass later.
- **Close the loop.** Detection is a means, not an end — the goal is systems that feed back into prevention (Six Sigma / RCA workflows), not just dashboards.
- **Talk to the field.** Every system above started with sitting next to technicians, quality engineers, or claims reviewers and watching how they actually work today.

I write about applied GenAI, agentic systems, and responsible AI at **The AI Jigsaw** (my LinkedIn newsletter) and speak/organize sessions with the **WiMLDS Pune** community on multi-agent systems and LLM application development.

---

## Core stack

`Python` · `PySpark` · `SQL` · `Databricks (Genie, Unity Catalog, Apps, Serverless)` · `LLM/RAG architectures` · `Redis (caching)` · `Flask / Django + OAuth` · `Local LLM deployment (Llama, IndicTrans, AI4Bharat)` · `AutoGluon` · `Classical ML (classification, ranking, anomaly detection)` · `Azure`

## About this profile

The repos pinned here are a mix of:
- **Public** — generic, sanitized reference implementations (RAG pipelines, local LLM inference, forecasting patterns) I use to demo approach and technique.
- **Private** — architecture write-ups for the flagship projects above (no proprietary data or code), kept private and available on request — useful as interview-depth reference material.

📍 Mumbai, India · Open to AI consulting engagements (automotive, manufacturing, sustainability)
🔗 [LinkedIn](https://www.linkedin.com/in/neha-shaah)
