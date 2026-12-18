# How I organize my GitHub repositories

**Status:** ready

---

## Post

My GitHub used to be a graveyard of repos called `test`, `final`, and
`final2-real`. Recruiters do look at it. Here is the system I use now.

**One repository per project.** Not one mega-repo. When a project dies, the
repo dies with it and nothing else breaks.

**Names describe the thing, not the emotion.** `iwt-mini-project` and
`minor-project`, not `college-work-final`.

**Every README answers three questions:** what this is, why it exists, and how
to run it. If someone cannot run it in five minutes, the README is wrong.

**Folder layout stays boring and identical:**

```
src/        application code
docs/       report, screenshots, diagrams
db/         schema and backup
README.md
```

**Commits are small and in present tense.** "Add login validation", not
"stuff". A commit message should make sense six months later, to me.

**Secrets never get committed.** No `.env`, no database passwords, no API
keys. `.gitignore` first, code second. Rotating a leaked key teaches that
lesson once and permanently.

**Pin the repos I actually want judged.** My profile should not make anyone
scroll to find my best work.

The repo is not storage. It is the argument for why someone should take you
seriously.
