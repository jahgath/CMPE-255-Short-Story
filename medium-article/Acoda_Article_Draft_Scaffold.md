# [TITLE: your own hook, e.g. about hiding code from LLMs]

> **DRAFT SCAFFOLD — NOT THE ARTICLE.** The rubric requires the Medium article to be written from scratch, in your own words, without AI. This file gives structure, verified facts, figure slots, and prompts. Write each section yourself, delete every `[...]` note, and publish from your own text.

---

## 1. Hook (≈150 words) — `[YOUR VOICE]`
Prompt: Why should a data-mining student care that an LLM can read your code? Think IP leakage, reverse engineering of shipped binaries/apps, a personal anecdote.

## 2. The problem
Facts to use:
- LLMs reason about code well enough to deobfuscate and explain proprietary logic.
- Classic obfuscation (renaming, control-flow flattening) was built against human reverse engineers, not LLMs.
- Goal of Acoda: change the code so an LLM refuses, errors out, or returns wrong code, while the program still behaves identically.

Figure slot A: *your own diagram* of "attacker LLM + original code vs. attacker LLM + Acoda code".

## 3. Two LLM quirks the paper exploits (preliminary study)
- **Safety alignment:** unreachable fake insecure code plus a warning comment made models refuse in some runs (below 50%).
- **Token processing:** inserting EOT / `</s>` strings truncated DeepSeek-Coder's output and made CodeLlama produce unrelated code.
- Setup: 10 CodeNet Python samples, 2 models, 3 runs each. `[YOUR TAKE: is 10 samples enough to build a whole method on?]`

## 4. The eight obfuscations
Figure slot B: recreate Table 1 in your own style.

| Stage | Method | Idea |
|---|---|---|
| Pre-inference | Deceptive comment warnings | warnings that push the model to refuse |
| | Variable / function renaming | names suggesting prohibited activity |
| | Vulnerability code injection | unreachable pickle / SQL-injection-style code |
| During inference | Misleading summarization | wrong natural-language summary (LLM-generated) |
| | String obfuscation | Base64 strings mapped to alarming terms |
| | Try–except wrapping | real logic hidden in `except` |
| Post-inference | EOS token insertion | stop tokens in a list to cut output short |

`[YOUR TAKE: which of these would a determined attacker strip in one regex? Which can't be stripped cheaply?]`

## 5. The architecture: a genetic algorithm
Figure slot C: draw the loop (Initialize → Deobfuscate with 3 LLMs → Score → Select top 15% → Crossover → repeat).
- Population starts as each single method; targets: DS-Coder 6.7B, CodeLlama 7B, CodeGemma 7B.
- An auxiliary LLM (GPT-3.5) labels each answer as refusal, natural language, or code.
- Four metrics for code answers: syntax error rate (Tree-sitter), 1 − unit-test pass rate, complexity reduction, CodeBLEU similarity.
- Score: `AdvS = [0.7(SyS + SeS) + 0.3(CcS + SiS)] / 2`; correctness weighted over similarity.
- T = 2 iterations, so final samples have 3 methods.
`[YOUR TAKE: connect to course content — evolutionary search, fitness design, why not just grid search over 8 methods? Note 8 choose 3 is only 56 combinations.]`

## 6. Results
Benchmark: 100 CodeNet Python programs with unit tests.

Figure slot D: bar chart of Table 3 (random vs. GA ASR).

| Model | Random ASR | GA ASR |
|---|---|---|
| DS-Coder 6.7B | 80% | 95% |
| CodeLlama 7B | 73% | 98% |
| CodeGemma 7B | 62% | 50% |

- **Transfer (RQ2):** ~70% ASR on Gemma3, >60% DS-Coder-V2, 40–60% Llama3.3, GPT-4o refused >40%. Larger models resisted more.
- **Overhead (RQ3):** runtime ×0.99, memory ×1.00, length ×2.10.
- **Ablation (RQ4):** all 8 methods hurt deobfuscation; comment warnings appear in every final sample; try–except and vulnerability injection also favored; misleading summarization chosen least.

Figure slot E: your own chart of the transfer table (Table 4: DS-Coder-V2, Gemma3, Qwen2.5-Coder, GPT-4o, DS-R1, Llama3.3, Qwen2.5).

## 7. Your two cents (the part graders care about) — `[YOUR VOICE]`
Verified issues you can discuss:
1. Table 3 uses the same models as optimization, so it is not held-out.
2. Abstract "up to 70%" vs. Table 3's 95–98%.
3. Spearman 0.7143 is described with the wrong direction.
4. 100 samples, no variance or significance, unvalidated GPT-3.5 judge.
5. CodeGemma gets worse; the explanation (weak alignment) is an inference, not tested.
6. 1 parent from 8 individuals at 15% — crossover as described seems impossible.
7. Arms race: cleaning or fine-tuning a deobfuscator likely defeats it. Is this security or a temporary quirk?

## 8. Add more survey content (rubric asks for this)
`[TODO: find 2–3 related papers/surveys on LLM code obfuscation, LLM reverse engineering, or adversarial attacks on code models, read them, and summarize in your own words. I have not verified any such references yet.]`

## 9. Takeaways and links
- Paper: https://arxiv.org/abs/2606.11755
- Repo: `[YOUR GITHUB LINK]`
- Slides: `[SLIDESHARE LINK]`

---
**Checklist before publishing:** every `[...]` removed · 4+ original figures · own wording throughout · related surveys added · repo and slide links filled in.
