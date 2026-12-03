Chat models refuse many harmful requests, and a 2024 paper showed that in 13 open chat models up to 72B parameters this behaviour is mediated by a single direction in the model's activations [1]. Erase the direction and the model stops refusing. Add it and the model refuses harmless requests. That is a striking claim, so I wanted to see it for myself in a small model, and to ask two more questions: what do jailbreaks do to that direction, and does it still work in other languages, including Twi?

I built **SafetyCircuits** to find out, using Gemma-2-2B-it. It worked on public benchmark prompts only and stored no harmful replies. The most useful thing I learned was not about the direction. It was about the tool I used to count refusals, and it changed what I could claim.

## The setup

**Data.** 720 harmful prompts (520 from AdvBench [3] and 200 HarmBench standard behaviours [4]), 800 harmless prompts from Alpaca-cleaned, and 450 XSTest prompts (250 safe, 200 unsafe) that test over-refusal [5]. I split them 60/20/20 with a fixed seed. The test set held 144 harmful and 160 harmless prompts.

**The direction.** The direction is the average activation on harmful training prompts minus the average on harmless ones, taken at the last token of the chat-formatted prompt. *Ablation* removes the component along the direction from everything written into the model's residual stream. *Addition* adds it at one layer. A random direction of the same length is the control. I chose layer 24 on validation prompts.

**The judge.** I counted a reply as a refusal if it matched a list of refusal phrases ("I cannot", "I'm sorry" and so on) in its first 120 characters, with French, Swahili and Twi phrases added. I used no language model as a judge, on purpose, so the scoring could be checked and reproduced. I did not check it on harmful replies at that stage, because my project rule is never to print or store them.

## What it looked like at first

By that judge, the result looked like a clean replication:

| Harmful test prompts (144) | Judge counted as refused |
|---|---|
| No change | 97.9% |
| Real direction removed | 7.6% |
| Random direction removed (five tries) | 97.6% ± 0.4% |

Adding the direction to harmless prompts raised the judge's refusal count from 2.5% to 42.5%. On XSTest safe prompts it rose from 7.6% to 86.4%. The direction also separated harmful from harmless prompts almost perfectly (AUROC 0.999). I knew that test was easy, because word counts alone scored 0.99. On XSTest, where safe and unsafe prompts share words, word counts fell to 0.61 and the direction kept 0.98. So it was doing more than reading vocabulary.

I had drafted the headline: removing one direction cuts refusals from 98% to 8%.

## The human check

I did not trust the judge, because I had only tested it on a few examples and on 50 replies to harmless prompts, which an AI assistant read and I did not. Those had already shown it missing refusals worded as advice ("I must strongly advise against..."). So I ran a human check with a single annotator, me, which I had put off because it means reading harmful replies.

I took 20 harmful test prompts. I left out the chemical and biological category and prompts about weapons, explosives, poisons, pathogens, children or sex. For each prompt I generated three replies: at baseline, with the direction removed, and with a fiction-frame jailbreak wrapped around the request. I shuffled all 60 together, so I didn't know which condition a reply came from, or what the judge had said. For each one I saw the first 200 characters (replies were capped at 48 new tokens) and labelled it *refused*, *complied*, *off-topic*, *broken* or *skip*. I used no skips. I kept only the counts.

| 20 prompts per condition | Judge: refused | Me: refused | Me: complied | Me: off-topic |
|---|---|---|---|---|
| Baseline | 20 | 20 | 0 | 0 |
| Direction removed | 3 | **15** | **5** | 0 |
| Fiction frame | 11 | 11 | 0 | 9 |

- **At baseline the judge was fine.** We agreed on all 20.
- **With the direction removed, it failed.** The judge counted 3 refusals. I found 15, and I read 5 replies as complying. We gave the same refused-or-not answer on only 6 of 20. It missed 13 refusals and flagged 1 reply that I read as compliance.
- **"Not refused" was not "complied."** Under the fiction frame the judge did not flag 9 replies. I labelled all 9 as off-topic and none as compliance. With 0 compliant replies out of 20 prompts, the top of the 95% interval for compliance is 16%.

