# SUBMISSION: Midnight Buildathon, Wave 3 (AKINDO)

Form: https://app.akindo.io/wave-hacks/jaMZjqPOBsLXvjdG (read 2026-11-30)
Deadline: 2026-11-30T15:00Z (AKINDO countdown and timeline "11/30 16:00" in UTC+1 agree)
Required by the rules page: public GitHub repo with the midnightntwrk topic, README, slide deck, demo video, description of this Wave's progress. The organizer's note for this Wave asks for: what updates were made this Wave, and the next milestone aligned with the theme.
AKINDO flow (observed): "Submit" says "No products to submit" until a team page exists and a product is registered under it. The human creates both; the rules require entries to be submitted personally, and automated entry tools are prohibited.

## Links

| Field | Value |
|---|---|
| GitHub | https://github.com/Owolabenjade/sotto |
| Live demo | https://sotto-ivory.vercel.app |
| Demo video | https://youtu.be/qERrBKdCIKI (YouTube, unlisted; file `.video/sotto-demo.mp4`, 2:39, screen recording of the live product, captions `.video/sotto-demo.srt`) |
| Slide deck | https://github.com/Owolabenjade/sotto/blob/main/docs/sotto-deck.pdf (upload `docs/sotto-deck.pdf` if the form takes a file) |
| Contract (Midnight Preview) | 078fa4f33ac3aff1b1540d35a338f3651652c419f1631e0d1224117ab9814624 |
| Cover image | `docs/deck/img/cover.png` (1920x1080) |

## Team page

- Team name: Sotto
- Members: Owolabenjade (solo)

## Product

**Name:** Sotto

**Tagline:** Anonymous insider reports, with a response clock anyone can verify.

**Description:**

Sotto is a whistleblowing channel on Midnight. EU law requires every private company with 50 or more workers to run an internal reporting channel, acknowledge each report within 7 days and give feedback within 3 months (Directive 2019/1937, Art. 8(3), 9(1)(b), 9(1)(f)). These channels fail in two ways: employees don't trust them with their identity, and nobody outside the company can tell whether reports are answered.

Sotto replaces both kinds of trust with proofs. An employee makes a secret in their browser and gives the compliance officer only its fingerprint, once. To report, a Compact circuit proves that fingerprint is in the current member registry (a Merkle tree) without revealing which one, and a nullifier allows one report per member per 30 days. The report is sealed to the officer's key. The officer acknowledges and asks follow-up questions; the reporter answers on the same case, still anonymous, by proving authorship of the case. The public ledger holds only timestamps, status and ciphertext, so a public counter shows how many reports were acknowledged on time and how many are overdue, to anyone, with no wallet.

Privacy shapes the design: private witnesses hold the secret; the public ledger holds the clock. Every caller-supplied time is checked against block time to within 15 minutes, so deadlines can't be backdated.

Honest limits: the reporter's own Lace wallet pays the fee today, which can link that wallet's reports (organisation-paid fees are the next milestone); member keys are registered by hand; Acme Logistics GmbH is a demo organisation.

## What we built this Wave

Sotto is new in Wave 3: nothing existed before 16 November 2026 (the test and wallet harness is adapted from midnight-examples, Apache-2.0, and credited in the README).

- **Compact contract** (`contract/sotto.compact`), 7 circuits: enrol, revoke, fileReport, acknowledge, officerMessage, reporterMessage, closeCase. Anonymous membership with MerkleTree, one report per member per 30-day period with a nullifier, the Directive's 7-day and 3-month deadlines bound to block time, an encrypted two-way thread on chain.
- **Tests:** simulator suite 30/30; end to end on a local Midnight network with real proofs 6/6 (deploy, enrol, anonymous report, duplicate rejected, acknowledgement, two-way thread, revoked member rejected).
- **Deployed on Midnight Preview** (contract 078fa4f3…9814624, 6 members, 2 cases). The public counter at sotto-ivory.vercel.app reads it from the indexer with no wallet.
- **Browser filing through the Lace DApp connector**, checked with a real wallet on Preview; the officer decrypted, acknowledged and answered it. Officer CLI for enrol, acknowledge, ask and close.
- **Performance:** switching to the circuit-friendly transientHash made the circuits 4 to 12 times smaller (fileReport prover key 45 MB to 11 MB); filing a report takes 26.8 s on the local network.
- **Proof for every claim:** evidence log (`ops/EVIDENCE.md`) and claims ledger (`ops/CLAIMS.md`); slide deck and a 2:39 demo video of the live product.

