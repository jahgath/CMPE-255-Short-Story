# Video script (about 2.5 minutes, around 380 words)

Read this while the PDF slides are on screen. The slide numbers in brackets match `ppt/Acoda_Short_Story.pdf`. The rubric asks for a 10–15 minute final video, so this is the short version. Expand each slide for the full recording.

**[Slide 1]**
Hi, I'm [YOUR NAME], and this is my CMPE 255 short story. The paper is *Acoda: Adversarial Code Obfuscation for Defending against LLM-based Analysis*, from Huazhong University of Science and Technology, 2026.

**[Slide 2]**
Here's the problem. Large language models have become good at reading code, which also means they can explain or reverse-engineer code a company wants to keep private. Old-school obfuscation was built to confuse humans. This paper asks: can we confuse the LLM instead, without changing what the program does?

**[Slide 3]**
The authors found two weak spots. First, safety alignment: if code contains something that looks dangerous, like fake unreachable insecure code or a warning comment, models sometimes refuse to help. Second, special tokens: stray stop tokens can cut off a model's answer or throw it off.

**[Slide 4]**
From that they build eight obfuscation tricks in three groups: ones that push the model to refuse, ones that mislead its reasoning, and one that disrupts its output.

**[Slide 5]**
The data-mining part is how they combine the tricks. They use a genetic algorithm. Start with each trick alone, ask three code LLMs to clean up the code, score how badly they fail, keep the top fifteen percent, and add another trick to the winners. Two rounds, so each final sample has three tricks.

**[Slides 6–7]**
They test on one hundred Python programs. Against two of the three models, the genetic algorithm beats random choice: about ninety-five percent attack success on DeepSeek-Coder and ninety-eight on CodeLlama. But on CodeGemma it gets worse, dropping from sixty-two to fifty percent.

**[Slides 8–9]**
It also transfers to unseen models, roughly sixty to seventy percent on some, and larger models resist more. The overhead is small: runtime and memory stay about the same, though the code becomes twice as long.

**[Slide 10]**
My take. The results on the main table use the same models the algorithm was optimized on, so they aren't a fair held-out test. There are no variance numbers, and a couple of details in the paper don't add up. And it's an arms race: a model fine-tuned to ignore these tricks could undo them.

**[Slide 11]**
Still, it's a neat example of evolutionary search with a fitness function, applied to a brand-new problem. Thanks for watching.

---
Tip: record once, then add your own opinions in slide 10. The graders want your own two cents.