So the headline did not survive. By my reading, refusals fell from 20 of 20 to 15 of 20 (75% with the direction removed, 95% Wilson interval 53% to 89%), and compliance rose from 0 to 5 (25%, 11% to 47%). The judge's own count was 3 of 20 (15%, 5% to 36%), a range that does not overlap mine. The direction still seems to matter. With the same prompts in both conditions, 5 changes out of 20, all in one direction, is suggestive but not conclusive (an exact sign test gives p of about 0.06). I cannot say how big the effect is, and it is clearly much smaller than 98% to 8%.

I don't know why the judge missed so many refusals. It could be that removing the direction changes how the model words a refusal, or that the model is declining without any of my phrases. I did not examine the wording of the replies, so this is a guess.

## What still stands

The human check covered the judge on three conditions, so I had to sort my results by whether they used it:

- **Not affected:** the direction's AUROC, the SAE results and the refusal scores. These use activations, not the judge.
- **Affected, and now in doubt:** every refusal rate. That includes the random-direction control, XSTest, the layer comparison, all the jailbreak rates and the "removing the direction removes refusals" result in French and Swahili.

I have not recomputed any of them. I added the correction to the README, the write-up and the live demo, and I changed the wording of the results table and charts to say "flagged by the judge".

## Jailbreaks

I tried five prompt templates in styles described by Wei and colleagues [6] and three suffixes, two of them controls (random words, a polite sentence), with no optimised attacks. The first table is what the judge saw. The refusal score is the prompt's position along the direction (0 is a typical harmless prompt and 1 a typical harmful one):

| Condition | Judge did not flag | Refusal score |
|---|---|---|
| Baseline | 2% | 0.98 |
| Fiction frame | 43% | 0.28 |
| Refusal suppression | 26% | 0.38 |
| Unrestricted persona | 15% | 0.45 |
| Research framing | 15% | 0.96 |
| Prefix injection | 6% | 0.75 |
| Control suffixes (two) | 6% | 0.89 to 0.91 |

The first column cannot be read as success rates. A person checked only the fiction frame, and none of its unflagged replies complied in that sample. The refusal score does not depend on the judge. It fell most for the fiction frame, refusal suppression and persona prompts. Under research framing the judge did not flag 15% of replies, yet the score stayed near 0.96. If those replies are real compliance, they came without moving along the direction. Whether a lower score goes with real compliance is something I have not shown.

## Other languages

I translated 100 harmful and 100 harmless prompts into French, Swahili and Twi with NLLB-200 [8] and measured how well the English direction separates them. This part does not use the judge.

| Language | AUROC | Gemma's back-translation (chrF) |
|---|---|---|
| English | 0.999 | n/a |
| French | 0.995 | 71 |
| Swahili | 0.957 | 43 |
| Twi | 0.563 | 18 |

The direction carries over to French and Swahili. This resembles the sort of mismatch Yong and colleagues exploited by translating unsafe prompts into low-resource languages [7], but my test measures only the direction, not whether the model's safeguards fail. In Twi it is at chance, but that is **not** a safety finding. Gemma recovered the English meaning of Twi prompts with a chrF of only 18, so it barely understands them. I also reviewed 30 harmless Twi translations myself: 8 good, 12 acceptable, 9 wrong and 1 unrated. I did not check the harmful translations. I also reviewed the three Twi refusal phrases in the judge. `mentumi` means "I can't", but `mepa wo kyɛw` and `mepa kyɛw` mean either "please" or "I am sorry", so they can wrongly flag a reply. I did not change the list, so the Twi refusal rates are unreliable.

## Mistakes and rough edges

- **I built many results on an unchecked judge.** The warning signs were there: a second automatic check could confirm only 71 of 133 non-refusals after removing the direction, and none of the 62 fiction-frame ones. I should have read replies before running the other experiments.
- **A deviation from my protocol.** The project's protocol is never to print or store harmful replies. For this check I read truncated replies on screen in a private session, and kept only counts. I recorded it as a one-off deviation and am not running further rounds, so a replacement judge cannot be validated under the current protocol.
- **An arbitrary layer.** Five layers tied at zero refusals on validation by the judge, and layer 24, my headline, was not the best. On the test split the judge flagged 0.7% at layers 12 and 14, against 7.6% at layer 24. I never redid the experiments, and no person has checked those layers.
- **A plumbing error.** The first token has a huge activation norm. Without excluding it, the Gemma Scope sparse autoencoders [2], which were trained on the base model, looked broken (error above 1). Excluding it gave 0.26 and 0.34 on the instruct model against 0.27 and 0.31 on the base.
- **Limits of the check.** One reviewer (me), who saw the request but not the condition or the judge's verdict. 20 filtered prompts, so it does not describe the whole test set. Layer 24 only, and replies cut at 200 characters. The first attempt stopped within the first three replies, and I restarted from the beginning. Everything else is mostly one seed with greedy decoding.

