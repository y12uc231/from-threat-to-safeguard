# From Threat to Safeguard: A Survey of Agentic Safety Research Through the Lens of Threat Modeling

**Satyapriya Krishna** · Working draft · 2026

[Read the paper (PDF)](From_Threat_to_Safeguard.pdf) · [Project page](https://satyapriyakrishna.com/from-threat-to-safeguard/) · [Threat taxonomy](threat-taxonomy.svg) · [Citation](#citation)

When an agent can read email, spend money or act on a user’s behalf, which safeguards have held up under independent testing?

The survey maps **1,036 works** across **six threat families and 24 threat vectors**. For each vector, it follows the evidence from identifying a threat to evaluating it and testing a mitigation.

- **20 of 24** vectors had an independent evaluation of a mitigation.
- **12 of 24** had a mitigation that passed an independent evaluation.
- **8 of 13** vectors studied with independent adaptive attacks saw the targeted safeguards degrade.

[![Figure 1. Six threat families, 24 threat vectors and the evidence for their mitigations](threat-taxonomy.svg)](threat-taxonomy.svg)

<details>
<summary>Full abstract</summary>

Large language model (LLM) agents now act with delegated authority: they read mail, make purchases, run code in real repositories and negotiate with other agents. Research on their safety has grown quickly and is largely organized around benchmarks. A benchmark measures how often an agent fails on a set of tasks, but it leaves open other questions practitioners face when they deploy an agent. Given what the agent can access and do, there are several ways it could cause harm: through instructions an attacker hides in the content it reads, through a user who misuses it, through its own mistakes or goals, through its interactions with other agents, or through a gap in the sandbox and permissions around it. Has anyone measured how often each of these harms occurs in a deployment like theirs? And does a safeguard exist that has held up when someone other than its designers tried to break it? To show how far current research answers these questions, we survey agentic safety research through the lens of threat modeling. The survey makes three contributions: (1) a map that groups the ways an agent can cause harm into six families and 24 threat vectors and places 1036 works under the vectors and lifecycle stages (identification, evaluation or mitigation) they address; (2) a status report that traces each vector from identification to mitigation; and (3) for each vector, the weakest link in this chain and the most common open problems. The status report finds that 20 of the 24 vectors have an independent evaluation of a mitigation. In only 12 of them did a mitigation pass that evaluation. Independent adaptive attacks, drawn from 26 studies, degraded the targeted safeguards in 8 of the 13 vectors where we found them. In the documents we collected, sandbox and permission failures and failures without an attacker make up a larger share of incident reports than of evaluation studies (20.8% against 4.6% and 37.7% against 22.7%). Across the corpus, authors most often call for tests against stronger and adaptive attackers.

</details>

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
