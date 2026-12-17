# Parham Ahmadian

I build tools for checking what AI agents actually did: which sources support a claim, whether a workflow produced every expected result, and whether a proposed fix was tested.

### Projects

- [Deep Research Circuit](https://github.com/drparhamahmadian-crypto/deep-research-circuit) keeps research claims and their sources together. [v0.2.0](https://github.com/drparhamahmadian-crypto/deep-research-circuit/releases/tag/v0.2.0) includes an offline example with fictional data and 59 automated checks. The checks catch structural problems; they do not certify that a claim is true.
- [Palinode Loop](https://github.com/drparhamahmadian-crypto/palinode-loop) records agent failures as reviewable lessons, with evidence attached and a human decision before a lesson becomes a rule.

- [Agent Workbench](https://github.com/drparhamahmadian-crypto/agent-workbench) publishes reviewed original skills for checking decisions, evidence, and deliverables, with worked cases and an offline checksum check.

### Research notes

- [When skill descriptions mattered in Codex](notes/astra-skill-discovery.md): a GPT-6.3 Astra evaluation with fictional tasks, a plain-model comparison, and limits on what the results show.

- [Keeping retrieved evidence intact](notes/hindsight-excerpt-completeness.md): a local Hindsight experiment improved complete answers from 17/24 to 24/24 on a small fictional set, with no change on the public replay.

### Upstream work

- [Hindsight #6488](https://github.com/hindsightai/hindsight/issues/6488): I reported that host-added text was interfering with memory searches. The maintainer's [fix #6491](https://github.com/hindsightai/hindsight/pull/6491) shipped in [v1.2.1](https://github.com/hindsightai/hindsight/releases/tag/v1.2.1).
- [Hindsight #6487](https://github.com/hindsightai/hindsight/issues/6487): I reported a mismatch between the integration's guidance and its configured tools. The maintainer's [fix #6943](https://github.com/hindsightai/hindsight/pull/6943) shipped in [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1).
- [claude-mem #5833](https://github.com/thedotmack/claude-mem/issues/5833#issuecomment-6786602755): I reported measurements on bundled skill overhead. A maintainer acknowledged the measurements and linked the opt-out change implemented by another contributor.
