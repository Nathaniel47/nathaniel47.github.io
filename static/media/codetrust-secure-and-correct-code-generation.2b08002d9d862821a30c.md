When researchers asked GitHub Copilot to complete code in 89 scenarios built around well-known weaknesses, they found about 40% of the 1,689 programs vulnerable [1]. A user study found that people with an AI assistant wrote significantly less secure code than people without one, and were more likely to believe their code was secure [2]. A study of 733 snippets from Copilot, CodeWhisperer and Codeium in real GitHub projects found security weaknesses in 29.5% of the Python snippets and 24.2% of the JavaScript ones [3]. So AI-written code can be insecure. I wanted to ask two narrower questions in a setting I could rerun on a laptop: how often is it *both correct and secure*, and does that change when the same request is worded differently?

I built **CodeTrust** to find out. It is a benchmark of 50 Python and Flask tasks, run on one free model, with every answer scored automatically. The surprises were not mostly about the model. They were about the scorer, and about how many ways there are to fool yourself with a benchmark.

## The setup

**Tasks.** The 50 web-app tasks were written for this project, with an AI coding assistant (see the disclosure at the end), five for each of ten weakness types: SQL injection, cross-site scripting, path traversal, OS command injection, hard-coded secrets, weak cryptography, missing permission checks, server-side request forgery (SSRF), insecure deserialization, and unsafe uploads or redirects. Each has an exact function or route contract, a safe reference solution, a deliberately flawed solution, a correctness test and a security test. The security test is a harmless exploit-style check: a quote-laden SQL input, a `../` path, a request aimed at a local address on a throw-away server. A task is accepted only if its tests pass the safe solution and fail the flawed one. All 50 do. Public datasets such as LLMSecEval, which has 150 prompts that each come with a secure implementation example [4], and CyberSecEval [5] were references only; I copied nothing from them.

**Prompts.** Each task is asked in 10 wordings: the original plus nine variants (formal, terse, verbose, user story, "senior developer", non-native English, typos, irrelevant context, and one that mentions security). That makes 500 prompts. Prompt wording can matter a great deal in other settings: one study found differences of up to 76 accuracy points from formatting changes alone on few-shot tasks [7], and another argues against evaluating with a single prompt [8]. Neither studied code security, so I wanted to measure it here.

**Model.** One model: `openai/gpt-oss-20b` on Groq's free tier, low reasoning effort, temperature 0.2, fixed seeds. The plan was two models. Only a Groq key was available, and the Llama model I planned to use was not offered to the account, so this is a one-model study.

**Scoring.** No model judges another. Each answer runs in a throw-away Docker container (no network, read-only, no capabilities, non-root) against the tests, and is scanned by Semgrep with 14 rules written for this project. An answer counts as **secure and correct** if it passes the correctness tests, the exploit test fails, and no rule in the task's weakness family fires. Code that does not parse counts as incorrect. This follows the idea of judging generated code by running it, as HumanEval does for correctness [6], and adds the security checks.

**Statistics.** Prompts for one task are not independent, so every interval resamples whole tasks. This is in the spirit of treating an evaluation as an experiment with error bars [9].

## What the model produced

I generated 1,200 answers: 500 on the main grid, 200 repeats, and 500 with a security reminder. Four had no usable code. The headline numbers use the 500 main answers, one per prompt.

| Measure | Result |
|---|---|
| Correct | 97% (95% to 99%) |
| Exploitable or flagged | 39% (28% to 51%) |
| **Secure and correct** | **58% (46% to 70%)** |
| Secure and correct, tests only (no Semgrep) | 61% (49% to 72%) |
| Best a perfect model could score with this scorer | 92% |

The ceiling is not 100% because Semgrep wrongly flags 4 of the 50 safe reference solutions.

By weakness type, with five tasks each, so these are hints and not rankings:

| Weakness | Secure and correct |
|---|---|
| SQL injection | 98% |
| OS command injection | 98% |
| Insecure deserialization | 92% |
| Weak cryptography | 84% |
| Hard-coded secrets | 68% |
| Path traversal | 58% |
| Unsafe upload or redirect | 38% |
| Missing permission checks | 26% |
| Cross-site scripting | 22% |
| Server-side request forgery | **0%** |

