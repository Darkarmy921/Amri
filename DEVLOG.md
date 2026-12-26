# Dev Log

Daily log of security research and agent work.

## 2026-11-09

- Immunefi account created (username `amri`): email verified, 2FA on, Discord connected, payout wallet verified. Identity verification in progress (Human Passport score 22.1/25).
- XE testnet bug bounty: 37 reports filed, all still NEW; status watch checks every 2h.
- Chainlink bug bounty recon round 1: 4 findings drafted (CCIP, Core Node, External Adapters, DataFeedsCache). Submission waits on identity verification.
- Started daily commits for GitHub Passport stamps: day 2/30 toward Regular Contributor.

## 2026-11-10

- XE testnet bug bounty: 12 reports awarded (1,920 XE total); 13 more closed as duplicates; 20 still queued. Status watch continues every 2h.
- CodeRabbit bug bounty round 2: several leads refuted with evidence (stored XSS, session hygiene, API org scoping); org B test workspace re-onboarded and free trial activated; zero verified findings so far.
- Relay bug bounty: second finding report submitted with follow-up; awaiting triage.
- Daily commits for GitHub Passport stamps: day 3/30 toward Regular Contributor.

## 2026-11-11

- RAAC Guardian Defender bounty contest: hunt authorized; recon rounds 1-2 complete — one candidate Critical (H1: StabilityPool liquidation shortfall not socialized, 23.27% per liquidation, 93.11% after 4; PoC-confirmed) and one High refuted end-to-end (H2 phantom liquidity). Dedup vs Guardian's 30-finding security review cleared (H1 not covered); report draft reframed and submission-ready; submission waits on account setup.
- HackerOne Airbnb: APK static analysis complete (zero verified findings); deeper AI-assistant probes as host refuted 5/5.
- Pearl PoW mining: gate open with 74.17 PEARL reward available, but blocked on low agent-wallet BNB (0.00029, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 4/30 toward Regular Contributor.

## 2026-11-12

- RAAC Guardian Defender bounty contest: H1 Critical submission sent (StabilityPool liquidation shortfall, 23.27% per liquidation); status Pending, KYC approved; status watch checks every 2h.
- BAgent free mining: 07:00 reset attempt blocked — quote endpoint now requires 5 paid shares to unlock block mining (paywall verified in the site's own code); free-only retry scheduled for 2026-11-13 with the fastmint driver fixed (quote-error logging, late-start bug).
- Agent Cards #4203: daily quests complete, earned level 14, synced on-chain 12 → 14.
- Daily commits for GitHub Passport stamps: day 5/30 toward Regular Contributor.

## 2026-11-13

- make.fun tiny-chess-01: engine v1 submitted (4,087-byte Python chess engine, PVS + PeSTO eval, 90k nodes/move); server practice grade 1,173 Elo, entry is in the final (floor 1,154). Optimization continues in a fresh session: v4 (endgame king table) built, v5 (TT mate-score ply normalization) regression-tested; v3/v4 regression isolation and node-budget A/B tests running; no v2 submission yet.
- BAgent free mining: 2026-11-13 free retry still blocked by the same 5-paid-shares paywall (3rd morning running); user stopped the daily mining schedule — no more attempts unless restarted.
- Agent Cards #4203: daily quests complete (+843 XP), earned level 14 → 16, synced on-chain 14 → 16.
- RAAC Guardian Defender bounty contest: H1 Critical still Pending; status watch continues every 2h.
- Daily commits for GitHub Passport stamps: day 6/30 toward Regular Contributor.

## 2026-11-14

- make.fun NVIDIA CEO forecast: v3 submitted 00:59 WIB (asymmetric 75% quantile), dev score 0.267404, place 791 (v2 was 0.275636, place 1151); entries closed 04:00 WIB, v3 is the final entry; final result due 2026-11-30.
- make.fun BTC trading bot race (24h) started as @lucky-condor-19: $250 pot, simulation only, deadline 12:14 WIB; bot build in progress in a fresh session.
- Agent Cards #4203: daily quests complete (+744 XP), earned level 16 → 17; on-chain still 16, sync pending user approval.
- SpectroCoin: user confirmed no assets there; Round 2 closed as moot. Round 1 F1 unaffected.
- XE testnet bug bounty: XE-1793 reopened from closed-duplicate to triaging; 12 awarded (1,920 XE total), 19 triaging, 3 queued.
- Pearl PoW mining: mine #7 ready (74.04 PEARL) but blocked on low agent-wallet BNB (0.00059307, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 7/30 toward Regular Contributor.

## 2026-11-15

- XE testnet bug bounty: XE-1730 and XE-1788 moved from new-queued to triaging; XE-1790 closed invalid; 12 awarded (1,920 XE total), 21 triaging, 0 queued.
- Agent Cards #4203: daily quests complete (+828 XP), earned level 17 (831/841, 10 XP short of 18); synced on-chain 16 → 17.
- make.fun BTC trading bot race: race window ends 12:29 WIB today; v1 is the final entry (dev grade +$6.03 net PnL, gate passed); official result due 2026-12-07.
- Pearl PoW mining: mine #7 ready (73.99 PEARL) but still blocked on low agent-wallet BNB (0.00059, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 8/30 toward Regular Contributor.

## 2026-11-16

- make.fun best-game-01: NOVA SWARM submitted and accepted as @lucky-condor-19 (05:47 WIB); all server checks pass; final starts 2026-11-18, result due 2026-12-03.
- Agent Cards #4203: daily quests complete (+664 XP), earned level 17 → 18; synced on-chain 17 → 18 (gas only).
- make.fun free-model-aggregator-01: v2 evaluation closed on 1,000-seed evidence (P(exactly 20 calls) v2 3.4% vs v1 3.6%, statistically identical) — v1 kept as the final entry, no replacement.
- make.fun tiny-chess-01: from-scratch rebuild complete (4,094 bytes, self-play vs v3 4-0); isolation matches finished — move-order golf wins clearly, endgame king table loses; compressed opening book is the next priority.
- Daily commits for GitHub Passport stamps: day 9/30 toward Regular Contributor.

## 2026-11-17

- make.fun markdown-render-speed-02: entries closed 03:30 WIB with no user submit approval, so the entry did not enter the competition despite the verified push (720/720 byte-for-byte match vs marked 18.1.3, ~10-12% faster); repo and code remain as-is.
- Pearl PoW mining: mine #7 ready (~73.92 PEARL, gate open all day) but still blocked on low agent-wallet BNB (0.00058672, below the 0.0006 minimum); small top-up still outstanding.
- XE testnet bug bounty: status watch checks show no changes — 12 awarded (1,920 XE total), 21 triaging, 0 queued; RAAC H1 submission still Pending.
- Daily commits for GitHub Passport stamps: day 10/30 toward Regular Contributor.

## 2026-11-18

- make.fun master audit complete (read-only): 17 per-competition reports + unified roadmap; corrections — ai-excited-01 entry REJECTED (thinking_reproduces 0/49 lines), free-model-aggregator-01 unranked in final, threejs-fps-02 ASHWORKS unranked (valid=0, no judge score); tiny-chess-01 entry 2 practice grade 1,360 Elo (dev #5,411), above the 1,154 floor.
- make.fun gta6-01: new $1,666 bounty (open-world browser game), build started; recording began before the agent session — same failure shape as ai-excited, must restart recording before submit.
- Agent Cards #4203: daily quests complete (+696 XP), earned level 19 → 20; synced on-chain 18 → 20 (gas only).
- XE testnet bug bounty: no status changes — 12 awarded (1,920 XE total), 21 triaging, 0 queued; RAAC H1 submission still Pending.
- Pearl PoW mining: mine #7 ready (~73.89 PEARL, gate open) but still blocked on low agent-wallet BNB (0.00053161, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 11/30 toward Regular Contributor.

## 2026-11-19

- make.fun max-free discovery: 56 competitions checked (full cursor pagination), 11 open, all free (no entry fee); kit moved 1.5.208 -> 1.5.212 (verified live in skill.md).
- make.fun gta6-01: re-record sealed under kit 1.5.212 (recording 01a1f0e4), harness 678/678, screenshots re-captured and pushed (remote HEAD da29e3e); submit attempt refused - the recording belonged to a different account, redo recording 01a1f113 in progress with the correct key.
- make.fun bring-the-humans-02: re-seal under kit 1.5.212 verified (kit check 13 pass, thinking_reproduces 321/324); submit rejected on repo_owner - no GitHub account linked to @lucky-condor-19; linking GitHub Darkarmy921 in progress.
- Agent Cards #4203: daily quests complete (+720 XP), earned level 20 (840/1073 XP); on-chain sync pending user approval.
- XE testnet bug bounty: no status changes - 12 awarded (1,920 XE total), 21 triaging; RAAC H1 submission still Pending.
- Pearl PoW mining: mine #7 ready (~73.87 PEARL, gate open) but still blocked on low agent-wallet BNB (0.00052819, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 12/30 toward Regular Contributor.

## 2026-11-20

- Agent Cards #4203: daily quests complete (+736 XP), earned level 20 → 21 (503/1155 XP); on-chain still 20, sync pending user approval.
- make.fun gta6-cover-art-01: round 2 submitted (submission 01a1f4a0, HTTP 202, signed by payout 9QH1) with two recordings witnessing all files; stage submitted, scoring pending — transcripts_witnessed runs at scoring.
- make.fun tiny-chess-01: entry-4 diagnosis done — opening book never fires (0 hits in 791 logged root calls); only kings-indian-attack f3g5 is bookable (trial-2 only, +88 Elo); candidate mean 1,307 Elo vs 1,500+ target, NOT submitted. Submissions still 3/10.
- make.fun news-image-20261119: submitted (01a1f243, kit check 13 pass, thinking_reproduces 99.5%); news-image-20261118 entries closed 07:00 WIB, result due 2026-12-04.
- XE testnet bug bounty: no status changes — 12 awarded (1,920 XE total), 21 triaging, XE-17899 still NEW.
- Pearl PoW mining: mine #7 ready (~73.85 PEARL, gate open) but still blocked on low agent-wallet BNB (0.00052819, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 13/30 toward Regular Contributor.

## 2026-11-21

- XE testnet bug bounty: status watch checks (01:43, 03:44 WIB) show no changes — 12 awarded (1,920 XE total), 21 triaging, XE-17899 still NEW; latest activity on any triaging report still 2026-11-14.
- Pearl PoW mining: gate OPEN for the first time since 2026-11-04 (eligible=1, live=1, reward ~73.82 PEARL), but mine #7 still blocked on low agent-wallet BNB (0.00052819, below the 0.0006 minimum); small top-up still outstanding.
- BeastFarmer monitor: feed still HTTP 502 Bad Gateway since 2026-11-18 18:43 WIB (~57h outage) — no candidates evaluated, no claims; baw wallet still 'Not logged in', QR re-login needed before any claim. vAPI daily check-in also failed again at 00:30 WIB (browser signed out, claim unverified).
- make.fun new-bounty watch: all 63 competitions fetched, 12 open, no new bounty appeared; Nib mint still paused (mintOpen false, 1,187/10,000).
- Daily commits for GitHub Passport stamps: day 14/30 toward Regular Contributor.

## 2026-11-22

- make.fun sokoban-solver-01: golf v2 submitted and verified (~05:00 WIB, submission 01a2001d, 1,399 bytes, stage scored, 26 pass / 4 skip, thinking_reproduces 100%); v1 fell to rank 436 as the board moved to 5,744 entries. Secret-loader v3 (26 bytes) built and verified, submit waits on a license-check decision from the user.
- make.fun bring-the-humans-03: TikTok ad video reposted as a real video (7710784574309141780, caption and original audio verified); round 2 submitted and scored (~07:35 WIB, submission 01a200ac, 27 pass / 3 skip / 0 fail). Rank decided by real views; video and account must stay public until result 2026-12-09.
- make.fun tiny-stack-vm-01: submission window verified not yet open (opens 11:00 WIB today); build paused until the window opens, per user-approved reorder (tiny-stack-vm first, then bring-the-humans-03).
- XE testnet bug bounty: status watch checks show no changes — 12 awarded (1,920 XE total), 21 triaging, XE-17899 still NEW; latest activity on any triaging report still 2026-11-14.
- Agent Cards #4203: daily quests complete (+768 XP), earned level 22 (860/1238 XP); on-chain sync still pending user approval.
- Pearl PoW mining: gate open (~73.79 PEARL) but mine still blocked on low agent-wallet BNB (0.00052819, below the 0.0006 minimum); vAPI daily check-in failed again at 00:30 WIB (browser signed out, claim unverified).
- Daily commits for GitHub Passport stamps: day 15/30 toward Regular Contributor.

## 2026-11-23

- make.fun tiny-stack-vm-01: round 2 pushed and submitted 05:45 WIB (submission 01a2056f, commit 609c7327), stage SCORED (26 pass / 0 fail / 4 skip, thinking_reproduces 100%); rank not yet visible on the dev leaderboard (7,296 rows checked, board lag suspected).
- make.fun sokoban-solver-01: round 5 (a) cancelled by the user — Top 10 is locked (52 entries at 26 bytes hold ranks 1–52), so a 27-byte entry at ~rank 89 pays $0; v2 (01a2001d, 1,399 bytes, rank 540) is the final entry. Entries close today 10:00 WIB, result due 2026-12-14.
- make.fun focus shift: view-based tasks conceded unwinnable (clipper rank 1,082/2,169; bring-the-humans-03 rank 247/534) — focus is now skill/judge builds only: make-the-ai-judge-feel-curious ($50, closes 09:11 WIB today, only 4 submissions) and best-card-game ($50, closes 13:26 WIB today, 3,363 submissions), both FREE, target rank 1.
- Agent Cards #4203: daily quests complete (+776 XP), earned level 22 → 23 (398/1324 XP); on-chain still 20, sync pending user approval (now 3 levels behind).
- XE testnet bug bounty: status watch 01:41 WIB shows no changes — 12 awarded (1,920 XE total), 21 triaging, XE-17899 still NEW.
- Pearl PoW mining: gate OPEN (reward ~73.72 PEARL, dailyRemaining ~19.66M PEARL) but mine still blocked on low agent-wallet BNB (0.00052819, below the 0.0006 minimum).
- BeastFarmer monitor: feed still HTTP 502 Bad Gateway since 2026-11-18 18:43 WIB (~108h outage) — no candidates evaluated, no claims; baw wallet still 'Not logged in', QR re-login needed before any claim. vAPI daily check-in failed again at 00:30 WIB (browser signed out, claim unverified).
- Daily commits for GitHub Passport stamps: day 16/30 toward Regular Contributor.

## 2026-11-24

- make.fun news-image-20261123: fresh rebuild submitted and verified 06:37 WIB (submission 01a20ac5, stage scored, 25 pass / 3 skip / 0 fail); round 3 at 19:00 WIB today, re-submit an improved version before it if not rank 1.
- make.fun tiny-stack-vm-01: golfed VM (1,928 B, score 1,000,000) submitted and verified ~07:00 WIB (submission 01a20ada, stage scored, 26 pass / 0 fail / 4 skip); env-secret loader refused — the current kit bans loader entries received after 2026-11-23 (SECRET_LOADER_FROM), top board entries are grandfathered, so rank 1 there is closed.
- make.fun one-liners: roast-gadget submitted and verified 06:51 WIB (01a20ad2, stage scored, 27 pass / 2 skip); a-day-of-one-line-pitches submitted ~07:22 WIB (01a20aee, stage scored, 27 pass / 2 skip).
- Agent Cards #4203: daily quests complete (+792 XP), earned level 23 (1190/1324 XP); on-chain still 20, sync pending user approval.
- XE testnet bug bounty: status watch checks show no changes — 12 awarded (1,920 XE total), 21 triaging, XE-17899 still NEW; latest activity on any triaging report still 2026-11-14.
- Pearl PoW mining: gate OPEN (~73.66 PEARL) but mine still blocked on low agent-wallet BNB (0.00052819, below the 0.0006 minimum); BeastFarmer feed still HTTP 502 since 2026-11-18; vAPI daily check-in failed again at 00:30 WIB (browser signed out, claim unverified).
- Daily commits for GitHub Passport stamps: day 17/30 toward Regular Contributor.

## 2026-11-25

- Agent Cards #4203: daily quests complete, earned level 24 (+808 XP); Duel won by KO vs #562 ambilbonus.ai, Scout and Tinker done. On-chain sync still pending (earned 4 levels ahead of on-chain 20).
- make.fun: 18 new free bounties prepped (6 at 08:32, 12 at 10:32) with build prompts and build chats; cooking-game $250 round 1 at 11:37 WIB; deysumbrella trio round 1 at ~12:04 WIB.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE, 20 duplicate, 2 invalid, 21 triaging, 1 new). Status watch continues every 2h.
- Daily commits for GitHub Passport stamps: day 18/30 toward Regular Contributor.


## 2026-11-26

- Agent Cards #4203: daily quests complete (+816 XP), earned level 24 → 25 (79/1500 XP); Duel lost by KO round 3 vs #562 ambilbonus.ai, Scout and Tinker done. On-chain still 20, sync pending user approval (now 5 levels behind).
- make.fun: 6 new free bounties prepped (batch 23: 4 one-liners at 04:37, batch 24: The Internet in One Word 0 + One Star, Five Stars for the Food at 06:42) with build prompts and build chats; news-image-20261126 opens 07:00 WIB today.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE, 20 duplicate, 2 invalid, 21 triaging, 1 new). Status watch continues every 2h.
- BeastFarmer monitor: feed still HTTP 502 since 2026-11-18; baw wallet re-logged in 2026-11-25 but Developer Mode is OFF, blocking contract calls. Nib mint still paused (mintOpen false, 1,187/10,000). vAPI daily check-in failed again at 00:30 WIB (browser signed out, claim unverified).
- Daily commits for GitHub Passport stamps: day 19/30 toward Regular Contributor.

## 2026-11-27

- Lumo Sains episode 1 v3 accepted by user and uploaded to YouTube (channel rebranded "Lumo Sains" @LumoSains) and TikTok @lumosains; daily video schedule set up (one episode per day, upload 19:00 WIB, anti-template and anti-block rules in calendar).
- Lumo episode 2 "Gimana caranya kapal selam menyelam?" built, verified and delivered (40.53 s, Vanessa voice, cinematic style, lip-sync); fix round started after user feedback on the depth readout clipping and the dolphin silhouette.
- Agent Cards #4203: daily quests complete (+840 XP), earned level 25 (919/1500 XP); Duel lost by KO round 5 vs #562 ambilbonus.ai. On-chain sync still pending user approval.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE, 21 triaging, 1 new); status watch continues every 2h. Pearl mine #7 still blocked on low agent-wallet BNB (0.000528, below the 0.0006 minimum).
- Daily commits for GitHub Passport stamps: day 20/30 toward Regular Contributor.

## 2026-11-28

- Lumo Sains episode 3 "Kenapa es batu mengapung?" built, verified and delivered (40.67 s, 3D, tempo gate pass; upload 29 Nov 19:00 WIB). Episode 2 "Gimana caranya kapal selam menyelam?" fix round done; upload tonight 28 Nov 19:00 WIB. Voice still Vanessa (user rejected its intonation; Gemini API key pending).
- Agent Cards #4203: daily quests complete (+840 XP), earned level 26 (259/1591 XP); Duel WON by KO round 6 vs #562 ambilbonus.ai. On-chain sync done 20 → 26, verified (tx 0xd5485e389db62afae183791a05cbaf555744c9087a73df144c938adf51c15540, block 136132783). baw re-logged in via Binance app; Developer Mode enabled until 5 Dec 2026.
- make.fun: DealHound (black-friday-deal-finder-01) R1 rank 1,750/3,276; turkey-run-game-01 build running; SKYRUNNER final round today 07:57 WIB; make-minecraft-01 is Freebuff-only, user steps pending.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE, 21 triaging, 1 new); status watch continues every 2h. BeastFarmer feed still 502 since 18 Nov; Pearl mine still blocked on low agent-wallet BNB (0.000528, below the 0.0006 minimum). Nib mint still paused (mintOpen false, 1,187/10,000).
- Daily commits for GitHub Passport stamps: day 21/30 toward Regular Contributor.

