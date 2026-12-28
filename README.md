### Balveer Dhanoriya

**AI engineer — agentic systems, RAG, voice AI.**

Eight years shipping software that has to survive production. I started in mobile —
offline-first POS on broken hardware, a VPN client on three form factors — which is
where I learned that the interesting failures are never in the model.

Today I build AI systems end to end: architecture, cloud, delivery.

**Currently building:** Shelfmark (native Mac Markdown library, Rust) and Vantage 0.7 (GPUI dashboard for AI-agent git work).

**What I'm working on**

- **[GraphMind](https://github.com/beingbalveer/GraphMind)** — open-source, AI-native
  learning workspace. Conversations branch into a DAG instead of scrolling away; a
  roadmap generator and study planner sit on top of it, with spaced-repetition
  reviews, quizzes, code challenges and teach-back sessions. Hybrid RRF retrieval
  over Postgres (`tsvector` + `pgvector`), provider-agnostic core across Gemini,
  Claude, OpenAI, DeepSeek and local Ollama. Apache-2.0.
- **[Vantage](https://github.com/beingbalveer/Vantage)** — a fast, local, native GPUI
  dashboard (Rust, MIT) for multi-repo git work: every branch, pending change and
  working-tree state across your repos at a glance, built for a world where the
  commits are written by AI agents. Signed in-app updates; v0.7.0.
- **[Shelfmark](https://github.com/beingbalveer/shelfmark)** — a native macOS Markdown
  reader and virtual library in Rust + GPUI (the framework behind Zed). No WebView,
  no JavaScript runtime; Markdown is laid out and rendered natively with Metal. MIT.
- **Production voice AI** — sub-600ms speech-to-speech over WebRTC, in-call tool
  execution, and code-mixed Hindi–English ASR for the Indian market.
- **Deterministic agents** — a six-stage research pipeline that verifies every
  citation against its source text with an adversarial LLM judge.

**How I think about it**

Agents are 20% prompts and 80% distributed systems. Idempotency, stop conditions,
context budgets and evals are what make the difference between a demo and something
a business runs on.

**Elsewhere**

[balveerdhanoriya.com](https://balveerdhanoriya.com) · [LinkedIn](https://linkedin.com/in/balveer-dhanoriya) · balveerdhanoriya@gmail.com
