---
name: open-collider
description: Use when the user asks to set up an Open Collider project or run, resume, or curate an Open Collider brainstorm.
---

# Open Collider

Work in `~/.local/share/open-collider` with `.venv/bin/python`. Resolve any reference paths the user gave you before changing directories. If the checkout is missing, see the [upstream setup](https://github.com/CL-ML/open-collider#quick-start).

- **Setup**. Read and follow `.claude/commands/collider_setup.md`. Use a new directory under `projects/` and leave existing projects intact. Stop after the user validates the project unless they also requested a run.
- **Brainstorm**. Read and follow `.claude/commands/brainstorm.md`. For an unfinished iteration, check `brainstorm_state.json` and the saved iteration files first. Resume at the first incomplete step. If the user owes flags, show the existing shortlist.

Use Skill mode (`llm_backend: "skill"`) for runs in the current harness. If the project specifies API mode, tell the user it requires separate Anthropic billing and ask before changing modes or making calls.

For each domain prompt, idea combination and scoring batch, use a fresh native subagent with only the prepared prompt as task context. Use the current provider's model in place of Claude-specific model names on other harnesses. Set `domain_model`, `generation_model` and `scoring_model` in `state["config"]` to the models in use before preparing prompts. If subagents are unavailable, stop and explain which step needs them.

Keep each response paired with its prompt. Before finalizing, verify that each combination produced ideas and each idea ID received exactly one score. Retry missing or malformed responses before proceeding.
