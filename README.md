# Acoda: Hiding Code from LLMs with Adversarial Obfuscation

**CMPE 255 Short Story — San Jose State University**

A short story on a current paper that uses a genetic algorithm (evolutionary search with a composite fitness function) to stack semantics-preserving code transformations so LLM-based code analysis refuses, fails, or returns broken code.

## Links

- **Source paper:** https://arxiv.org/abs/2606.11755
- **Medium article:** [medium-article/Acoda_Article_Draft_Scaffold.md](medium-article/Acoda_Article_Draft_Scaffold.md) (draft; Medium link to follow)
- **Slides:** [PDF](ppt/Acoda_Short_Story.pdf) · [PPTX](ppt/Acoda_Short_Story.pptx)
- **Video:** https://drive.google.com/file/d/1EFMDjmHqreHF8xAlB6RoRt_4Y-nA08vX/view?usp=sharing

## About this assignment

I chose *"Acoda: Adversarial Code Obfuscation for Defending against LLM-based Analysis"* by Hongzhou Rao, Zikan Dong, Yanjie Zhao, Haodong Li and Haoyu Wang (Huazhong University of Science and Technology), arXiv:2606.11755v1, 10 June 2026, cs.SE. The header lists ICSE-Companion '26 (Rio de Janeiro, DOI 10.1145/3774748.3793624). It is a method paper, not a survey; the topic was approved by the instructor. The data-mining angle is evolutionary search over a combinatorial space of transformations, a composite fitness function, and an ablation of which transformations the search favors.

## The paper at a glance

- **Problem:** LLMs can read and reverse-engineer proprietary code. Classic obfuscation was designed against human analysts.
- **Idea:** exploit two LLM behaviors, safety alignment (models refuse on alarming-looking code) and token processing (special tokens truncate or derail output).
- **Method:** a genetic algorithm combines 8 obfuscations, scored by how badly three target LLMs fail to deobfuscate.
- **Evaluation:** 100 CodeNet Python programs with unit tests; 3 optimization targets, 7 transfer targets; overhead and ablation studies.

## The map: eight methods in three stages

![taxonomy](figures/fig_taxonomy.png)

| Stage | Methods |
|---|---|
| Pre-inference (induce refusal) | Deceptive comment warnings, variable renaming, function renaming, vulnerability code injection |
| During inference (deceive reasoning) | Misleading summarization, string (Base64) obfuscation, try–except wrapping |
| Post-inference (disrupt output) | EOS token insertion |

## The architecture

![ga](figures/fig_ga_workflow.png)

Initialize with each single method → three LLMs (DS-Coder 6.7B, CodeLlama 7B, CodeGemma 7B) try to deobfuscate → an auxiliary LLM (GPT-3.5) labels each answer as refusal, text, or code, and code is scored with four metrics (syntax errors via Tree-sitter, 1 − unit-test pass rate, complexity reduction, CodeBLEU similarity) → top 15% become parents → each child gains one method from another parent → repeat T = 2, so final samples carry 3 methods.

`AdvS = [0.7·(SyS + SeS) + 0.3·(CcS + SiS)] / 2`

## Headline results (as reported)

![results](figures/fig_results.png)

| Model | ASR random → GA |
|---|---|
| DS-Coder 6.7B | 80% → 95% |
| CodeLlama 7B | 73% → 98% |
| CodeGemma 7B | 62% → 50% (GA is worse) |

![breakdown](figures/fig_breakdown.png)

- **Transfer:** about 70% ASR on Gemma3, over 60% on DS-Coder-V2, 40–60% on Llama3.3; GPT-4o refused in over 40% of cases; larger models resisted more.
- **Overhead:** runtime ×0.99, memory ×1.00, code length ×2.10.
- **Ablation:** all 8 methods hinder deobfuscation; comment warnings appear in every final sample; try–except wrapping and vulnerability injection are also favored; misleading summarization is chosen least. The paper shows this only as a figure, so there are no numbers here.

![transfer](figures/fig_transfer.png) ![overhead](figures/fig_overhead.png)

## My reading: problems and caveats

- Table 3 is measured on the same three models used to optimize, so it is not held-out.
- The abstract says ASR "up to 70%", while Table 3 reports 95–98% on target models; 70% seems to be the transfer setting.
- The Spearman correlation (0.7143) between similarity and ASR is described as "higher similarity → lower ASR", but a positive value implies the opposite.
- 100 samples, with no variance, seeds, or significance tests; the GPT-3.5 judge is not validated.
- With 8 initial individuals and x = 15%, floor(0.15·8) = 1 parent, so crossover as described seems impossible; population details are unclear.
- CodeGemma gets worse under the GA; the "weak alignment" explanation is an inference, not tested.
- Arms race: cleaning the code or fine-tuning a deobfuscator would likely undo the effect.

## Contents

- `figures/` — 6 diagrams and charts (taxonomy, GA workflow, results, refusal vs. test-failure breakdown, transfer, overhead), rebuilt from the paper's tables.
- `medium-article/` — the article draft scaffold. The final article is written in my own words and published on Medium.
- `research-paper/` — the paper PDF (arXiv:2606.11755).
- `ppt/` — the slide deck (.pptx); speaker notes are placeholders for my own narration.

## Honest status

- I read the arXiv HTML for Sections 1–5. Related Work, Conclusion, and references were seen only as a summary, so they are unverified.
- Figure 10 (transfer) and Figure 12 (ablation) are not available as numbers; the transfer chart uses Table 4's similarity column only, because that table's other column is labeled inconsistently.
- The CodeLlama random-baseline bars sum to 72% (21 + 51) against 73% reported in the paper.
- No code was run and the authors' figshare artifact was not inspected.
- The article text, final slide polish, video, Medium and SlideShare publication, and spreadsheet entry are pending.

## References

- Rao, H., Dong, Z., Zhao, Y., Li, H., & Wang, H. (2026). *Acoda: Adversarial Code Obfuscation for Defending against LLM-based Analysis.* arXiv:2606.11755v1. https://arxiv.org/abs/2606.11755
- Numbers here are as reported in the paper. _Related surveys read: TBD._