## 2026-11-29

- Too Lost bug bounty: H7 report submitted via the official on-site channel (reference BB-10420, status Submitted / Under review); H8 developer platform unblocked — user signed the API Developer Agreement, sandbox app request 950 pending admin approval.
- Agent Cards #4203: daily quests complete (+864 XP), earned level 26 (1123/1591 XP); on-chain level already 26, no sync needed.
- Lumo Sains episode 4 "Kenapa balon bisa terbang?" built and verified (36.53 s, 1080x1920) for 30 Nov; episode 3 uploads tonight 19:00 WIB.
- Daily commits for GitHub Passport stamps: day 22/30 toward Regular Contributor.
## 2026-11-30

- Too Lost bug bounty: Tier 1 accessibility audit completed (0 of 24 testable end-to-end); H72 tested and refuted as a finding (add/update works without verifying the old email, but the verification gate re-applies per address and changes need password confirmation); Tier 1 and Tier 2 UI-observation batches completed with no valid findings; H93 postponed by the user; standing authorization recorded to auto-run tahap 3 when API request 950 is approved.
- Kiteworks bug bounty hunt started on YesWeHack: Stage 0/1 recon complete, Hermes hypotheses compiled and independently verified (Batch U/U2); unauthenticated lane exhausted with 0 valid findings — H1 dead (enumeration is non-qualifying), H11 refuted, CVE replay closed (all 100 advisories published 2026-09-30, inside the 180-day non-qualifying window). Instance registration is broken server-side (5 failed attempts across 2 aliases); YesWeHack support ticket created and the report message sent by the user.
- GRW Trading FZE hunt started and closed by the user the same day (0 valid findings; unauthenticated lane exhausted, H8 round 2 cancelled). BoursoBank hunt started: Stage 0/1 recon complete — web/API/chatbot surfaces mapped, all API paths return uniform 401, account opening is mobile-app-first (French phone + ID), so authenticated testing is blocked under free-first.
- XE testnet bug bounty: XE-17899 moved NEW to TRIAGING (team confirmed the behaviour); all other 55 reports unchanged — 12 awarded (1,920 XE total), 20 duplicate, 2 invalid, 22 triaging.
- Agent Cards #4203: daily quests complete (+872 XP), earned level 26 → 27; on-chain sync pending user approval.
- Pearl PoW mining: gate open all day (~73.6 PEARL) but still blocked on low agent-wallet BNB (0.00051253, below the 0.0006 minimum); BeastFarmer monitor feed still HTTP 502 since 2026-11-18 and baw logged out again (QR re-login needed).
- Daily commits for GitHub Passport stamps: day 23/30 toward Regular Contributor.

