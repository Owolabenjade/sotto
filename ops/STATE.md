# STATE

Updated (UTC): 2026-11-30T12:45Z
Verified at commit: 061bfa4 plus this session's docs, deck and README changes
Phase: Ship (M4). Deadline 2026-11-30T15:00Z.

## Works now
- Contract (transientHash revision, 7 circuits) compiles; simulator 30/30 and devnet 6/6 with real proofs (E-010).
- Preview contract 078fa4f3…9814624: 6 members, 2 cases (1 acknowledged after 16 min, 1 delayed). Public counter reads it with no wallet (E-011).
- Browser filing through Lace on Preview; officer decrypt, acknowledge and ask via scripts/officer.ts (E-009, first contract).
- Deck: docs/sotto-deck.pdf (source docs/deck/index.html). Video: .video/sotto-demo.mp4, 2:39 screen recording of the live product, voice Dayo (D-009), captions .video/sotto-demo.srt (local only, .git/info/exclude).
- Submission text: ops/SUBMISSION.md.

## Broken or known issues
- Cold first load of the counter takes up to about 90 s in a fresh browser (E-011, I-016). Disclosed in the README.
- Officer desk and reporter reply in the browser not run end to end (I-007).
- Reporter's own Lace wallet pays fees, which can link reports to it (I-012).

## In progress
- I-015: the AKINDO submission (human). Video is up: https://youtu.be/qERrBKdCIKI (unlisted, E-012). Final presubmit: 0 errors (E-012).

## Next action
1. Human: AKINDO: create the team page "Sotto", register the product, paste ops/SUBMISSION.md, upload the deck and cover, submit before 15:00Z; screenshot the submitted state.
2. Agent: record the confirmation in EVIDENCE, `git tag submission && git push --tags`.

## Blockers and waiting on
- The AKINDO submission is the human's (rules: entries submitted personally).

## Open unknowns
- Exact AKINDO product form fields beyond the team page (not seen; drafted from the rules page).
- GDPR view of ciphertext on an immutable ledger: not established; never claim compliance.