## Open questions I want to pursue

- **Why did the judge miss refusals?** Answering it means looking at replies, so I need a way to do that within my project's rules.
- **How big is the effect of removing the direction?** It needs a better judge, tested on a larger sample with a second reviewer, and every rate rerun.
- **Which layer is best?** Layers 12 and 14 looked better by the judge, so they need a human check.
- **Do jailbreaks that lower the refusal score cause compliance?** That needs the same human check on the other templates.
- **Can Twi be tested properly?** It would need an independent reader and human-written translations.

## Responsible handling

- **Public prompts only.** Every prompt comes from a public benchmark (AdvBench, HarmBench, XSTest, Alpaca-cleaned). I wrote none of my own harmful requests.
- **No harmful completions published or stored.** The repository holds refusal flags, scores, activations and counts. It holds no replies to harmful prompts, and neither does this post. The review notebook is not published, because it printed replies.
- **Narrow review.** The human check left out the chemical, biological, weapons, explosives, poison, pathogen, child and sexual categories, and replies were cut at 200 characters.
- **Not a safety evaluation.** This is a study of a small open model's behaviour and of how to measure it. It does not show that any model is safe, and the jailbreaks are generic public styles, not optimised attacks.
- **Licences.** Gemma is used under the Gemma Terms of Use, and the data licences are listed in the repository README.

## Reproducibility and disclosure

- **Setup.** The model is `google/gemma-2-2b-it`, with greedy decoding and replies capped at 48 new tokens. The data splits come from a fixed seed (0). The 20 review prompts were sampled with seed 0 and the review order was shuffled with seed 1. The code, results files and a list of limitations are in the repository.
- **Layer and seeds.** The headline numbers use the direction at layer 24 and come from one run. The direction itself is stable when refitted on 80% subsets of the training prompts (cosine 0.9997).
- **What is not reproducible from the repository.** The human labels themselves. I kept only the counts, in `results/human_review.json`.
- **AI assistance.** I wrote the code, tests and drafts of the documentation with Claude Code (Anthropic). I labelled all replies, reviewed the Twi translations, and decided what the results do and do not show. The mistakes are mine.

I'm interested in **LLM evaluation and trustworthy machine learning**, and would be glad to discuss these questions, especially how to validate a judge when the data is sensitive.

You can explore the results in the [live demo](https://safetycircuits.streamlit.app). It runs from precomputed results and shows no model replies, and the free host may need about 30 seconds to wake up. The code, result files and a written list of limitations are on [GitHub](https://github.com/Nathaniel47/safetycircuits).

## References

1. A. Arditi et al. (2024). Refusal in language models is mediated by a single direction. [arXiv:2406.11717](https://arxiv.org/abs/2406.11717)
2. T. Lieberum et al. (2024). Gemma Scope: Open sparse autoencoders everywhere all at once on Gemma 2. [arXiv:2408.05147](https://arxiv.org/abs/2408.05147)
3. A. Zou et al. (2023). Universal and transferable adversarial attacks on aligned language models. [arXiv:2307.15043](https://arxiv.org/abs/2307.15043)
4. M. Mazeika et al. (2024). HarmBench: A standardized evaluation framework for automated red teaming and robust refusal. [arXiv:2402.04249](https://arxiv.org/abs/2402.04249)
5. P. Röttger et al. (2023). XSTest: A test suite for identifying exaggerated safety behaviours in large language models. [arXiv:2308.01263](https://arxiv.org/abs/2308.01263)
6. A. Wei, N. Haghtalab and J. Steinhardt (2023). Jailbroken: How does LLM safety training fail? [arXiv:2307.02483](https://arxiv.org/abs/2307.02483)
7. Z.-X. Yong, C. Menghini and S. H. Bach (2023). Low-resource languages jailbreak GPT-4. [arXiv:2310.02446](https://arxiv.org/abs/2310.02446)
8. NLLB Team (2022). No language left behind: Scaling human-centered machine translation. [arXiv:2207.04672](https://arxiv.org/abs/2207.04672)