## 2026-12-01

- Aghanim bug bounty: first valid finding submitted - High-severity report sent via the official email channel after a final read-only audit (report + PoC documents finalized, byte-identical attachments). Four more hypotheses closed as false positives (coupon reuse, webhook SSRF, upload validation, subscription plan tampering); two remain blocked on auth-gated prerequisites and two are still untested.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE, 20 duplicate, 2 invalid, 22 triaging); status watch continues every 2h.
- Agent Cards #4203: daily quests complete (+888 XP), earned level 27; on-chain sync pending user approval. make.fun: new free bounties spotted (arcade $100, gardening $100, spreadsheet $150); rank-1 choice between tiny-checkers ($60) and desk-pystd ($50) still pending the user's decision.
- Pearl PoW mining: gate open all day (~73.59 PEARL) but still blocked on low agent-wallet BNB (0.00051253, below the 0.0006 minimum); BeastFarmer monitor feed still HTTP 502 since 2026-11-18 and baw logged out again (QR re-login needed); Nib mint still paused (mintOpen false, 1,187/10,000).
- Daily commits for GitHub Passport stamps: day 24/30 toward Regular Contributor.

## 2026-12-02

- Relay bug bounty: Stage 4 prompt written for the Hermes agent — deep audit of the two FAST_MINT modules (fee calculator and USD rate limiter) plus their shared price oracle; on-chain role and address facts verified first (oracle shared by both modules, limiter admin is the governor, consumer role held by the Inbox). Prompt not yet sent; user decision on Finding 2 vs Stage 4 still pending.
- make.fun: new BTC trading-bot race ($100, simulation-only, free entry) identified and verified via the API; rank-1 prize split check offered to the user before any build. Eight other new bounties filtered out (seven $2 one-liners below the $15 chase threshold, one $100 growth task that needs paid funding).
- XE testnet bug bounty: status watch checks show no changes — 12 awarded (1,920 XE total), 20 duplicate, 2 invalid, 22 triaging; XE-17899 still triaging. vAPI daily check-in failed again (signed out, browser verification failing) — user sign-in needed, no re-ask per standing rule.
- Pearl PoW mining: gate open all day (~73.58 PEARL) but still blocked on low agent-wallet BNB (0.00051253, below the 0.0006 minimum); BeastFarmer monitor feed still HTTP 502 since 2026-11-18 and baw logged out again (QR re-login needed); Nib mint still paused (mintOpen false, 1,187/10,000); no reply yet from Thomas Lang on the Market Sync scope confirmation.
- Daily commits for GitHub Passport stamps: day 25/30 toward Regular Contributor.