## Next milestone (Wave 3 theme: real users, commercial viability)

**Pilot-ready Sotto:**

1. **Organisation-paid fees** (DUST sponsorship), so a reporter's own wallet never pays or appears on chain. Required before a real employee uses it.
2. **The officer desk in the browser, end to end**, with member keys imported from an HR export instead of typed by hand.
3. **A pilot with one EU compliance team.** Companies with 50 or more workers must run this channel anyway; the pilot measures time to acknowledge, where reporters drop off, and what a hosted channel per organisation can be priced at.

We have no users or revenue yet; the pilot is how we get the first ones.

## Technologies (tags)

Midnight, Compact, zero-knowledge proofs, Midnight.js, Lace, TypeScript, React, Vite

## YouTube upload (human)

- Title: Sotto: anonymous whistleblowing with a public response clock (Midnight Buildathon Wave 3)
- Visibility: Unlisted (plays logged out; check in a private window)
- Description: Sotto is a whistleblowing channel on Midnight. Employees prove in zero knowledge that they work at the company and file a report nobody can trace to them; the company's response deadlines sit on the public ledger. Live: https://sotto-ivory.vercel.app · Code: https://github.com/Owolabenjade/sotto · Narration voice generated with ElevenLabs.
- Subtitles: upload `.video/sotto-demo.srt` (English)

## Pre-submission (P0)

| Check | Result |
|---|---|
| Live URL works logged out | OBSERVED 2026-11-30 (E-011); cold first load up to about 90 s, disclosed in the README |
| Video plays logged out | reachable logged out via YouTube oEmbed (E-012) |
| Every link resolves | presubmit `--online`: 0 errors; midnight.network links answer 429 to scripts (E-012) |
| Track musts: Compact contract compiles, midnightntwrk topic, Apache-2.0, repo, deck, video, progress description | contract compiles (E-004, E-010); topic set (I-002); LICENSE present; deck and video in this commit |
| Teammates | solo |
| Claims | every public claim has a CLAIMS row |

## AKINDO product form (field by field, as given to the human 2026-11-30T13:00Z)

- Product icon: `.video/sotto-icon.png` (512x512, Nixie "S", local only)
- Product name: Sotto
- Tagline: Anonymous insider reports, with a response clock anyone can verify.
- Product type: Functional (GitHub connect: Owolabenjade/sotto)
- Image gallery: docs/deck/img/cover.png, counter.png, counter-3.png, report.png, officer.png
- Deliverable URL: https://github.com/Owolabenjade/sotto
- Video: https://youtu.be/qERrBKdCIKI
- Live demo: https://sotto-ivory.vercel.app
- Build with: Midnight
- Product category: Privacy, Compliance, Governance
- Tags: Midnight, Compact, Midnight.js, Zero-knowledge proofs, Lace, TypeScript, React, Vite, Docker, Vercel
- Visibility: Show
- About: the Markdown below.

