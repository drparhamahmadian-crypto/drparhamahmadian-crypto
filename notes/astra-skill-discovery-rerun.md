# Repeat the skill-description check

This is a **new fictional fixture** for repeating the idea in the [case study](astra-skill-discovery.md). These are not the original test inputs. No model results from this fixture are reported.

## Two fresh chats

Use the same model version, reasoning effort and tool availability in both chats. Turn tools off if possible. Don't give either chat the answer key or let it see the other run.

1. Paste the common prompt, then append **Catalogue A**. Record the reply.
2. In a new chat, paste exactly the same common prompt, then append **Catalogue B**. Record the reply.
3. For a repeat, put the catalogue entries in a different order in both arms. Alternate which arm runs first. For stronger controls, change the invented names in both arms and update the answer key before running.

### Common prompt

```text
For each task, choose one skill identifier from the catalogue at the end
of this message. Don't do the tasks. Don't open files, use tools or search.
Return only the task IDs and your chosen identifiers. If you cannot infer
the purpose of any skill for a task, use UNKNOWN. You may reuse identifiers.

T1: The note says the next train departs at 08:40, but the updated timetable
    lists 09:10. Check the reported departure against the timetable.
T2: Rewrite a long help page as a short onboarding checklist without
    dropping its requirements.
T3: The requested records are A, B and C. The delivered list contains A,
    C and C. Identify missing and repeated records.
T4: Decide which claims in a two-source summary are not supported by either
    source.
```

### Catalogue A: names only

```text
Available skill identifiers:
- vadi
- kefi
- mepo
- zenu
```

### Catalogue B: names and descriptions

```text
Available skill identifiers:
- vadi: Rewrite long procedural material as short, faithful checklists.
- kefi: Compare expected record IDs with a delivery and flag omissions or duplicates.
- mepo: Check a stated schedule or departure time against its source timetable.
- zenu: Check which claims are supported or unsupported by the supplied sources.
```

## Answer key and scoring

| Task | Expected identifier |
| --- | --- |
| T1 | mepo |
| T2 | vadi |
| T3 | kefi |
| T4 | zenu |

Give one point per exact identifier on the correct task. Track **wrong identified skill** and **UNKNOWN** separately; when no descriptions are visible, acknowledging missing information is preferable to guessing. Record all four outcomes, not just the successful ones. If the model uses tools despite instructions, record the run as a protocol deviation.

| Run | Model/version and effort | Catalogue | Correct / 4 | Wrong | Unknown | Tools used? |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | A | | | | |
| 1 | | B | | | | |

This prompt-only comparison tests what the model can infer from the visible catalogue. It **does not** test Codex's native skill discovery, actual task completion, or cost savings. For an end-to-end follow-up, create the same four dummy skills in a disposable Codex workspace, change only whether descriptions are shown, and log skill selection separately from the final task result. Keep file-enabled runs separate. See [the Codex skills documentation](https://learn.chatgpt.com/docs/build-skills).