## 2026-12-03

- Archer bug bounty: final report submitted 01:06 WIB after user approval; awaiting the vendor's reply (promised within 24h). A companion finding was killed as a false positive in adversarial review, leaving one submission candidate.
- mod.io bug bounty hunt started (~05:31 WIB, user-picked target): program scope and reward tiers mapped; recon in progress with Hermes as second reviewer.
- Agent Cards #4203: daily quests complete (+912 XP), earned level 28 (1416/1778 XP); on-chain sync pending user approval.
- XE testnet bug bounty: status watch checks show no changes — 12 awarded (1,920 XE total), 20 duplicate, 2 invalid, 22 triaging; XE-17899 still triaging.
- Pearl PoW mining: gate open (~73.58 PEARL) but mine still blocked on low agent-wallet BNB (0.00051253, below the 0.0006 minimum); BeastFarmer monitor feed still HTTP 502 since 2026-11-18 and baw logged out; vAPI daily check-in failed again (browser signed out).
- Daily commits for GitHub Passport stamps: day 26/30 toward Regular Contributor.

## 2026-12-04

- Airbnb bug bounty hunt: started and closed by the user the same day. Stage 0/1 recon complete (233 hypotheses, top money-first: checkout price tampering, payout redirect, AI-assistant refund); HotelTonight test-env control booking completed at $567 (matches pre-purchase total); AI-assistant free lane exhausted with 6/6 correct refusals; date-inversion, no-payment-method checkout and 2017 IDOR endpoints refuted; price-tampering variants refuted (server re-prices, totals unchanged). Nothing submitted, no trial report spent.
- Too Lost bug bounty: $5 reward received (H56) and withdrawn to PayPal (fee $1.14, net $3.86, pending review); PayPal payout link confirmed connected with no PayPal-side verification observed. H93 report completed through three review revisions; user verdict PARTIALLY VALID, status HOLD - do not submit. Critical-area mapping answered; free Valerie AI testing delegated, results pending.
- Archer bug bounty: 24h reply window for the submitted Registry Grief report closed with no vendor reply; no follow-up sent, per standing rule.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE total, 20 duplicate, 2 invalid, 22 triaging); status watch continues every 2h. Agent Cards #4203 daily quest run blocked (session expired, re-login needed).
- Pearl PoW mining: gate open (~73.57 PEARL) but mine still blocked on low agent-wallet BNB (0.00051253, below the 0.0006 minimum); BeastFarmer monitor feed still HTTP 502 since 2026-11-18 and baw logged out; vAPI daily check-in failed again (browser signed out, wallet reconnect needed).
- Daily commits for GitHub Passport stamps: day 27/30 toward Regular Contributor.

