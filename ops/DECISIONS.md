# DECISIONS

Append only. To change a decision, add a new entry that supersedes it and mark the old one `superseded by D-00N`.

## D-001: Adopt the Foundation operating files
Date (UTC): 2026-11-16T16:19Z
Status: accepted
Context: The build is timeboxed and agents lose context between sessions.
Decision: The repository carries current truth in ops/, and every session follows the protocol in AGENTS.md.
Alternatives: Rely on chat history, or keep one notes file.
Consequences: Each session spends about 15 minutes on boot and handoff. Any agent can continue from the files.

## D-002: Build Sotto (verified-insider tip line), not a sealed-bid tender or rent screening
Date (UTC): 2026-11-16T16:10Z
Status: accepted (Gate A, human pick)
Context: 14 days, solo; rubric weights Engineering 40 and QA 15. Scores: insider tip line 4.30 (4.15 after the prior-art rescore), sealed-bid tender 4.15, rent screening 3.60.
Decision: Build A. Angle against prior art: fully on-chain on Preview (depapp's is mocked), a two-way anonymous case thread, and a public response clock on the ledger.
Alternatives: sealed-bid tender (hard to prove the lowest bid without losers revealing); rent screening (identity theme saturated, about 22 Wave-1 entries).
Consequences: Must show real transactions; must address fee-payer linkage honestly.

## D-003: Name Sotto; thesis and tagline locked (Gate B)
Date (UTC): 2026-11-16T16:18Z
Status: accepted (human)
Context: Shortlist Sotto, Firsthand, Confidant; web search found no whistleblowing product with these names.
Decision: Sotto. Tagline: "Anonymous insider reports, with a response clock anyone can verify."
Alternatives: Firsthand, Confidant. Rejected: Hushline (taken), Canary, Whistle.
Consequences: The thesis is C-001.

## D-004: Wave 3 deadline taken as 2026-11-30T15:00Z
Date (UTC): 2026-11-16T15:50Z
Status: accepted
Context: The program page gave conflicting Wave 3 dates (Nov 16 in Rules, Nov 30 in Program Structure). The AKINDO countdown read by the user settles it.
Decision: Deadline 2026-11-30T15:00Z (= 2026-12-01 00:00 JST, INFERRED). Re-read the exact time on AKINDO before the Submitted gate.
Alternatives: none.
Consequences: Submitted gate set about 27 hours before.

## D-005: Reuse midnight-examples infrastructure; the contract and app logic are new
Date (UTC): 2026-11-17T22:30Z
Status: accepted
Context: midnight-local-dev is archived; midnight-examples (commit 9c354d6, 2026-11-14) is the maintained, ledger 9-pinned source and is Apache-2.0. Rules require the Midnight functionality to be newly developed during the Wave.
Decision: Copy harness files (src/test/sim.ts, src/wallet.ts, src/providers.ts, src/config.ts, src/deployments.ts, scripts/wait-for-dust.ts, compose.yml, ui provider wiring) with their Apache headers and a provenance line. Write contract/sotto.compact, witnesses, crypto, tests, UI and scripts from scratch.
Alternatives: Write the wallet and provider plumbing from scratch (days of work, no judging value); fork the voting example (would read as a fork).
Consequences: README credits midnight-examples for the harness and states which files are new.

## D-006: Host the UI as a static Vercel deployment uploaded from ui/dist
Date (UTC): 2026-11-18T12:15Z
Status: accepted
Context: The page must serve the compiled prover keys (108 MB, largest 45 MB) for Lace to prove. Vercel cannot run the Compact compiler, and committing generated keys bloats the repo.
Decision: Build in WSL (`npm run ui:build`), deploy `ui/dist` with the Vercel CLI (account owolabenjade, logged in).
Alternatives: commit contract/managed and build on Vercel (leaderboard's approach); GitHub Pages; Cloudflare Pages (25 MB per-file limit rules it out).
Consequences: Redeploys are manual; record each deployed commit in EVIDENCE. Upload size limits on Vercel are UNKNOWN until the first deploy.

## D-007: Use transientHash for every Sotto identifier
Date (UTC): 2026-11-19T11:30Z
Status: accepted
Context: The human asked to shorten proving time; a browser filing took about 165s. persistentHash is SHA-256 inside the circuit.
Decision: officerKey, memberKey, caseNullifier, reporterTag and messageKey use transientHash (E-010).
Alternatives: keep persistentHash (stable across compiler upgrades, 4-12x larger circuits); reduce Merkle depth (caps the registry below 1,024 members).
Consequences: Member keys and case ids are only valid for contracts compiled with the same toolchain; a compiler upgrade means re-enrolment. Preview redeployed; existing members re-register.

## D-008: Ship the Wave 3 video as narrated stills of the live site, without the officer desk
Date (UTC): 2026-11-30T09:45Z
Status: superseded by D-009
Context: Deadline 2026-11-30T15:00Z, video not yet recorded. The human asked the agent to make it with the human's ElevenLabs voice. Headless capture of the live site works after a cold load of about 90 s (E-011). Showing the officer desk with cases opened would mean loading the demo officer keys into a page, which the human declined for this session.
Decision: A 3:09 video of real 1080p captures of the live site (counter, cases, report, officer pages) and deck slides, narrated with ElevenLabs voice "Daniel" (premade), assembled with ffmpeg; captions as SRT. Every spoken claim maps to a CLAIMS row. The officer page is shown without keys.
Alternatives: The human screen-records with their own voice (most personal, costs the human 30-45 min); Creative Claw cloud render (credits, more steps); load officer keys on a localhost copy (declined).
Consequences: The video shows the officer desk only as its entry screen; officer actions are described, and proved in E-009 and the devnet run. The narration voice is synthetic, which the YouTube description says.

## D-009: Video is a screen recording of the live product, narrated by a young Nigerian male voice
Date (UTC): 2026-11-30T10:45Z
Status: accepted (supersedes D-008)
Context: The human asked for a demo of the product instead of slides and stills, and for a Nigerian voice from a young man.
Decision: Record the live site in a real Chrome window over CDP (Page.startScreencast, 1920x1080, scripted cursor, clicks and scrolls; .video/record.mjs), paced to narration from ElevenLabs voice "Dayo - Clear, Direct and Natural" (Nigerian, young, male). Scenes: live counter, cases, credential creation on Report, officer desk, the fileReport circuit and the evidence log on GitHub, counter again; one 4 s end card. 2:39.
Alternatives: Keep D-008's stills (rejected by the human); film filing through Lace (needs the human's wallet unlock and approval).
Consequences: Filing through Lace is described and cited (E-009), not shown on screen. The credential created on camera is a throwaway in a temporary browser profile, never registered. Screencast frames arrive at 15 to 21 fps during motion.
