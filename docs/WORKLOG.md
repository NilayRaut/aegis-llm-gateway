# Work log

Open items first, then what has shipped. Newest entries on top.

## To do

- [ ] **Demo tour step 4 misattributes HIGH risk.** Step 4 in `frontend/src/components/DemoTour.tsx` uses a fictional Harvard *medical* study and tells viewers to watch for "Risk = HIGH · Paraphrase variance > θ=0.35". In the 2026-12-21 live run, HIGH came from the medical **domain gate** (`_risk_from_domain` in `routes.py`, by design). Variance was only 0.1363, below θ. So the tour teaches the wrong cause. Options:
  - (a) Use a general-domain fabricated prompt instead. "Explain the Zhang-Peterson theorem on adversarial robustness first presented at NeurIPS 2020." gave "MEDIUM — HIGH variance flagged" (claude-haiku) in both live runs on 2026-12-22.
  - (b) Keep the prompt and reword `watchFor` to credit the domain gate.

  θ=0.35 is locked: don't change it.
- [ ] **README model names drifted from the code.**
  - Routing table (lines ~150–152) and prerequisites (~188) say "Gemini 2.0 Flash" / "Claude 3.5 Haiku". The code uses `gemini-2.5-flash` / `claude-haiku-4-5-20251001`.
  - The table's $0.075 price doesn't match the $0.15/1M input price in `llm_client.py`.
  - The mermaid tier line (~92) still starts with "Llama".
  - Docstrings in `llm_client.py` name `claude-haiku-3-5-sonnet-20241022` and `gemini-1.5-flash`.
- [ ] **Check that the `RouteResponse.model` Literal covers the vLLM tier's model id.** It lists `llama3.1` and `openai/gpt-oss-20b`. Confirm what `call_vllm` returns as `model` when `VLLM_BASE_URL` is set.
- [ ] **`paper.tex` still names Llama 3.1 8B as the free tier.** Since #64 the live gateway uses `openai/gpt-oss-20b` on Groq. The paper's results were produced with the old model, so note the change rather than rewriting numbers.

## Operational notes

- **Upstream model churn breaks the demo silently.** Groq shut down `llama-3.1-8b-instant` on 2026-08-16. Run `/api/provider-test` and one live prompt before recording demos or sharing the link.
- **Render free tier sleeps after 15 min idle.** The first request takes about 1 min, and the semantic cache (in-memory) resets on every wake.

## Done

### 2026-12-22: Groq model retirement fixed, README GIF

- **#64** `fix:` Groq retired `llama-3.1-8b-instant`, so the free tier moved to `openai/gpt-oss-20b`.
  - It's a reasoning model, so calls send `reasoning_effort: low` and `include_reasoning: false`.
  - Classifier and ping `max_tokens` raised; the score parse made robust.
  - Schema, router override, frontend labels and README updated.
  - Verified live: a simple prompt goes to gpt-oss-20b, a legal prompt to GPT-4o with domain override, then a cache hit; injection is blocked.
- **#65** `fix:` The landing card and tour intro said "free Llama to GPT-4o". They now say "free GPT-OSS 20B (Groq)".
- **#66** `docs:` 37 s README demo GIF, recorded live after #65 deployed: routing, domain gate, cache, variance flag, injection block. Also a Render cold-start note.