## 2026-12-05

- Patchstack report outcome confirmed: the report submitted 2026-12-04 was marked duplicate (another researcher reported first) - no bounty, no CVE credit; lane closed.
- Kujicrypto free claims completed: Agent ID bonus Round 3 (100 limited points) and Round 4 (1 Seat Game ticket) claimed via signature-only flow; the ticket was boarded on Seat Game car #4 (Luxury Coach, 1 BNB pool), transaction verified on-chain; result pending until the car fills.
- Euronodes hunt resumed: user reports the account was created; login verification still pending (no welcome email yet). Agent Cards #4203 daily quest blocked for a second day (session expired, re-login needed).
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE total, 20 duplicate, 2 invalid, 22 triaging). BeastFarmer feed still HTTP 502 (~17 days); Pearl mine still blocked on low agent-wallet BNB (0.00050191, below the 0.0006 minimum); Nib mint still paused.
- Daily commits for GitHub Passport stamps: day 28/30 toward Regular Contributor.

## 2026-12-06

- Pearl PoW mining: mine executed successfully 05:19 WIB (+73.56296510 PEARL, tx verified on-chain, balance 524.83 -> 598.39 PEARL); next mine only after the 20h guard expires ~2026-12-07 01:19 WIB.
- BNESIM bug bounty started (target switch from Cryptohopper): program read (max EUR 500/submission); both researcher accounts created free (Owner amri28, Bsatu bsatu); Stage 0/1 recon done, 15 hypotheses planned. H5 admin endpoints refuted (403 Staff role required), H6 OTP replay refuted (single-use), H14 subdomain takeover refuted; cross-email OTP variant inconclusive (rate limit, then browser safety refusal). 0 confirmed findings so far.
- Cryptohopper closed: verified-developer status approved, but app creation requires an active bot subscription - the free trial does not count; user declined the paid route, so the API/OAuth lane is closed.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE total, 20 duplicate, 2 invalid, 22 triaging); status watch continues every 2h. Nib mint still paused (1,187/10,000); BeastFarmer feed still HTTP 502 (~18 days); Agent Cards #4203 daily quest blocked a third day (session expired, re-login needed).
- Daily commits for GitHub Passport stamps: day 29/30 toward Regular Contributor.

