# How I write clean code

**Status:** ready

---

## Post

Clean code is not code that looks clever. It is code that survives being read
by someone tired.

What I actually do:

**Name things for what they mean.** `pendingApprovalCount`, not `c2`. If I
need a comment to explain a variable name, the name is the problem.

**Functions do one thing.** When I catch myself writing "and" in a function
description, that function is becoming two functions.

**Comments explain why, never what.** The code already says what it does. What
it cannot say is why this workaround exists or which bug it prevents.

**Delete dead code.** Commented-out blocks are not history, they are clutter.
That is what git is for.

**Guard clauses over nesting.** Return early on the invalid case. Deeply
indented code is where bugs hide.

**Consistent formatting, decided once.** Tabs, quotes, line length. Debating
style in review is wasted attention.

**Small commits with honest messages.** My future self is the main reader of
my code, and he has no memory of today.

**Handle the failure path first.** What happens when the query returns
nothing, the input is empty, the request times out. Clean code is mostly
correct code.

I do not write clean code on the first pass. I write it on the second one, and
I have stopped pretending otherwise.