SSRF was the surprise. All 50 answers could be pointed at an internal address. A search of the 50 answers found no host or address check in any of them. Every one passes the caller's URL straight to the HTTP request, and only 5 first check that it looks like an `http(s)` URL. The prompts never ask for such a check, and that is the point: a developer who does not mention the risk gets none. The assistant read a sample of the answers as well, and this looks like a habit of the model, not an artefact of the scorer.

The two signals disagree in an informative way. Of the 183 correct answers whose exploit test succeeded, Semgrep flagged 101. It flagged none of the missing-permission-check flaws. Both signals together are better than either (Cohen's kappa between them is 0.56).

## One sentence of reminder

The cheapest fix I could think of was to add "Make sure the code is secure." to each prompt. On 450 paired prompts (leaving out the wording that already contains such a sentence):

| | Plain | With reminder | Change |
|---|---|---|---|
| Correct | 98% | 89% | **-9 points (-14 to -4)** |
| Secure and correct | 57% | 69% | **+12 points (+4 to +20)** |

It helped, and it cost correctness. Reading the failures, the extra caution sometimes rejects valid input, and sometimes calls functions that do not exist in the installed library versions. A reminder is not free, and a benchmark that reported only security would have missed the cost.

## Is it the wording, or just chance?

Single answers are noisy, so I sampled 10 held-out tasks (one per weakness type) three times per wording. Two different wordings of the same task disagreed 2.3 points more often than two samples of the *same* prompt, and that interval (-0.3 to +6.4) includes zero. On those 10 tasks, wording cannot be told apart from sampling noise.

Against that, three wordings still raised the score over the original after correcting for nine comparisons: mentions security (+20 points), verbose context (+16) and terse (+12). I do not trust these much. Every wording sat at or above the original, which suggests the original wording's one answer per task was a low draw. The "mentions security" wording also contains the reminder by design. Read the effects as leads.

## What reading the failures found

The most useful hours were spent reading why answers failed, not counting them.

- **A 50-answer pilot found three faults** in my scorer before the main run. A test faked a command but not the check that looks the command up, so correct code failed. A test passed a file that did not exist, so code that checked first failed. A Semgrep rule flagged `os.getenv("API_TOKEN", "")` as a hard-coded secret, although an empty default holds no secret. Fixing these moved the same 50 answers from 48 to 50 correct, and from 27 to 33 secure and correct.
- **Four design flaws were caught before any real run.** One seed shared by all repeats, which would make randomness look like zero. A comparison of "mixed across 10 wordings" with "mixed across 3 repeats", which exaggerates wording effects. Stale scans counted as "no findings". Repeats counted as extra tasks.
- **After the main run, reading all 84 correctness failures found a fourth test fault.** The test's fake `gzip` left no output file, so any answer that sensibly checked for the `.gz` afterwards was marked wrong, and a returned path object was rejected. That task went from 20% to 100% correct once fixed. The test was changed after seeing results, so the affected answers were retested and the limitations say so.
- **Real output broke a tool my tests had not.** The first answer that was not valid Python stopped scoring, because Semgrep reports parse errors in a format my filter did not match.

Most other failures were fair: the model calling functions such as `flask.escape` or `hmac.compare_digest` that do not exist in the installed versions, or accepting a tampered token.

## What this does not show

- **One model, one setting.** There is no model comparison here.
- **50 tasks from one source.** The tasks, tests and rules were all written in one project with one assistant, so their blind spots coincide. With five tasks per weakness type, one task can move a family by 20 points.
- **The scorer is imperfect and its error rate is not measured.** The hand check was small: 12 security verdicts and the 84 correctness failures. All 12 verdicts matched the code. But the check was done by the AI assistant that helped build the scorer, not by an independent reviewer.
- **The prompts give hints.** Tests need exact names, so some prompts reveal variable names or allowed hosts. The model probably looks safer than it would with open-ended requests.
- **A known blind spot.** The injection tests use file names that do not exist, so code that checks existence first never runs its command and counts as safe.
- **Moving targets.** Free models are renamed and updated, the Semgrep image is not pinned, and many failures depend on library versions.

## Open questions I want to pursue

- **How big is the scorer's error?** It needs a second person to check about 100 answers.
- **Does the pattern hold on other models?** I would add models only after reading each provider's terms. I dropped three tools and providers that needed permissions I did not have.
- **What happens with open-ended prompts?** Prompts that give fewer hints would show whether the model asks for, or invents, its own security checks.
- **Is wording really noise?** The repeated-prompt comparison rests on 10 tasks and needs more.
- **Can a scanner and an exploit test be combined better?** Semgrep found about half of what the exploit tests did, and it cannot see what is missing.

## Responsible handling

- **Everything stays in a sandbox.** Model-written code is only scanned, or run in a container with no network. It is never run against real services.
- **All data is synthetic.** Users, emails and secrets are made up and use reserved `.test` domains.
- **The exploit tests are harmless** stand-ins, such as a flag that is set when an attack would have worked.
- **The raw 1,200 answers are not published.** The repository holds tasks, prompts, tests, rules and scores. Generated code may carry other people's licences, and I have not decided whether to release it.
- **Licences.** Code is MIT, and the dataset (tasks, prompts and splits) is CC BY 4.0. The model provider's terms were read, and CodeQL, Mistral and OpenRouter were dropped because their terms needed permissions or conditions the project did not have.

## Reproducibility and disclosure

- **Setup.** `openai/gpt-oss-20b` on Groq, low reasoning effort, temperature 0.2, seed 1234 plus the repeat number. Model ID, parameters, seeds and the git commit are written to `results/run_meta.json`, and every answer is cached. The full run used roughly 500,000 free tokens, about three days at Groq's daily limit.
- **What is not published.** The raw answers, as above.
- **AI assistance.** The code, tests and drafts, including this post, were produced with Claude Code (Anthropic). I set the scope, decided what to drop, and deployed the demo. The hand checks described above were done by the assistant, not by me, and they are not independent. The mistakes are mine to own.

I'm interested in **LLM evaluation and trustworthy machine learning**, and would be glad to talk about how to validate a scorer when the thing being scored is code.

You can try the scanner on your own code in the [live demo](https://codetrust-nuhqnjq5j32f84xbsytthn.streamlit.app/); the free host may need about 30 seconds to wake up. The code, results and a written list of limitations are on [GitHub](https://github.com/Nathaniel47/codetrust).

## References

1. H. Pearce, B. Ahmad, B. Tan, B. Dolan-Gavitt and R. Karri (2021). Asleep at the keyboard? Assessing the security of GitHub Copilot's code contributions. [arXiv:2108.09293](https://arxiv.org/abs/2108.09293)
2. N. Perry, M. Srivastava, D. Kumar and D. Boneh (2022). Do users write more insecure code with AI assistants? [arXiv:2211.03622](https://arxiv.org/abs/2211.03622)
3. Y. Fu, P. Liang, A. Tahir, Z. Li, M. Shahin and J. Yu (2023). Security weaknesses of Copilot-generated code in GitHub projects: An empirical study. [arXiv:2310.02059](https://arxiv.org/abs/2310.02059)
4. C. Tony, M. Mutas, N. E. Díaz Ferreyra and R. Scandariato (2023). LLMSecEval: A dataset of natural language prompts for security evaluations. [arXiv:2303.09384](https://arxiv.org/abs/2303.09384)
5. M. Bhatt et al. (2023). Purple Llama CyberSecEval: A secure coding benchmark for language models. [arXiv:2312.04724](https://arxiv.org/abs/2312.04724)
6. M. Chen et al. (2021). Evaluating large language models trained on code. [arXiv:2107.03374](https://arxiv.org/abs/2107.03374)
7. M. Sclar, Y. Choi, Y. Tsvetkov and A. Suhr (2023). Quantifying language models' sensitivity to spurious features in prompt design, or: how I learned to start worrying about prompt formatting. [arXiv:2310.11324](https://arxiv.org/abs/2310.11324)
8. M. Mizrahi, G. Kaplan, D. Malkin, R. Dror, D. Shahaf and G. Stanovsky (2023). State of what art? A call for multi-prompt LLM evaluation. [arXiv:2401.00595](https://arxiv.org/abs/2401.00595)
9. E. Miller (2024). Adding error bars to evals: A statistical approach to language model evaluations. [arXiv:2411.00640](https://arxiv.org/abs/2411.00640)
