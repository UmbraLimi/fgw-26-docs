# Hopper

Mid-work spin-offs captured as `- [ ]` lines — convenience capture, subject to scrutiny, not a
commitment. Ruled via `/r-hopper` (promote to a board row / do it now / drop / carry) before `/r-end`.
The durable record of what was done is the conv record + the board, never a line left here.

## Open

- [ ] ✅ RESOLVED Conv 068 (confirm + drop at /r-hopper) — GA4 internal-traffic filter was not catching operator traffic. Root cause found: the Conv-063 internal-traffic RULE was never published (live container was "Version 1 — Empty Container"); it only existed as an unsubmitted Tag Manager workspace draft, and the IPv4 had drifted (`…176`→`…106`) while the network presents no IPv6 (3 IPv6-only endpoints failed; dual-stack returned IPv4). Fix (operator choice B): set IPv4 to `99.236.63.0/24`, dropped the dead IPv6 `/64`, published **Version 2 (live)**. Data filter was already Active. Exclusion now works future-only (non-retroactive). Standing: still re-verify the `/24` still contains `home-IPv4` at each sweep.




