---
name: Python execution gate
description: Only run Python scripts independently after user says "run_python_commands_independently" in the session
type: feedback
---

Do not run Python scripts without asking unless the user has explicitly said "run_python_commands_independently" in the current session. Once they say it, run Python freely (via `source /vol/brains/raid/thalamus_env/bin/activate && python ...`) without prompting for each execution.

**Why:** User wants to be able to leave the computer and have Claude iterate on Python scripts autonomously, but only when explicitly opted in per session.

**How to apply:** At the start of each session, Python scripts require normal approval. After the user says the phrase, treat Python execution as pre-approved for the rest of the session.
