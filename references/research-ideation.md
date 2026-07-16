# Research Ideation

Use this workflow before turning external evidence into research ideas.

## Verify the source

1. Read the user-named primary source. Prefer the full paper, official documentation, original dataset, or first-party report over commentary.
2. Verify every claim that drives ideation: the metric, denominator, experimental setting, task definition, baseline, failure category, and stated limitation.
3. Inspect figures, tables, appendices, and methodological details when they affect interpretation.
4. Place a clickable inline link beside each source-dependent judgment.
5. State what the source demonstrates, what it merely suggests, and what it does not test.

If a critical source cannot be accessed or a key claim cannot be verified, pause the evidence-dependent ideation. Ask the user for the source content or an accessible link. Do not present memory, a search snippet, or the user's paraphrase as verified evidence.

## Label the epistemic status

Label each proposed direction with one of these categories:

- **Established direction:** Existing research or engineering practice directly supports the mechanism.
- **Cross-domain analogy:** Another field provides a plausible mechanism, but transfer to this problem remains unproven.
- **Speculative new idea:** The proposal is an original or weakly supported hypothesis that needs new experiments.

Do not describe a renamed established method as novel. Do not treat a compelling analogy as empirical support.

## Generate and compare directions

Produce at least five genuinely different research directions when the problem supports them. Vary the mechanism, learning signal, system boundary, or evaluation strategy rather than changing surface wording.

For each direction, provide:

- One-sentence core idea
- Epistemic label
- Mechanism or causal intuition
- Minimum decisive experiment
- Expected failure mode

Compare directions using:

| Dimension | Question |
|---|---|
| Novelty | How far does this move beyond known methods? |
| Feasibility | Can a small experiment test it with available tools and data? |
| Evidence strength | How directly do existing results support the mechanism? |
| Potential value | What latency, accuracy, cost, or capability gain could matter? |
| Main risk | What assumption is most likely to fail? |

Recommend one or two directions. Explain why they offer the best balance of insight, tractability, and potential value. Then wait for the user to choose before drafting a proposal, experiment plan, implementation, or publication.
