# EVIDENCE

Each entry records a check that actually ran. If it did not run, it is not evidence: write it as a proposed check in ISSUES instead.

Format (copy for each entry, numbering upward):

    ## E-001: <what was checked>
    Date (UTC): 2026-01-01T12:00Z
    Commit: abc1234
    Environment: OS, browser or device, network, chain or model and version
    Method: exact command, steps or URL
    Result: what you observed: output, numbers, links, screenshot path
    Label: OBSERVED or DERIVED
    Limits: what this does not show

## Entries

## E-001: Compact 0.36.0 compiles a Merkle-membership + nullifier contract
Date (UTC): 2026-11-16T16:00Z
Commit: none (pre-repo; probe saved as research/probe/probe.compact)
Environment: Windows 11 Pro, WSL2 Ubuntu, compact 0.5.3, toolchain 0.36.0 (b5d9e4dfc 2026-11-03)
Method: official installer (compact-installer.sh), `compact update 0.36.0`, `compact compile probe.compact out`
Result: "Compiling 2 circuits"; real 10.8s; produced out/contract/index.js, out/keys/{enroll,fileReport}.{prover,verifier}, out/zkir/*.zkir. Probe uses HistoricMerkleTree<16,Bytes<32>>, Set<Bytes<32>>, Counter, two witnesses, persistentHash, merkleTreePathRoot, checkRoot.
Label: OBSERVED
Limits: Compile only. No runtime execution, no proof generated, no transaction; enroll is unrestricted in the probe.

## E-002: Event and network research
Date (UTC): 2026-11-16T15:50Z
Commit: none
Environment: web
Method: program page (pasted by the user); AKINDO countdown read by the user ("13Days 23:14" at about 15:46Z); docs.midnight.network networks-and-environments, installation, support matrix, windows-compact-setup; github.com/thirdbase1/buildathon-radar data/midnight.json; prior-art pages (depapp/midnight-whistleblower, Decrypt on Vera Report, The Block on StealthNote)
Result: deadline about 2026-11-30T15:00Z; ledger 9 matrix; preview has Midnight-hosted RPC/indexer and a faucet; 159 Wave-1 submissions (snapshot 2026-09-23); 2 whistleblowing matches in Wave 1; depapp repo uses MockOnChainAdapter (mock tx hashes)
Label: DERIVED
Limits: Deadline derived from a countdown, not a stated timestamp; the scrape is stale and has no Wave 2 or 3 data.

## E-003: Sotto contract v1 simulator suite passes
Date (UTC): 2026-11-17T23:08Z
Commit: 4569712 plus uncommitted src/crypto.ts and src/test/crypto.sim.test.ts (committed right after this entry)
Environment: WSL2 Ubuntu, Node 22.23.5, npm 11.21.2, compact 0.36.0 (--skip-zk), vitest 5.1.0, @midnight-ntwrk/midnight-js-protocol 5.0.0
Method: `npm run compile:fast && npm run test:sim` via scripts/wsl-run.sh
Result: 2 files, 28 tests passed in 15.4s. sotto.sim.test.ts 24 (registry 5, filing 10, response clock 5, thread 4); crypto.sim.test.ts 4. Includes: non-member, lying witness, revoked member with replayed stale path, double report per period, timestamp slack, non-officer guards, assertNotInPublicState for every member secret and the officer secret, and no member key in case records.
Label: OBSERVED
Limits: In-memory runtime only: no proofs, no network, no fees. Block time is simulated with Sim.at().

## E-004: Demo path runs end to end on the local devnet with real proofs
Date (UTC): 2026-11-18T00:20Z
Commit: 071abdc plus uncommitted src/test/sotto.test.ts and src/providers.ts rename (committed right after this entry)
Environment: WSL2 Ubuntu, Docker 28.5.1; images midnight-node 2.1.101, indexer-standalone 4.4.101, proof-server 9.0.0 (undeployed network); compact 0.36.0 full compile (7 circuits, 36.8s); midnight-js 5.0.0, wallet-sdk 2.0.0, testkit-js 5.0.0
Method: `docker compose up -d --wait`, then `LOG_LEVEL=warn npm run test:local` (src/test/sotto.test.ts)
Result: 6/6 passed in 213s of test time: deploy (17.0s); enrol 3 members (70.2s); member files a sealed report from a different wallet, officer decrypts it from the indexer (29.4s); duplicate report in the same period rejected; acknowledge + officer question + anonymous reporter answer, ackOnTime=1, messageCount=3, reporter decrypts the question (70.5s); revoked member rejected (22.9s).
Label: OBSERVED
Limits: Local undeployed network, not Preview. Rejection tests assert that the call throws, not which assert fired (the sim suite E-003 checks messages). Fees are paid by test wallets, not sponsored.

## E-005: UI builds and Vercel serves it with the prover keys
Date (UTC): 2026-11-18T12:46Z
Commit: 58bdc30 plus uncommitted ui/tsconfig.json and the vite-plugin-top-level-await override in package.json
Environment: WSL2 native copy (~/build/sotto, npm install 53s), vite 6.4.4; Vercel CLI 65.15.0, account owolabenjade, static deploy of ui/dist (134 MB)
Method: `npx tsc --noEmit -p ui` (clean); `npm run ui:build` (built in 21.8s after pinning @swc/core 1.15.47); `vercel deploy --yes --prod` from a folder holding ui/dist; curl of /, /keys/fileReport.prover, /compiler/contract-manifest.json
Result: 200 for all three; fileReport.prover served with 45,098,477 bytes (same as the compiled file); production alias https://sotto-ivory.vercel.app, no deployment protection on the alias.
Label: OBSERVED
Limits: Page load only; no contract address in this build, no browser render checked, no Lace interaction.

## E-006: EU Whistleblowing Directive thresholds and deadlines, verbatim
Date (UTC): 2026-11-18T13:05Z
Commit: fa8cbc7
Environment: web; EUR-Lex returned HTTP 202 with an empty body to scripted requests, so the text was read from legislation.gov.uk's copy of the directive as adopted
Method: curl https://www.legislation.gov.uk/eudr/2019/1937/chapter/II/data.htm?view=plain and extract Articles 8 and 9
Result: Art. 8(3): "Paragraph 1 shall apply to legal entities in the private sector with 50 or more workers." Art. 9(1)(b): "acknowledgment of receipt of the report to the reporting person within seven days of that receipt;" Art. 9(1)(f): "a reasonable timeframe to provide feedback, not exceeding three months from the acknowledgment of receipt or, if no acknowledgement was sent to the reporting person, three months from the expiry of the seven-day period after the report was made;"
Label: DERIVED
Limits: legislation.gov.uk is an official UK copy of the EU text, not EUR-Lex itself. National transpositions can differ (calendar vs working days, thresholds for public bodies). Consequence: the contract's feedback clock was counting from the report; fixed to count from the acknowledgement (E-007).

## E-007: Feedback clock follows Art. 9(1)(f); simulator suite 30/30
Date (UTC): 2026-11-18T13:08Z
Commit: fa8cbc7 plus uncommitted contract/sotto.compact closeCase change and two new tests
Environment: WSL2 native copy (~/build/sotto), compact 0.36.0 --skip-zk, vitest 5.1.0
Method: `npm run compile:fast && npm run test:sim`
Result: 2 files, 30 tests passed. New: "starts the feedback clock at the acknowledgement" (closed at ack + 90d - 60s counts on time although it is past opened + 90d); "starts the feedback clock at day 7 when the acknowledgement was late" (one on time, one late). Full compile with keys afterwards: 18.0s, 14 key files.
Label: OBSERVED
Limits: Simulator only; the devnet suite (E-004) ran against the previous contract and has not been rerun on this one.

## E-008: Sotto runs on Midnight Preview; public page reads it with no wallet
Date (UTC): 2026-11-18T13:14Z
Commit: 40f8db4 plus uncommitted ui headline fix and deployments/preview.json (committed right after this entry)
Environment: Midnight Preview (rpc.preview.midnight.network, indexer api/v4), proof server 9.0.0 local, WSL native copy, contract compiled with Compact 0.36.0 including the Art. 9(1)(f) fix (E-007). Browser: Chrome via the claude-in-chrome extension, dark scheme, 1272 px wide.
Method: `MIDNIGHT_NETWORK=preview npx vite-node scripts/preview-setup.ts` (officer wallet ALICE, members' fee wallet BOB, both funded from the Preview faucet); indexer GraphQL contractAction query; open https://sotto-ivory.vercel.app/ and read the page.
Result: Deployed at 0b0a90a00567eb69d1a8338e396a283c3d0a98e47067ec7824c818bf5deb17a1 (deploy tx 2ef2562236382c1631fd268cdccc9c41b85cc1946c1610cf49737f52401a2d22, block 165240). Enrolled 5 members; member 3 filed a sealed report from the BOB wallet: case 655f2b093d4669ed94c3a2691218b694400136a9880a40299aef78a98fce74b0; ledger enrolled=5, cases=1. The page shows "Reports received 1", the case "due in 7 days, Awaiting acknowledgement", and the public/never-public section; console showed no errors after load.
Label: OBSERVED
Limits: First run failed with "Failed to connect to Proof Server" because Docker Desktop had closed (no deploy happened); rerun succeeded. Browser filing via Lace not yet tested. Fees for the demo report were paid by a script wallet, not sponsored.

## E-009: A report filed through Lace in a real browser on Preview, read and answered by the officer
Date (UTC): 2026-11-19T10:45Z
Commit: 7a09dbc (deployed UI) plus uncommitted scripts/officer.ts ask/close commands
Environment: The human's own browser with Lace on Midnight Preview, local proof server 9.0.0 in Docker; site https://sotto-ivory.vercel.app (build from 7a09dbc); officer actions via scripts/officer.ts in the WSL native copy
Method: Human created a credential on /#/report and sent only the member key; officer enrolled it (`officer.ts enrol eb431298…d66496`, members 5 to 6). Human filed a report with "Seal and file report"; screenshots show the steps "Lace is generating the zero-knowledge proof… · 69s" and "Accepted. Reading the updated ledger · 165s", then case 4e3e69…9664 "Awaiting acknowledgement, due in 7 days". Officer ran `officer.ts cases`, `ack`, `ask`.
Result: Officer decrypted the browser-sealed text from the ledger: "Overtime hours on the loading dock are recorded as breaks." Case 4e3e698b830b1fc0f765df9e0b2b2395799d904c141aae3138b35b8184509664 acknowledged (64.5s run) and message 1 sent sealed to the case's reporter box.
Label: OBSERVED (browser side from the human's screenshots; officer side run here)
Limits: First attempt failed at wallet discovery ("No Midnight wallet found"); fixed in 7a09dbc by matching the connector API major version and rdns, as the Midnight docs describe. The reporter's own Lace wallet paid the fee (I-012). Which proof path Lace used (its own getProvingProvider or the localhost fallback) was not logged. Lace version not recorded.

## E-010: transientHash shrinks circuits 4-12x; devnet end to end 6/6 on the new contract
Date (UTC): 2026-11-19T11:30Z
Commit: d4f68c7 plus uncommitted contract/sotto.compact hash swap (committed right after this entry)
Environment: WSL2 native copy, compact 0.36.0 full compile, local devnet (node 2.1.101, indexer 4.4.101, proof server 9.0.0), same machine as E-004
Method: research/hash-probe/sotto-transient.compact (persistentHash replaced by transientHash, output cast to Bytes<32>) compiled; prover key sizes compared with research/hash-probe/compare-keys.sh; then `npm run test:sim` and `docker compose down && docker compose up -d --wait && npm run test:local`
Result: prover keys, persistent vs transient: fileReport 45,098,477 vs 11,281,849 bytes; reporterMessage 11,278,989 vs 1,774,643; officerMessage 11,279,059 vs 1,774,715; acknowledge 11,278,654 vs 889,587; closeCase 11,278,890 vs 889,823; enrol and revoke unchanged (about 11.28 MB, Merkle tree hashing). Simulator 30/30. Devnet 6/6 in 200.6s: deploy 16.7s, enrol 3 members 78.7s, file report 26.8s (E-004: 29.4s), acknowledge + question + reply 56.2s (E-004: 70.5s), revoked member rejected 20.2s.
Label: OBSERVED
Limits: One run each, so the timing differences are indicative, not statistically tested. Wall time includes wallet fee proofs, submission and block waits, which the hash swap does not change. The first devnet attempt failed at deploy with "Invalid Transaction: Custom error: 171" on a chain left running since 2026-11-18; a fresh chain passed. transientHash is not guaranteed stable across compiler versions.

## E-011: Live counter on Preview read with no wallet; cold first load is slow
Date (UTC): 2026-11-30T09:03Z and 09:17Z
Commit: 061bfa4 (site build deployed 2026-11-19)
Environment: https://sotto-ivory.vercel.app, contract 078fa4f3…9814624 on Midnight Preview. (a) The human's Chrome via the claude-in-chrome extension, warm cache. (b) A fresh Chrome profile driven over CDP (.video/shoot.mjs, local only), 1440x810 at 4/3 scale, headless and headful.
Method: Open the counter, read the page text; in (b) capture /#/clock, /#/report and /#/officer after waiting.
Result: Counter: 2 reports received, 1 of 1 acknowledged within 7 days, 1 overdue now, 6 current members. Cases: dfdd0c…e619 received Nov 19 12:34 PM, acknowledged after 16 min, feedback due Feb 17, ON TIME; 0e0ea7…f838 received Nov 19 12:07 PM, 4 days overdue, DELAYED. In (b) the page still showed "Warming up the counter" at 15 s and 30 s (three attempts, headless and headful, no console errors or failed requests logged), and was lit when read at 90 s.
Label: OBSERVED
Limits: The cold-load cause (runtime download or indexer latency) was not isolated; one network, one machine. Who filed the two cases on this contract was not recorded at the time (E-009 was on the first contract 0b0a90a0…).

## E-012: Final pre-submission check; demo video public on YouTube
Date (UTC): 2026-11-30T12:40Z
Commit: 04c8aea plus the README video link (pushed in the commit that adds this entry)
Environment: Windows 11, Node 22, hackathon skill presubmit.mjs with --online; curl with a browser user agent.
Method: `node presubmit.mjs --dir . --online`; YouTube oEmbed for https://youtu.be/qERrBKdCIKI; curl the two links presubmit could not confirm.
Result: 0 errors, 5 warnings. Video reachable logged out (oEmbed title "Sotto demo", unlisted upload of .video/sotto-demo.mp4, 2:39). Warnings: midnight.network and docs.midnight.network answer 429 to scripted requests (also with a browser user agent); the two uncommitted files were the edits this commit adds; C-011 and C-017 are planned and worded as plans.
Label: OBSERVED
Limits: oEmbed proves the video is public or unlisted, not that it plays to the end; the two 429 links were not opened in a browser. The live site was not reloaded in this run (last read E-011).
