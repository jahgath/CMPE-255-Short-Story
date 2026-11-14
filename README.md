# Acoda: Adversarial Code Obfuscation against LLM-based Analysis — CMPE 255 Short Story

SJSU CMPE 255 (Data Mining) short-story assignment: one paper, turned into a Medium article, a slide deck, and a 10–15 minute video.

## The paper

| | |
|---|---|
| **Title** | Acoda: Adversarial Code Obfuscation for Defending against LLM-based Analysis |
| **Authors** | Hongzhou Rao, Zikan Dong, Yanjie Zhao, Haodong Li, Haoyu Wang (Huazhong University of Science and Technology) |
| **arXiv** | [2606.11755](https://arxiv.org/abs/2606.11755) (cs.SE, submitted 10 Jun 2026) |
| **Venue** | Header lists ICSE-Companion '26 (Rio de Janeiro), DOI 10.1145/3774748.3793624 |
| **Topic approved by instructor** | Yes (per spreadsheet) |

**Gist:** LLMs can read and reverse-engineer proprietary code. Acoda uses a genetic algorithm to stack 8 semantics-preserving obfuscations (comment warnings, renaming, unreachable "vulnerable" code, misleading summaries, string encoding, try/except wrapping, EOS-token insertion) so that LLMs refuse, fail, or produce broken output when asked to deobfuscate. Evaluated on 100 CodeNet Python programs, 3 optimization targets, 7 transfer targets.

**Data-mining angle:** evolutionary search over a combinatorial feature/transform space, a composite fitness function (syntax, semantic, complexity, similarity scores), and an empirical ablation of which transformations the search selects.

## Deliverables

| Item | Status | Link |
|---|---|---|
| Medium article | Draft scaffold in repo; to be written in my own words and published | [medium_acoda_obfuscation.md](medium_acoda_obfuscation.md) · Medium link: _TBD_ |
| Slide deck (SlideShare) | Pending | _TBD_ |
| Video (10–15 min, slides) | Pending; will be uploaded to this repo | _TBD_ |
| Spreadsheet entry | Pending | _TBD_ |

## Repo layout

```
README.md
medium_acoda_obfuscation.md   article draft scaffold
slides/                       deck (PDF/PPTX)            [pending]
video/                        recording                  [pending]
figures/                      original diagrams and charts [pending]
```

## Paper at a glance

**Taxonomy (by inference stage)**

| Stage | Methods |
|---|---|
| Pre-inference (induce refusal) | Deceptive comment warnings, variable renaming, function renaming, vulnerability code injection |
| During-inference (deceive reasoning) | Misleading summarization, string (Base64) obfuscation, try–except wrapping |
| Post-inference (disrupt output) | EOS token insertion |

**Search:** initialize with each single method → deobfuscate with 3 LLMs (DS-Coder 6.7B, CodeLlama 7B, CodeGemma 7B) → score with an auxiliary LLM (refusal / text / code) + 4 metrics → keep top 15% → add one method from another parent → repeat (T = 2, so final samples carry 3 methods).

**Score:** AdvS = [0.7·(SyS + SeS) + 0.3·(CcS + SiS)] / 2

**Headline results (as reported)**

| Model | ASR, random → GA |
|---|---|
| DS-Coder 6.7B | 80% → 95% |
| CodeLlama 7B | 73% → 98% |
| CodeGemma 7B | 62% → 50% (GA is worse) |

Overhead: runtime ×0.99, memory ×1.00, code length ×2.10. Transfer: roughly 70% ASR on Gemma3, >60% on DS-Coder-V2, 40–60% on Llama3.3; GPT-4o refused in >40% of cases.

## Critical notes (my own reading)

- Table 3 is measured on the same three models used for optimization, so it is not a held-out result.
- Abstract says ASR "up to 70%" but Table 3 reports 95–98% on the target models; the 70% appears to be the transfer setting.
- Reported Spearman correlation (0.7143) between similarity and ASR is described as "higher similarity → lower ASR", but a positive coefficient implies the opposite.
- 100 samples, no variance, seeds, or significance tests; the GPT-3.5 response classifier is not validated.
- With 8 initial individuals and x = 15%, floor(0.15·8) = 1 parent, so crossover seems impossible as described; population details are unclear.
- Effect depends on safety alignment; weakly aligned models (CodeGemma) resist, and cleaning or deobfuscation fine-tuning could undo it.

## Honest status

- I read the arXiv HTML for Sections 1–5; Related Work, Conclusion, and references were only available as a summary, so I have not verified them.
- Figures 8–12 captions were not read verbatim; values from Figure 10 (transfer) and Figure 12 (ablation) are not available as numbers.
- No code was run; the authors' artifact (figshare) has not been inspected.
- Article, slides, video, and publication are pending.