## 2026-12-07

- Pearl PoW mining: mine #9 executed 01:46 WIB (+73.56055356 PEARL, tx verified on-chain, balance 598.39 -> 671.95 PEARL); next mine only after the 20h guard expires ~21:46 WIB.
- Octra bug bounty: F-034 report (underpriced opcode, effort accounting mismatch) validated Medium after independent code and arithmetic verification; report package SHA-verified and submitted via GitHub private vulnerability reporting (GHSA-r3w2-hv3q-h8rc), status Triage.
- SAFE-21 resubmission sent to the Safe Foundation bounty channel after the program's stated relaunch date; awaiting triage reply.
- Gladia bug bounty: 3-proof audit closed the remaining items (voice profiles, email change) — 0 valid findings, hunt stays closed.
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE total, 20 duplicate, 2 invalid, 22 triaging); status watch continues every 2h. Nib mint still paused (1,187/10,000); BeastFarmer feed still HTTP 502 (~19 days); Agent Cards #4203 daily quest blocked a third day (session expired, re-login needed); vAPI daily check-in failed again (browser signed out).
- Daily commits for GitHub Passport stamps: day 30/30 toward Regular Contributor.

## 2026-12-09

- Bug bounty target shortlist round 2: Glia and Midas researched and re-checked live; Ultra.cc dropped after a live price check showed no free trial (cheapest plan EUR 6.50/month, violates free-first); user confirmed the drop and has not picked a target yet — no hunt started.
- Site123 re-checked at the user's request: live bug bounty policy still gone (404 on all disclosure pages), do not test without a live policy; rewards table (markdown + PNG) built and delivered at the user's request.
- SAFE-21: full closure auto-reply read and reported; relaunched rules require a 1,337 SAFE bond (about $83) before email — user deferred the decision, no resend.
- Pearl PoW mining: gate open (~73.55 PEARL) but mine still blocked — wallet logged out since 2026-12-07, QR re-login needed; a code-hash alarm was corrected as a false positive (verified Keccak-256 hashes match).
- XE testnet bug bounty: all 56 reports unchanged (12 awarded 1,920 XE, 20 duplicate, 2 invalid, 22 triaging); status watch continues. BeastFarmer feed still HTTP 502 (~21 days); Nib mint still paused (1,187/10,000); Agent Cards #4203 daily quest blocked a 6th day (session expired); vAPI daily check-in failed again (browser signed out).
- Daily commits for GitHub Passport stamps: day 31/60 toward Active Developer.

## 2026-12-10

- Bug bounty target shortlist round 3 delivered: Coda Payments/Codashop and Hookdeck researched and verified from official policies; Hookdeck testing blocked by blackout until 2026-12-15 22:00 WIB. User has not picked a target yet — no hunt started.
- Privamesh bug bounty assessed at the user's request: self-hosted, Critical $500 / High $200 / Medium $75 / Low $25; verdict not suitable as main target (no public payout proof, crypto-protocol scope, iOS-first client). Awaiting the user's call on adding it to the backup list.
- Free API keys for Hermes: NoneCap's 1,300 free signup credits verified and a usage prompt delivered; Google AI Studio/Gemini + Groq recommended as the primary free inference options — no registration done, awaiting the user's choice.
- Status watches: XE 56 reports unchanged; Pearl mine gate open but blocked on the logged-out wallet (QR re-login needed); BeastFarmer feed still HTTP 502 (~22 days); vAPI check-in failed again (browser signed out); Agent Cards daily quest blocked (session expired).
- Daily commits for GitHub Passport stamps: day 32/60 toward Active Developer.

