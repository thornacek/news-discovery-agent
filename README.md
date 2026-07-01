# News Discovery Agent (LangGraph)

_Part of Thomas Hornacek's AI & Analytics portfolio. Skill definitions are grounded in certificate coursework and worked examples._

**One line:** Built an agentic, multi-step news-retrieval agent (NewsFindr) in LangGraph that personalizes, sources, and credibility-checks real-time news links for a user.

## Objective
Deliver real-time, personalized, credible news discovery — reducing information overload by retrieving and verifying articles matched to a user's interests.

## Data
- A user database of emails/interests; live news retrieved from multiple trusted sources at query time.

## Approach
LangGraph agentic flow with distinct nodes: verify user email (collect/store details if new) → display user interests → generate optimized search queries → retrieve real-time article links → extract most-relevant links → validate source authority (filter fake/low-quality) → deliver authenticated links. Optional advanced content: extract, summarize, and proofread article content.
- LLM: **GPT-4o-mini** configured two ways — `llm_high` (temperature 0.7) for creative steps and `llm_low` (temperature 0) for deterministic steps. Gradio UI for deployment to members and new users.

## Results
- A deployable agent that returns verified, interest-matched news links (and optional summaries). `[verify]` No quantitative retrieval/credibility metric fixed in the extracted cells.

## Business read
Generic feeds overload users; a credibility-checking agent that multi-threads query → retrieve → validate turns news discovery into a trustworthy, personalized service — the differentiator for an aggregator.

---

## Skills demonstrated (grounded)

- **AI Agents & ReAct** — LLMs used as reasoning engines that select and call tools to achieve a goal; ReAct formalizes this as an interleaved thought → action → observation loop.
- **LangGraph** — A library for building LLM applications as explicit graphs of nodes and edges over shared state, with conditional routing and tool nodes — making agent control flow debuggable.
- **Retrieval-Augmented Generation (RAG)** — Grounding an LLM's answers in retrieved documents — chunk and embed a corpus into a vector store, retrieve the most relevant chunks for a query, and generate an answer conditioned on them.

---

## Repository contents
- `notebook/` — the original project notebook and data: `MLS12_News_Discovery_Agent_Mentors_Final_Version.ipynb`
- `outputs/` — **add your real run outputs here** (figures, metrics, sample results, exported HTML).

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Provide required API keys via environment variables / secrets (never hardcode).
3. Run cells top to bottom; save outputs into `outputs/`.

> Note: API keys and any PII have been removed from the source. Replace placeholders before running.
