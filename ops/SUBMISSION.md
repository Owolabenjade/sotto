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
