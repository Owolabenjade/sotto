# ISSUES

Status: todo | doing | blocked | done | parked | cut
`done` requires an evidence ID. One `doing` item per owner. New ideas enter as `parked` and wait for a DECISION or a free slot.

| ID | Title | Owner | Status | Milestone | Done when | Evidence |
|---|---|---|---|---|---|---|
| I-001 | Verify critical dependencies | agent | done | M1 | Every critical row in DEPENDENCIES is verified with evidence | E-001, E-003, E-004, E-005, E-008, E-009 |
| I-002 | Create public GitHub repo with topic midnightntwrk, push | human | done | M1 | Repo public; topic visible on GitHub | GitHub API 2026-11-30: public; topics compact, midnight, midnightntwrk, privacy, whistleblowing, zero-knowledge; description and homepage set |
| I-003 | Scaffold contract + TS API + UI on ledger 9 versions | agent | done | M1 | `npm install` and build succeed at pinned versions | E-003, E-004 |
| I-004 | Sotto contract v1 + Compact simulator tests | agent | done | M1 | Tests pass: member files, non-member rejected, double report rejected | E-003 |
| I-005 | Demo-path smoke check against the local devnet | agent | done | M1 | Steps 1-2 run on the undeployed network | E-004 (`npm run test:local`) |
| I-006 | Deploy contract to Preview and UI to a public URL | agent | done | M1 | Contract address on Preview; UI loads logged out and shows the ledger | E-005, E-008 |
| I-007 | Acknowledge, follow-up, anonymous reply, public response clock | agent | doing | M2 | Steps 3-5 work with real transactions | Contract + devnet E-004, E-010; officer CLI E-009; public clock E-011. Officer desk and reporter reply in the browser not yet run: next milestone |
| I-008 | Credential revocation (leaf overwrite) | agent | done | M2 | Revoked credential rejected in a test | E-003, E-004 (UI button untested) |
| I-009 | Verify EU Whistleblowing Directive timelines (7 days / 3 months) against the text | agent | done | M3 | EVIDENCE entry quoting Directive 2019/1937 | E-006 (led to the feedback-clock fix, E-007) |
| I-010 | Slide deck | agent | done | M4 | Deck link in SUBMISSION | docs/sotto-deck.pdf (10 slides, source docs/deck/index.html), ops/SUBMISSION.md |
| I-011 | Attribute proofs (department, seniority) | | parked | | | |
| I-012 | DUST sponsorship so the reporter's wallet never pays (private-party pattern) | agent | todo | M2 | Report filed from a zero-balance wallet with fees paid by the org sponsor | |
| I-014 | Test filing, thread and officer actions from the browser with Lace on Preview | human + agent | doing | M2 | A report filed and answered through the live site | E-009 (filed and acknowledged; reporter reply pending) |
| I-013 | README as proof (setup, architecture, privacy model, how to test) | agent | done | M4 | presubmit passes the README checks | E-012 |
| I-015 | Demo video (3 min, narrated) and AKINDO submission | agent + human | doing | M4 | Video plays logged out; platform shows submitted | Video on YouTube, reachable logged out (D-009, E-012); AKINDO submission by the human |
| I-016 | Cold first load of the counter takes up to about 90 s in a fresh browser | | parked | | Counter lights within 10 s on a cold cache | E-011 |
