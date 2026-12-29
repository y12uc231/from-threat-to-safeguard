# From Threat to Safeguard: A Survey of Agentic Safety Research Through the Lens of Threat Modeling

**Satyapriya Krishna** · Working draft · November 11, 2026

[Read the paper (PDF)](From_Threat_to_Safeguard.pdf) · [Project page](https://satyapriyakrishna.com/from-threat-to-safeguard/) · [Threat taxonomy](threat-taxonomy.svg) · [Citation](#citation)

When an agent can read email, spend money or act on a user’s behalf, which safeguards have held up under independent testing?

The survey maps **1,036 works** across **six threat families and 24 threat vectors**. For each vector, it follows the evidence from identifying a threat to evaluating it and testing a mitigation.

- **20 of 24** vectors had an independent evaluation of a mitigation.
- **12 of 24** had a mitigation that passed an independent evaluation.
- **8 of 13** vectors studied with independent adaptive attacks saw the targeted safeguards degrade.

## Abstract

Large language model (LLM) agents now act with delegated authority: they read mail, make purchases, run code in real repositories and negotiate with other agents. Research on their safety has grown quickly and is largely organized around benchmarks. A benchmark measures how often an agent fails on a set of tasks, but it leaves open several questions practitioners face when deploying an agent. Given what an agent can access and do, how can it cause harm? Which of these threats have been systematically evaluated? What safeguards exist against them, and how well do they hold up against attackers who adapt to them? To show how far current research answers these questions, we survey agentic safety research through the lens of threat modeling. The survey makes three contributions: (1) a taxonomy that organizes agentic safety threats into six families and 24 threat vectors and maps 1,036 works to the threat vectors and lifecycle stages (identification, evaluation and mitigation) they address; (2) a status report that traces each threat vector from identification to mitigation; and (3) an analysis of the gaps in existing research and the most common open problems for each threat vector. Of the 24 threat vectors, 20 have independently evaluated mitigations, but only 12 have a mitigation that passed an independent evaluation. Across 26 studies, independent adaptive attacks targeted safeguards in 13 threat vectors and weakened them in eight. In our corpus, sandbox and permission failures account for a larger share of incident reports than of evaluation studies (20.8% vs. 4.6%), as do agent errors without an attacker (37.7% vs. 22.7%). Across the literature we reviewed, the most common recommendation is to evaluate safeguards against stronger and more adaptive attackers.

[![Figure 1. Six threat families, 24 threat vectors and the evidence for their mitigations](threat-taxonomy.svg)](threat-taxonomy.svg)

## Citation

```bibtex
@misc{krishna2026threat,
  title  = {From Threat to Safeguard: A Survey of Agentic Safety Research Through the Lens of Threat Modeling},
  author = {Krishna, Satyapriya},
  year   = {2026},
  note   = {Working draft},
  url    = {https://satyapriyakrishna.com/from-threat-to-safeguard/}
}
```

Please send comments and pointers to work we missed to [spkrishna@alumni.harvard.edu](mailto:spkrishna@alumni.harvard.edu).