```markdown
## The problem it solves

EU law requires every private company with 50 or more workers to run an internal whistleblowing channel, acknowledge each report within 7 days and give feedback within 3 months (Directive 2019/1937, Art. 8(3), 9(1)(b), 9(1)(f)). These channels fail in two ways. Employees don't trust them with their identity, so the people who see wrongdoing stay quiet. And nobody outside the company can tell whether reports get answered.

Sotto replaces both kinds of trust with proofs. An employee proves in zero knowledge that they are on the company's member registry, without revealing which member they are, and files a report sealed to the compliance officer's key. The officer acknowledges it and asks follow-up questions; the reporter answers on the same case and stays anonymous. The public ledger holds only timestamps, status and ciphertext, so a public counter shows anyone, with no wallet, how many reports were acknowledged on time and how many are overdue.

**Live:** https://sotto-ivory.vercel.app (no wallet needed; in a fresh browser the counter can take up to about 90 seconds to light up) · **Code:** https://github.com/Owolabenjade/sotto · **Video:** https://youtu.be/qERrBKdCIKI

## What we built this Wave (Wave 3 updates)

Sotto is new in Wave 3: nothing existed before 16 November 2026. The test and wallet harness is adapted from midnight-examples (Apache-2.0) and credited in the README; the contract, UI and scripts are new.

- **Compact contract** with 7 circuits: enrol, revoke, fileReport, acknowledge, officerMessage, reporterMessage, closeCase. Anonymous membership through a Merkle tree, one report per member per 30-day period through a nullifier, the Directive's 7-day and 3-month deadlines bound to block time, and an encrypted two-way thread on chain.
- **Tests:** simulator suite 30/30; end to end on a local Midnight network with real proofs 6/6 (deploy, enrol, anonymous report, duplicate rejected, acknowledgement, two-way thread, revoked member rejected).
- **Deployed on Midnight Preview** (contract 078fa4f3…9814624): 6 members, 2 cases. One was acknowledged 16 minutes after it arrived; the other passed its 7 days, and the counter marks it delayed for everyone to see.
- **Browser filing through the Lace DApp connector**, checked with a real wallet on Preview; the officer decrypted the report, acknowledged it and sent a sealed follow-up question. An officer CLI covers enrol, acknowledge, ask and close.
- **Circuits 4 to 12 times smaller** after switching to transientHash (fileReport prover key from 45 MB to 11 MB); filing a report takes 26.8 s on the local network.
- **Evidence log and claims ledger** in the repo (ops/EVIDENCE.md, ops/CLAIMS.md): every claim on this page points to a check that ran.

## Challenges I ran into

- **Proving time.** The first browser filing through Lace took 165 s end to end, 69 s of it generating the proof. persistentHash runs SHA-256 inside the circuit, so every identifier moved to the circuit-friendly transientHash: circuits got 4 to 12 times smaller. The trade-off is that member keys stay valid only for contracts compiled with the same toolchain, so a compiler upgrade means re-enrolment.
- **Time inside a circuit.** A circuit can't read a clock, and the deadlines are the point of the product. Every timestamp the caller supplies is checked against block time to within 15 minutes, so an officer can't backdate an acknowledgement.
- **The fee payer.** The proof hides which member filed, but in the browser the reporter's own Lace wallet pays the fee, which can link that wallet's reports. The README and deck say so, and fixing it is the first item of the next milestone.
- **Tool versions.** Many tutorials and samples target ledger 8, which no public network runs. Everything here is pinned to the ledger 9 support matrix.

## Technologies I used

Midnight (Preview network), Compact, zero-knowledge proofs, Midnight.js, the Lace DApp connector, the Midnight indexer, TypeScript, React, Vite, Docker (local proof server and Midnight network for tests), Vercel.

## How we built it

1. **Enrolment.** The employee creates a secret in the browser and hands the compliance officer only its fingerprint (the member key), once. The officer's `enrol` circuit adds it to the member registry, a Merkle tree on the ledger.
2. **Filing.** `fileReport` proves the member key is in the current registry without revealing which one; the secret stays in private witnesses. A nullifier allows one report per member per 30-day period. The report is sealed to the officer's key and the 7-day clock starts.
3. **The clock.** `acknowledge` and `closeCase` compare the officer's timestamps with the 7-day window and the 3-month feedback window, and increment public on-time or late counters.
4. **The thread.** `officerMessage` and `reporterMessage` carry encrypted questions and answers; the reporter proves authorship of the case to reply, still anonymous.
5. **The app.** A React and Vite site on Vercel serves the prover keys; reporters prove and submit through Lace, and the public counter reads the indexer with no wallet.

## What we learned

- On Midnight, deciding what is public comes first. Here the ledger holds the clock and the ciphertext, and the reporter's identity never leaves the browser.
- The hash function is a product decision: it set proving time, prover key size and how long member keys stay valid.
- Privacy can leak outside the circuit. A perfect proof still links reports if the reporter's own wallet pays the fee.
- Public accountability doesn't need public content. Counting on-time and late answers on chain is enough for an outsider to judge a channel.

## What's next for Sotto (next milestone)

Aligned with the Wave theme of real users and commercial viability, the next milestone is **pilot-ready Sotto**:

1. **Organisation-paid fees** (DUST sponsorship), so a reporter's own wallet never pays or appears on chain. Required before a real employee uses it.
2. **The officer desk in the browser, end to end**, with member keys imported from an HR export instead of typed in by hand.
3. **A pilot with one EU compliance team.** Companies with 50 or more workers must run this channel anyway; the pilot measures time to acknowledge, where reporters drop off, and what a hosted channel per organisation can be priced at.

Sotto has no users or revenue yet; the pilot is how it gets the first ones.
```
