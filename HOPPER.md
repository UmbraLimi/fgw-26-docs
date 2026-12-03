# Hopper

Mid-work spin-offs captured as `- [ ]` lines — convenience capture, subject to scrutiny, not a
commitment. Ruled via `/r-hopper` (promote to a board row / do it now / drop / carry) before `/r-end`.
The durable record of what was done is the conv record + the board, never a line left here.

## Open

- [ ] **WATCH — not fixing yet (operator, Conv 063): dropped the 👉👉👉 anchor on a casual, turn-ending answer-expecting question** ("Want me to `/r-commit`, or keep going?"). Root cause: I gated the anchor on *stakes* (the line felt trivial) instead of the rule's real trigger — *any* answer-expecting line that ends the turn. The `check-ab-options.sh` hook can't catch this: it's anchor-gated (exits when no 👉👉👉 appears), and `fps-docs` is just a port with the same gap. **Decision: watch for recurrence, don't change the hook.** If it recurs, the pre-analyzed fix is ready — a conservative trailing-line detector (final line ends with `?` + unquoted `or` fork + no anchor anywhere → nudge; residual risk = rhetorical trailing "or" questions).





