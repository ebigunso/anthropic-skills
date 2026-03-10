# Host-Specific Guidance

Read this file when the current host is Claude Code, Claude.ai, or Cowork, or when the workflow depends on host capabilities such as subagents, browser launching, static review artifacts, `claude -p`, or Claude-family skill auto-trigger evaluation.

The main `SKILL.md` is the portable core. This file preserves host-specific execution details behind progressive disclosure.

---

## Claude Code

In Claude Code, the main workflow in `SKILL.md` is the default path. Use these notes when the workflow depends on Claude Code-specific behavior:

- Paired with-skill and baseline runs should use parallel subagents whenever possible so all outputs finish close together.
- When the environment can open a browser, use `eval-viewer/generate_review.py` to launch the reviewer directly. If `webbrowser.open()` is unavailable or the environment is headless, use `--static <output_path>` instead.
- Description optimization via `run_loop.py` and `run_eval.py` depends on the `claude` CLI (`claude -p`). Use the model ID from the current session so trigger testing matches what the user experiences.
- Trigger-eval queries should look like realistic Claude Code requests. Prefer concrete prompts with filenames, file paths, URLs, job context, company names, column names, typos, abbreviations, and casual phrasing over short abstract prompts.
- Claude Code exposes skills through `available_skills` metadata and often will not consult a skill for simple one-step tasks, so trigger evals should focus on substantive requests.
- If the user wants an existing skill updated rather than a new one created, preserve the original directory name and `name` frontmatter, copy read-only installs to a writeable temp directory before editing, and if you package manually, stage in temp before copying to the output location.

### Claude Code description-optimization path

Tell the user: "This will take some time — I'll run the optimization loop in the background and check on it periodically."

Save the eval set to the workspace, then run in the background:

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```

While it runs, periodically tail the output to give the user updates on which iteration it's on and what the scores look like.

This handles the full optimization loop automatically. It splits the eval set into 60% train and 40% held-out test, evaluates the current description (running each query 3 times to get a reliable trigger rate), then calls Claude to propose improvements based on what failed. It re-evaluates each new description on both train and test, iterating up to 5 times. When it's done, it opens an HTML report in the browser showing the results per iteration and returns JSON with `best_description` selected by test score rather than train score to avoid overfitting.

---

## Claude.ai-specific instructions

In Claude.ai, the core workflow is the same (draft -> test -> review -> improve -> repeat), but because Claude.ai doesn't have subagents, some mechanics change. Here's what to adapt:

**Running test cases**: No subagents means no parallel execution. For each test case, read the skill's `SKILL.md`, then follow its instructions to accomplish the test prompt yourself. Do them one at a time. This is less rigorous than independent subagents (you wrote the skill and you're also running it, so you have full context), but it's a useful sanity check, and the human review step compensates. Skip the baseline runs; just use the skill to complete the task as requested.

**Reviewing results**: If you can't open a browser (for example Claude.ai's VM has no display, or you're on a remote server), skip the browser reviewer entirely. Instead, present results directly in the conversation. For each test case, show the prompt and the output. If the output is a file the user needs to see (like a `.docx` or `.xlsx`), save it to the filesystem and tell them where it is so they can download and inspect it. Ask for feedback inline: "How does this look? Anything you'd change?"

**Benchmarking**: Skip the quantitative benchmarking. It relies on baseline comparisons which aren't meaningful without subagents. Focus on qualitative feedback from the user.

**The iteration loop**: Same as before: improve the skill, rerun the test cases, ask for feedback, just without the browser reviewer in the middle. You can still organize results into iteration directories on the filesystem if you have one.

**Description optimization**: This section requires the `claude` CLI tool (specifically `claude -p`) which is only available in Claude Code. Skip it if you're on Claude.ai.

**Blind comparison**: Requires subagents. Skip it.

**Packaging**: The `package_skill.py` script works anywhere with Python and a filesystem. On Claude.ai, you can run it and the user can download the resulting `.skill` file.

**Updating an existing skill**: The user might be asking you to update an existing skill, not create a new one. In this case:
- **Preserve the original name.** Note the skill's directory name and `name` frontmatter field; use them unchanged. For example, if the installed skill is `research-helper`, output `research-helper.skill` and not `research-helper-v2`.
- **Copy to a writeable location before editing.** The installed skill path may be read-only. Copy to `/tmp/skill-name/`, edit there, and package from the copy.
- **If packaging manually, stage in `/tmp/` first**, then copy to the output directory; direct writes may fail due to permissions.

---

## Cowork-specific instructions

If you're in Cowork, the main things to know are:

- You have subagents, so the main workflow (spawn test cases in parallel, run baselines, grade, and so on) all works. However, if you run into severe problems with timeouts, it's OK to run the test prompts in series rather than parallel.
- You don't have a browser or display, so when generating the eval viewer, use `--static <output_path>` to write a standalone HTML file instead of starting a server. Then proffer a link that the user can click to open the HTML in their browser.
- For whatever reason, the Cowork setup seems to disincline Claude from generating the eval viewer after running the tests, so just to reiterate: whether you're in Cowork or in Claude Code, after running tests, you should always generate the eval viewer for the human to look at examples before revising the skill yourself and trying to make corrections, using `generate_review.py` and not writing your own boutique HTML code. Sorry in advance but I'm gonna go all caps here: GENERATE THE EVAL VIEWER BEFORE evaluating inputs yourself. You want to get them in front of the human ASAP.
- Feedback works differently: since there's no running server, the viewer's "Submit All Reviews" button will download `feedback.json` as a file. You can then read it from there, though you may have to request access first.
- Packaging works; `package_skill.py` just needs Python and a filesystem.
- Description optimization (`run_loop.py` / `run_eval.py`) should work in Cowork just fine since it uses `claude -p` via subprocess, not a browser, but please save it until you've fully finished making the skill and the user agrees it's in good shape.
- **Updating an existing skill**: The user might be asking you to update an existing skill, not create a new one. Follow the update guidance in the Claude.ai section above.
