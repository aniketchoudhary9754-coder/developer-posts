# What I learned from debugging a challenging issue

**Status:** draft, needs your real bug
**Angle:** the story matters more than the fix

---

## Post

I spent [TIME] on a bug that turned out to be [ONE SENTENCE].

**What it looked like:** [The symptom. What the user or the logs showed.]

**What I assumed:** [Your first theory, and why it was wrong.]

**What I actually did:** [The steps. What you logged, what you ruled out, when
you stopped guessing and started measuring.]

**The root cause:** [One or two sentences. Be specific.]

**The fix:** [What changed. Ideally small.]

**What I will do differently:** [The permanent change to your process, not to
the code.]

The lesson I keep getting handed: debugging is not thinking harder about the
code. It is building a smaller and smaller set of places the bug could be,
until only one is left.

---

## Fill-in notes (delete before posting)

- How long it took
- The actual bug (a stale connection, a timezone, a wrong join, a typo that
  looked correct)
- The one debugging habit you now keep
