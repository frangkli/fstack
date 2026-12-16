---
name: open-collider
description: Use when the user asks to set up an Open Collider project or run, resume, or curate an Open Collider brainstorm.
---

# Open Collider

Work in `~/.local/share/open-collider` with `.venv/bin/python`. Resolve any reference paths the user gave you before changing directories. If the checkout is missing, see the [upstream setup](https://github.com/CL-ML/open-collider#quick-start).

- **Setup**. Read and follow `.claude/commands/collider_setup.md`. Use a new directory under `projects/` and leave existing projects intact. Stop after the user validates the project unless they also requested a run.
- **Brainstorm**. Read and follow `.claude/commands/brainstorm.md`. For an unfinished iteration, check `brainstorm_state.json` and the saved iteration files first. Resume at the first incomplete step. If the user owes flags, show the existing shortlist.

At the mode step, read `llm_backend` in the project's `project_config.yaml`. If unset, offer `skill` (recommended, uses the current harness) or `api` (sends the brief and reference material to Anthropic for separate billing). Save the user's choice. Switch modes only on request.

## API mode

Use the Python orchestrator from step 3 only when the user has authorized a billed run. Set these defaults in the project's `project_config.yaml` for missing or retired model IDs. Keep compatible user overrides. Open Collider sends custom temperatures, which Claude 4.7 and later reject.

```yaml
domain_model: claude-opus-4-6
generation_model: claude-sonnet-4-6
scoring_model: claude-sonnet-4-6
```

Run the iteration with `fnox exec --only ANTHROPIC_API_KEY -- .venv/bin/python`. Keep the key out of files and command arguments. Continue at step 9 for curation.

## Skill mode

For each domain prompt, idea combination and scoring batch, use a fresh native subagent with only the prepared prompt as task context. Use the current provider's model in place of Claude-specific model names on other harnesses. Set `domain_model`, `generation_model` and `scoring_model` in `state["config"]` to the models in use before preparing prompts. If subagents are unavailable, stop and explain which step needs them.

Keep each response paired with its prompt. Before finalizing, verify that each combination produced ideas and each idea ID received exactly one score. Retry missing or malformed responses before proceeding.
