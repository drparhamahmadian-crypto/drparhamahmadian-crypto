# When skill descriptions mattered in Codex

A small GPT-6.3 Astra evaluation, recorded 12 December 2026.

## What I checked

I wanted to know whether Codex was giving the model enough information to choose the right skill. I checked the Codex engine bundled with desktop (0.177.1) and the standalone CLI (0.177.3). I separated two questions that look similar in the interface:

1. Is a skill available automatically, or only when explicitly named?
2. For automatically listed skills, does the model see descriptions or only names and locations?

In the tested configuration, 121 skills were enabled. Of those, 101 were automatically listed and 20 were marked for explicit invocation. All 20 of the latter loaded by full name in both builds. Separately, the tested default showed descriptions for **0 of the 101** listed skills. Including descriptions restored **101 of 101** in both builds. In this unusually large catalogue, the estimated cost was about **5,800 additional input tokens**. These counts describe that setup, not all Codex installations.

## A four-task check

I gave GPT-6.3 Astra at high reasoning effort four fictional tasks and four deliberately uninformative skill names. It had to choose a skill without opening files.

| Information visible to the model | Correct choices |
| --- | ---: |
| Skill names without descriptions | 0 / 4 |
| Skill names with descriptions | 4 / 4 |

On a separate practical task where file reads were allowed, **both setups completed the task**. This shows that descriptions can help when the skill name is uninformative and other context is unavailable. Four cases do not estimate real-world accuracy or show that enabling descriptions is always worth the extra context.

A simple repeat: use four invented skills with opaque names, one clear description per skill, and four tasks with an answer key. Run matched fresh sessions with descriptions hidden and visible. Shuffle the names for a second pass. Score selection and actual task completion separately. If you allow file reads, record that as a different condition. This is a recipe for a new trial, not a distribution of the original run files.

## Why I kept plain Astra as a control

In a separate exercise, four versions of a research workflow searched the same archive of 18 fictional records. Each found the expected option.

| Research workflow | Total input tokens | Uncached input tokens |
| --- | ---: | ---: |
| Original skill, 0.1.2 | 300,984 | 37,688 |
| First revision, 0.3.0 | 292,960 | 35,936 |
| Revised skill, 0.3.1 | 257,845 | 35,637 |
| Plain Astra, no research skill | 252,945 | 34,577 |

The revision used **14.3% fewer total input tokens** than the original skill in this run. Plain Astra still used fewer tokens and found the same answer. This one example does not establish typical savings, lower billed cost, or a quality advantage. My takeaway was to use the extra research instructions selectively and benchmark against the plain model, not just against an older prompt.

[Codex skills documentation](https://learn.chatgpt.com/docs/build-skills) · [Codex change that made description omission the default](https://github.com/openai/codex/pull/65812) · [Independent issue report](https://github.com/openai/codex/issues/67374)

The upstream change and the issue report are by other contributors. This note reports my evaluation, not an upstream fix. No private prompts, configurations or raw logs are included.
