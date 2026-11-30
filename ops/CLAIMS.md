# CLAIMS

Every claim made in public (README, video, deck, submission form, UI copy, posts) gets a row with its exact wording.
Status: verified (evidence shows it) | estimated (the public copy says "estimated") | mocked (the public copy says it is simulated or seeded) | planned (must not appear in public copy as present fact) | retracted
A `verified` row cites at least one evidence ID that exists in EVIDENCE.

| ID | Claim (exact public wording) | Where it appears | Evidence | Status |
|---|---|---|---|---|
| C-001 | For compliance teams at EU companies that must run a whistleblowing channel, Sotto lets a verified current employee file a report and hold a two-way conversation without revealing who they are, by proving membership in the employee registry inside a Compact zero-knowledge circuit on Midnight, while the company's acknowledgements and response deadlines are timestamped on the public ledger, so anyone can check the channel is answered without seeing a single report. | README title, video opening, submission tagline | E-003 (membership proof, no member key in case records), E-004 and E-010 (two-way thread with real proofs), E-009 (browser filing through Lace), E-011 (public counter read with no wallet) | verified |
| C-002 | "A report is accepted only from a credential in the current member registry, and the proof reveals nothing about which member filed it." | README What it does | E-003 (non-member, lying witness, revoked, no member key in case records), E-004 | verified |
| C-003 | "The officer can ask follow-up questions and the reporter can answer, still anonymously, even after leaving the company." | README What it does | E-003 (revoked reporter answers), E-004 (two-way thread on devnet) | verified |
| C-004 | "A public page shows, from the ledger, how many reports were acknowledged within 7 days, how many are overdue and how many got feedback within 3 months of acknowledgement." | README What it does | Counters: E-003, E-007. Page: E-011 | verified |
| C-005 | "EU law requires private companies with 50 or more workers to run an internal reporting channel, acknowledge each report within seven days and give feedback within three months of the acknowledgement (Directive (EU) 2019/1937, Art. 8(3) and 9(1))." | README Why it matters | E-006 | verified |
| C-006 | "Every caller-supplied time is checked against block time to within 15 minutes." | README How it works, UI provenance line | E-003 (timestamp slack tests); SLACK=900 in scripts/preview-setup.ts | verified |
| C-007 | "Simulator suite ... 30 / 30 passed" | README Proof | E-007 | verified |
| C-008 | "Local devnet ... 6 / 6 passed" | README Proof | E-004 | verified |
| C-009 | "In the browser, the reporter's own Lace wallet pays, which can link reports to that wallet." | README What is real, deck slide 8, video | E-009 (Limits: the reporter's own Lace wallet paid the fee); linkability DERIVED from the fee model; I-012 | verified |
| C-010 | "The ledger never shows who filed a report or what it says: only the compliance officer can read a report, and nobody, {organisation} included, can see who wrote it." | UI counter lede | E-003 (no member key in case records; ciphertext only), E-009 (officer decrypts) | verified |
| C-011 | "Planned: the organisation pays the fee (I-012). Today your own Lace wallet pays it, which can link your reports to that wallet." | UI Report Lace note, counter sealed list | DERIVED fee model; I-012 open. Shown with a PLANNED tag in the UI, never as present fact | planned |
| C-012 | "Deployed on Midnight Preview: contract 078fa4…814624, 6 members, 2 cases, read by the public page"; "One case was acknowledged sixteen minutes after it arrived … The other has waited more than seven days, so the counter marks it delayed" | Deck slides 6-7, video scene 5, README Proof | E-011 | verified |
| C-013 | "A report filed through Lace in a real browser on Preview, decrypted and acknowledged by the officer" | Deck slide 7, README Proof | E-009 (first Preview contract 0b0a90a0…; officer side via CLI) | verified |
| C-014 | "26.8s to file a report" (proof, fee and block wait on the local devnet, one run) | Deck slide 7 | E-010 | verified |
| C-015 | "Switching to transientHash made the circuits 4 to 12 times smaller" | README, deck slides 5 and 10, video scene 7 | E-010 (prover key sizes) | verified |
| C-016 | "Acknowledge each report within 7 days (Art. 9(1)(b)); give feedback within 3 months of the acknowledgement (Art. 9(1)(f)); 50 or more workers (Art. 8(3))" | Deck slide 2, video scene 2 | E-006 | verified |
| C-017 | Next milestone: organisation-paid fees, officer desk end to end with HR import, a pilot with one EU compliance team | README What's next, deck slide 10, video scene 8, submission form | Plans, worded as next steps | planned |
| C-018 | "In a fresh browser the counter can take up to about 90 seconds to light up" | README Try it | E-011 | verified |
| C-019 | "The first browser filing through Lace took 165 s end to end, 69 s of it generating the proof" | AKINDO About, Challenges | E-009 (screenshots: proof 69 s, accepted at 165 s) | verified |
| C-020 | "Many tutorials and samples target ledger 8, which no public network runs"; "a compiler upgrade means re-enrolment" | AKINDO About, Challenges | ops/DEPENDENCIES.md (support matrix read 2026-11-16, DERIVED); D-007 consequences (DERIVED) | verified |