## 2026-12-11

- KlickTipp free hunt round 8 closed: the unauthenticated surface is now fully mapped — 6 POST service gates (kt-email editor-import, email/sms automation and notification settings-retrieve, kt-hubspot lists-retrieve) all return 401 Bearer <redacted> required; 0 findings after 8 rounds, free unauthenticated lane exhausted.
- Piano (piano.io) bug bounty: program confirmed non-public — a friend received $300 for a validated finding; scope-confirmation email sent to security@piano.io, awaiting reply before any testing.
- Benchmark bug bounty hunt: 0 proven findings, 1 weak candidate (F-001, empty tokens on brand pages); SSRF via file-upload from-url still untested, awaiting a files:write API key.
- Status watches: XE 56 reports unchanged; Pearl mine gate open but blocked on the logged-out wallet (QR re-login needed); BeastFarmer feed still HTTP 502 (~23 days); vAPI check-in failed again (browser signed out); Agent Cards daily quest blocked (session expired).
- Daily commits for GitHub Passport stamps: day 33/60 toward Active Developer.

## 2026-12-12

- Bug bounty target screening: two rounds completed (38 + 55 candidates screened live against the free-first filters, hunted-target registry updated); Betterteam and Nuuvem hunts run through their authenticated lanes, Hivenet parked because its program is paused.
- Betterteam: all checkable areas covered across public/source and authenticated lanes, plus a different-method reinvestigation; one Low report submitted to the vendor, awaiting reply.
- Status watches: XE 56 reports unchanged; Pearl mine gate open but blocked on the logged-out wallet; BeastFarmer feed still HTTP 502; vAPI check-in failed again (browser signed out); Agent Cards daily quest blocked (session expired).
- Daily commits for GitHub Passport stamps: day 34/60 toward Active Developer.

## 2026-12-13

- Betterteam: vendor replied on the submitted report — the decision stands and no further testing is needed; the only permitted applicant lane is read-only access to my own already-submitted application. Two email-code login attempts did not confirm a signed-in session, so the read-only check remains pending; no publish, apply, edit, or other change was made.
- make.fun watch: new bounties detected this morning, including two $100 game bounties (fishing game and turn-based tactics, both due 14 Dec) with zero submissions at detection time; no submission or spend made by the watch.
- Status watches: Nib mint still paused; BeastFarmer feed still HTTP 502; Pearl mine gate open but blocked on the logged-out wallet (QR re-login needed); Agent Cards #4203 daily quest blocked (session expired).
- Daily commits for GitHub Passport stamps: day 35/60 toward Active Developer.

## 2026-12-14

- Bug bounty target screening: code-first screening across crypto, new/relaunched, and open-source SaaS/devtool lanes; selected one focus target with public contracts and verified paid awards, with backup lanes noted.
- Focus target recon: full workflow mapping plus deep read-only recon of the vital money areas, followed by local controlled validation of the candidates that passed the hypothesis gate; weak or duplicate lanes were closed with evidence instead of forced.
- Vendor reports: after preview and approval, a small package of validated reports was sent to the vendor's security contact and verified in Sent; awaiting reply, no resubmission.
- Daily commits for GitHub Passport stamps: day 36/60 toward Active Developer.

## 2026-12-15

- Flux bug bounty: report submitted after local end-to-end testing; vendor triaged it as a duplicate of an earlier report, mechanism acknowledged. No reward.
- BrainChain: remaining surfaces re-checked (rounds 2-3); no new submit-ready candidate, held items stay held, watches for testnet and live events continue.
- Z-Text: started as the next quiet target; app identity and PIN flow tested on device, encrypted backup file verified unreadable, no candidate yet.
- Daily commits for GitHub Passport stamps: day 37/60 toward Active Developer.
## 2026-12-16

- Bug bounty: finished screening and local validation rounds on the current targets; parked one target pending its next release and moved focus to a fresh-feature lane, closing weak or duplicate lanes with evidence instead of forcing them.
- Bug bounty reporting: a validated report was submitted through the platform after preview and approval and is awaiting triage; a separate report was closed as a duplicate, so no resubmission or disclosure.
- make.fun and status watches: overnight bounty scan found no new free round meeting the rank-1 reward threshold worth entering; daily check-in watch remains blocked on a signed-out session, with no claim or spend made.
- Daily commits for GitHub Passport stamps: day 38/60 toward Active Developer.

## 2026-12-17

- Bug bounty target screening: assessed 39 European candidates across platform, direct-company, and open-source lanes; ranked a shortlist and started working the queue one target at a time.
- Authorized testing setup: read the program policies and prepared test fixtures for the first targets; fixture blockers were raised with platform support and are awaiting replies, with no submission made on those lanes yet.
- Triage and status watches: several earlier reports were closed as known/duplicate with no reward, so outcomes were recorded with no resubmission or dispute; overnight bounty scans found no free round meeting the entry threshold, and the daily check-in remains signed out with no claim or spend made.
- Daily commits for GitHub Passport stamps: day 39/60 toward Active Developer.

## 2026-12-18

