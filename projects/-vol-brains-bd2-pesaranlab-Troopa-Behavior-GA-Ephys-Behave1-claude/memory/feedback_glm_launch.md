---
name: GLM launch method
description: How to launch pairwise GLM chunks — use the shell script, not the MATLAB wrapper
type: feedback
---

Use the shell script in the `claude/` working directory to launch pairwise GLM runs — NOT the MATLAB wrapper (`m260310_pairwise_glm_wrapper.m`).

```bash
./launch_pairwise_glm.sh <day> <recs> <n_chunks> <pairwise_mode>
# e.g.:
./launch_pairwise_glm.sh 250805 010,011 10 1
```

**Why:** The shell script (`claude/launch_pairwise_glm.sh`) is the correct entry point — it launches all chunks in parallel as background MATLAB processes with log files. The MATLAB wrapper is an older/manual alternative.

**How to apply:** Whenever the user asks for the "launch code" for a GLM run, give the `./launch_pairwise_glm.sh` command with the correct args. The queue file (`claude/glm_run_queue.txt`) shows pending entries and their rec groups.