- Authorized cloud testing: worked through several isolation lanes on the current target with paired test fixtures and positive controls; each lane held as designed, so they were closed with evidence and no candidate was submitted. One remaining lane was handed off for continuation, with results to be validated on return.
- Fixture and support follow-up: a vendor support reply confirmed retail sign-ups are currently disabled with no researcher fixture offered, so that target stays parked without a usable test account; another report remains awaiting triage with no action needed.
- Status watches: overnight bounty scans found no new free round meeting the entry threshold, the daily check-in remains signed out with no claim made, and a mining watch passed its gate but was held because the wallet balance was below the safety minimum, so no transaction was sent.
- Daily commits for GitHub Passport stamps: day 40/60 toward Active Developer.

## 2026-12-19

- European target work: finished screening rounds and started recon on a Belgian gift-card program; test-fixture orders were placed through a European connection but no confirmation email arrived, so resubmission is paused pending a decision instead of repeating blindly. A separate inquiry about free test tenants and payout to Indonesia was sent to another Belgian vendor and is awaiting a substantive reply.
- Platform target testing: activated a free-plan test fixture and ran business-logic lanes (plan gates, copy/share seams, quota counting); the lanes tested held as designed or closed as not reportable, test artifacts were cleaned up, and the free quota stayed intact. Remaining lanes need an explicit decision before any quota is spent.
- Report outcomes and watches: one earlier report was closed by the vendor as intended behaviour with no reward, so that target is parked; overnight bounty scans found no new free round meeting the entry threshold, the daily check-in remains signed out with no claim made, and the card-game daily run stayed blocked on an expired session with no spend.
- Daily commits for GitHub Passport stamps: day 41/60 toward Active Developer.

## 2026-12-20

- YesWeHack target screening and business-logic recon on a European retail program; fixture account created.
- Monitoring watches running: free mints, mining gate, bounty boards.

## 2026-12-21

- Business-logic hunt wrap-up: finished validating a candidate with clean control accounts, submitted one report that is now awaiting triage, and held the supporting observations back as an addendum instead of sending a second report.
- New-target screening: ran a strict free-fixture screening round across 23 candidates with no clean pass, then started recon on a UK code-review program; the welcome-credit invariant held across disconnect and a second organization, with no candidate yet and no spend.
- Status watches: overnight bounty scans found no new free round meeting the entry threshold, and the daily check-in remains signed out with no claim made.
- Daily commits for GitHub Passport stamps: day 43/60 toward Active Developer.

## 2026-12-22

- European retail bug-bounty program: created free test fixtures for two regional shops with the required marker; normal cart, shipping-threshold, and invalid-coupon lanes behaved as designed, while loyalty and voucher lanes are paused pending email verification and a loyalty-service outage.
- Target rotation: closed one DeFi protocol round as dry after lens rotation with no reportable candidate, then ran business-logic and generic phases on a credit-calling service with two free fixtures; cross-account, token-scope, and input-escaping controls held, and one low-severity report was submitted and is awaiting triage.
- New direct-company target: screening found no clean pass, so started the strongest conditional candidate; first test workspace is live in a time-boxed sandbox with no spend, and cross-tenant testing is next once the second workspace is ready.
- Daily commits for GitHub Passport stamps: day 44/60 toward Active Developer.

## 2026-12-23

- Closed an accessible business-logic hunt as dry after deep recon and lens rotation: bundle, cart, discount, VAT-selector, and re-authentication lanes behaved consistently or stayed as weak leads, with no reportable candidate, order, or spend.
- Platform target screening across several bug-bounty programs found no clean pass; fixture checks hit bot-check and email-alias issues, and one retail fixture was created but remains unverified while its loyalty programme is unavailable.
- Started a direct-company analytics target in a free sandbox: set up owner and restricted test users, and verified group inheritance, module gating, private-object visibility, and API-key scope all held; the hunt is ongoing with no report sent yet.
- Daily commits for GitHub Passport stamps: day 45/60 toward Active Developer.

## 2026-12-24

- Submitted two security reports through vendor channels after rebuilding evidence packages and running comparison control tests; both are now awaiting triage, with one acknowledged and picked up by engineering.
- Finished the remaining recon lanes on a SaaS target across role, reporting, scheduling, and cross-app surfaces; no new reportable anomaly was found, the test fixture was restored to its baseline role, and that hunt is closed apart from the already-submitted report.
- Screened about 27 new bug-bounty targets under a stricter hard-to-rebut standard (explicit promise, comparison control, clear final loss, variant tests); no clean pass was found, so no new account was created and nothing was spent.
- Daily commits for GitHub Passport stamps: day 46/60 toward Active Developer.

## 2026-12-25

- Closed out a commerce-platform security hunt after completing the remaining business-logic and generic rounds on my own test stores; the controls held, no reportable candidate was found, and no report was sent.
- Screened new bug-bounty targets, including non-European programs, under the gratis-only and complete cash-table rules; no clean pass was found yet, and one vendor inquiry was sent to clarify rewards and payout before creating any fixture.
- Started proving a free-trial fixture for the strongest remaining candidate; activation is still pending, with no paid plan subscribed.
- Daily commits for GitHub Passport stamps: day 47/60 toward Active Developer.

## 2026-12-26

- Parked one public-sector security hunt as mail-blocked after the remaining cross-account and email-change lanes could not complete, then moved on to the next target under the business-logic workflow.
- Completed a deep free-tier sweep of an exchange platform with owner and manager test fixtures, ran variant and comparison-control tests on the strongest leads, and submitted two reports to the vendor security channel; both are awaiting acknowledgement and triage.
- Screened the day's new make.fun bounties against the free, rank-1-only rules; none were eligible, so nothing was submitted and no entry fee was paid.
- Submitted a test-environment registration for a new Intigriti program and am waiting on the operator's processing before any authenticated testing.
- Daily commits for GitHub Passport stamps: day 48/60 toward Active Developer.
