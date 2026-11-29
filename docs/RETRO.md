# ARC-AGI-3 2026 retro: what the top teams did, why we did not find it, why we did not act

Written 29 Nov 2026 from public material only (to-do: `docs/RETRO-TODO.md`). The private leaderboard and
prizes come on 4 Dec 2026, so every rank and score here is the **public** leaderboard (55 of the 110 hidden
games), downloaded 29 Nov 2026 08:40 UTC. What waits for 4 Dec is listed in section 10.

## Page 1: the answer

| 75.56 | 29.93 | ~1M vs ~236k | day 202 of 223 |
|---|---|---|---|
| top public score, Yi-Chia Chen (2 Nov) | our best public draw, 995th of 4,926 (19 Oct) | tokens each game got over 9 h: top two vs us (estimate, section 3) | the day we started, 12 Oct; the top was already at 62.96 (11 Oct) |

| Question | Honest answer today | What would change it |
|---|---|---|
| What did the top teams do? | The same model (Qwen3.8-Flash-Next) on the same RTX Pro 6000. They **freed GPU memory first** (expert pruning, 3-4-bit weights, 4-bit KV cache, a host-RAM KV tier) and then ran **24 to 110 games at once instead of our 10**, so each game got 3-4 times the tokens. The top two also replaced or extended the harness. RL and fine-tuning gave nothing measurable on this model, for them as for the teams we read in October. | The private board (4 Dec). Ranks 9, 10 and 12 have published nothing. |
| Why did we not find it? | We had the pieces on 12 Oct (the forum's own guess, a pruned checkpoint, a public notebook with a 48 GB host KV tier) but measured "more streams" at our own operating point (10 streams, unpruned model), declared serving "near its ceiling", and ruled pruned models "not loadable" without trying a loader patch. | Nothing; this is from our own dated docs. |
| Why did we not act? | We started with 21 days left, and the plan was a set of paired ablations for the paper, whose 1-2-point effects one draw a day could never show. Three of the first nine GPU days gave no valid draw, and Swift's 4.92 on 18 Oct made us drop model and serving work entirely. No dated switch point forced a change. An entrant who worked only the last three weeks, from the same Franzen baseline, reached 51.03 by working on concurrency. | Nothing; this is from our own dated docs. |

**Before the next competition** (full text in Appendix A, now in the `competition-playbook` skill):

- [ ] On entry day, count days left against days the leaders have had, and pick the goal (place, learn, paper).
- [ ] Measure the gap in noise units. Above about 5 SD over the best open notebook, stop tuning that notebook.
- [ ] Write the score as a product and compute the binding resource at the leaders' operating point, not ours.
- [ ] When the leaders are silent, rebuild their route from public pieces: their earlier work, milestone notebooks, model hubs, forum remarks.
- [ ] Treat "not loadable in our stack" as a costed work item, not a verdict.
- [ ] Keep the paper's ablations out of the leaderboard plan, and write a dated switch point into the plan.

## 1. What is public on 29 Nov 2026

| Material | Status on 29 Nov | Used here |
|---|---|---|
| Code-competition writeups (Kaggle) | 18 public through Kaggle's listing, although the Writeups tab is hidden: ranks 2, 3, 4, 5, 6, 7, 15, 19, 40, 161 and others | yes, all top-20 ones |
| Paper Track writeups | 707 public; top-team papers from ranks 1, 2, 5, 6, 8, 11, 14, 15, 16 | yes |
| Forum | 314 topics; 1st-place overview (4 Nov), post-competition thread (3 Nov) | yes |
| Public notebooks | Tufa, Yi-Chia Chen, NVARC3, xz, Turducken, Zatravkin, Majkel, Dipam final notebooks | inputs and configs only |
| Code and reports | Chen's 85-page report and SGLang fork (released 10-11 Nov); Tufa repo and supplementary pages (12 Nov) | yes |
| arcprize.org | No 2026 results post; competitions page says results on 4 Dec | checked |
| Private leaderboard, prizes, organisers' technical report | not yet | waits for 4 Dec |
| Private notebooks | never accessed (Kaggle terms) | no |

## 2. The gap, and when it was visible

Reference: byte-identical copies of Franzen's Milestone-2 notebook score mean 25.77, SD 3.93 (Son Pham, forum
745062, 2 Oct). Our 13 valid draws: mean 26.35 (19 Oct to 2 Nov).

```mermaid
xychart-beta
    title "Best public score to date (Chen before 11 Oct read from Chen's report, Fig. 6, about +-1 day)"
    x-axis ["28 Sep", "6 Oct", "11 Oct", "18 Oct", "26 Oct", "2 Nov"]
    y-axis "public score" 0 --> 80
    line [37, 56, 62.96, 67.49, 75.56, 75.56]
    line [0, 0, 0, 4.92, 29.93, 29.93]
    line [25.77, 25.77, 25.77, 25.77, 25.77, 25.77]
```

Lines, top to bottom: Yi-Chia Chen; us; mean of Franzen copies.

| Date (2026) | Top of the public board | Gap to Franzen copies, in SD | Us | Source |
|---|---|---|---|---|
| ~28 Sep | Chen ~37 (host KV tier just added) | 2.9 | not entered | Chen report Fig. 6 |
| ~6 Oct | Chen ~56 (110 games at once) | 7.7 | not entered | Chen report Fig. 6 |
| 11 Oct | 62.96 / 56.52 / 45.0 | 9.5 | not entered (started 12 Oct) | `docs/LANDSCAPE.md` |
| 14 Oct | Tufa 68.91 (+12 in 3 days) / Chen 67.49 | 11.0 | 0.15 (CPU explorer) | `docs/MASTER_BRIEF.md` |
| 18 Oct | 68.91 / 67.49 / 50.37 | 11.0 | 4.92 (Swift) | `docs/LANDSCAPE.md` |
| 26 Oct | Chen 75.56 (final notebook ~25-26 Oct) | 12.7 | 29.93 | Chen report |
| 2 Nov | 75.56 / 70.24 / 60.95; 87 teams at 35 or above | 12.7 | 29.93 (rank 995) | public LB CSV, 29 Nov |

**The gap was on the board before we wrote our first line.** It was not "visible two weeks before the deadline":
it was 9.5 SD on the day before we started, and it never closed.

## 3. Q1: what the top teams did

### 3.1 Team by team (public ranks; scores 2 Nov)

| Rank, team, score | Team size | Model and compression | Serving | Harness | Training | First public method |
|---|---|---|---|---|---|---|
| 1 Yi-Chia Chen, 75.56 (3 repeat runs mean 74.55) | 1 author directing LLM agents, plus an assisting co-author | Flash-Next pruned 512 to 320 experts, INT3 experts, INT5 n-gram table, NVFP4 KV; distillation to repair | Own SGLang fork (296 commits): host-RAM KV with session-aware cache, **110 games**, 11.7M-token pool, ~3,500 tok/s generated (25.0M tokens in a 2 h run) | Codex CLI (patched), one workspace per game with notes and level files, per-frame images, click report, read-only reviewer | 2 nodes of 8xB200: distillation, drafter, RL. RL on ARC-AGI-3 +1.5 +/- 2.7 (noise) | Forum 4 Nov, paper 5 Nov, code 10-11 Nov |
| 2 Tufa Labs, 70.24 | lab team, 6 on Kaggle | Flash-Next NVFP4, pruned to 307 then distilled to a mean of 205 experts; INT4 KV; bf16 recurrent state | vLLM fork, 50 GiB host KV "park" tier, 80 slots for 110 games, **~3,200 tok/s** 9 h average; speculative decoding was their largest single step (+18.0; we already had Franzen's MTP drafter) | "Seal" (Duck descendant): REPL, images, **optional** world model with automatic search (+2.7 to +4.2), summary compaction | RL gave no gain on Flash-Next (PPO +0.4, CI includes 0); worked on the smaller 27B model | Writeup 9 Nov (edited 12 Nov), paper 4 Nov (edited 10 Nov) |
| 3 NVARC3 (NVIDIA), 60.95 | 7 | pruned to 320 by router weight, repaired by distillation (~17 h on 16 GB300 nodes); ~3.6-bit experts; 6/4-bit KV | Own SGLang fork, CPU KV offload, **96 games**, 2,211 tok/s | Franzen harness + persistent Python, level notes, force-act | RL on top: no gain. They say all leaderboard gains came from serving speed-ups and compression | Writeup 12 Nov |
| 4 xz, 58.59 | 1 | **Same Intel W4A16 checkpoint as ours**; 4-bit KV; recurrent-state precision fix; drafter tuned on own play | Own vLLM-based stack, **28 games**, ~1,600 tok/s | Franzen/Duck + persistent Python, attention-guided eviction, parking | none on the target model | Writeup 12 Nov |
| 5 Team Turducken, 56.02 (23 Oct) | 7 | Started from Franzen's 1 Oct notebook; pruning + 4-bit cache; 8-bit dense layers; tuned drafters | **Same Pennyroyal SGLang 2.5.3 as ours** + patches, **32 games**, 2,150 tok/s (from 605) | Notes memory (+8.8 on Kaggle, bundled), temperature 0.5, verbatim replies (cache reuse 38% to 95-100%) | RL, GRPO adapters, tree rollouts: none beat the base model | Paper 8 Nov, writeup 9 Nov |
| 6 Grigoriy Zatravkin & co, 54.55 | 4 | Intel W4A16, 400 of 512 experts by router usage | vLLM + ~250 patches, int4 KV, 84 GiB host KV tier, **110 sessions**, ~3,500 tok/s; switches back to all 512 experts at 6 h (50.48 to 54.55) | Franzen harness nearly unchanged; harness tweaks "died in noise" | none shipped; a $10 Colab plan plus a teammate's quota | Writeup and paper 4 Nov |
| 7 the last dance (JKU Linz), 54.52 | 4 | NVFP4, REAP to 320, vocabulary trim, retrained draft head | vLLM + plugins, 4-bit KV, 25 seats, 1,000-1,800 tok/s | Own Duck port; compaction, priority scheduling, replay of earlier attempts (43.6 to 49.9 on 15 Oct) | none | Writeup 6 Nov |
| 8 Majkel1337, 53.96 | 1 | mixed NVFP4/FP8, ~192 experts pruned | patched public vLLM runtime, 5/6-bit KV, **38 sessions**, ~2,000 tok/s | Notes file; level restart at 135k tokens with a "what did not work" list | none | Paper 7 Nov |
| 11 Dipam Chakraborty's team, 51.03 | paper in the first person; **worked only the last 3 weeks** | REAP 256 experts at 4-bit + 256 at 2-bit | vLLM, sparse attention with host-RAM KV, **24 to 55-60 streams**, ~1,450-1,650 tok/s | Level notes, RESET exposed | DPO LoRA, not shipped | Paper 9 Nov |
| 14 The ARChitects (incl. Franzen), 47.19 | 4 | long-context work (paper "Efficient Long Context") | | | | Paper 9 Nov |
| 161 lamdang, 33.68 | "we" | **Same stack as ours**: Intel W4A16 on Pennyroyal, REAP 320 via a loader patch, tuned drafter | **24 streams**, ~1,000 tok/s; ~26 to 33.68 (+8, 2 SD); with a host tier and 26 streams 37.75 after the deadline | Franzen unchanged | LoRA, GRPO: nothing | Writeup 4 Nov |
| 995 us, 29.93 | 1 + Claude sessions | Intel W4A16, unpruned | Pennyroyal SGLang, **10 streams**, ~800 tok/s | Franzen/Duck + small fixes | none | - |

Not found: Van-Phuc Huynh & Tran M Tien (9th, 53.12), yktori (10th, 51.04), mtg (12th, 50.37; 3rd on 18 Oct).

### 3.2 The levers, team by team

| Lever | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 11 | 161 | us |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Expert pruning | yes | yes | yes | light | yes | yes | yes | yes | yes | yes | no |
| 4-bit (or lower) KV cache | yes | yes | yes | yes | yes | yes | yes | 5/6-bit | - | - | no (FP8) |
| Host-RAM KV tier | yes | yes | yes | no | 24 GB copy | yes | - | - | yes | after deadline | no |
| Concurrent games | 110 | 80/110 | 96 | 28 | 32 | 110 | 25 | 38 | 55-60 | 24 | 10 |
| Own or forked engine | SGLang | vLLM | SGLang | vLLM | SGLang patches | vLLM | vLLM | vLLM | vLLM | SGLang patch | stock |
| New or rebuilt harness | Codex | Seal | Duck+ | Duck+ | Duck+ | Duck | own port | own | Duck+ | Duck | Duck |
| RL or fine-tune shipped | RL (noise) | no | no | no | no | no | no | no | no | no | no |

### 3.3 What did not help anyone (so our skipping it was right)

| Idea | Evidence |
|---|---|
| RL / fine-tuning Flash-Next on ARC games | Chen +1.5 +/- 2.7; Tufa PPO +0.4, DPPO -0.4; Turducken, NVARC3, 16th, lamdang: none beat the base. Chen and Tufa saw RL make the agent act more and think less. |
| A read-only reviewer or verifier | Chen 81.23 with vs 82.85 without; 26% of its checkable findings wrong. |
| A mandatory world model | Tufa -3.5 +/- 2.0 (optional: +2.7 to +4.2). |
| Scheduler policies | NVARC3: no gain at 55-96 games; konbu: about 1 point. |
| Small extra decode speed at the end | Chen: +6.5% tok/s moved the public score by +0.17. |
| Prompt advice about saving actions | the last dance: 22% fewer actions, fewer levels; Chen: no gain. |

## 4. Q2: which of their ideas were open to us

Key: **open** = available and not tried; **dropped** = we tried or ruled it out; **out of reach** = needed a resource we lacked.

| Idea | Class | Our record (date) | Their evidence | Verdict |
|---|---|---|---|---|
| Prune experts (320-400 of 512) | dropped | "not loadable in Pennyroyal or too big" (29 Oct); v5 REAP recipe "saved, not ported" (12 Oct) | lamdang patched the same loader; 6th, 7th, 11th, 15th, 19th pruned too (15th from a public REAP-448 checkpoint) | **wrong reason** |
| 4-bit KV cache | open | not tried; FP8 KV | every team in 3.2; Turducken's public notebook sets it on our Pennyroyal 2.5.3 | **open** |
| Host-RAM KV tier | dropped | "measured negative or no upside at 10 streams" (29 Oct) | enabling step: Chen cache hit 9.8% to 95.3%, 478 to 1,461 tok/s; sirikilohit's public Milestone-2 notebook had 48 GB at 16 streams | **wrong operating point** |
| 24-110 concurrent games | dropped | "more streams measured negative" (29 Oct) | true at 10 streams with an unpruned model (a public 14-stream test also lost, forum 750885, 20 Oct); false once memory is freed | **wrong operating point** |
| Switch to the public vLLM NVFP4 runtime | dropped | "NVFP4 not loadable in Pennyroyal" | konbu: vLLM 713 vs SGLang ~580 tok/s; 26.11 to 30.51 at the same stream count | **open** |
| Notes memory as Turducken built it | dropped in another form | our level memory (v2) and drain memory (v7) landed in noise | Turducken +8.8 on Kaggle (bundled, one draw); NVARC3: their only clear prompt gain | **open**; ours may have been the wrong form |
| Verbatim replies, persistent Python variables, temperature 0.5 | open | not tried | cache reuse 38% to 95-100% (Turducken); missing-variable errors 54 to 2 (NVARC3) | **open**, cheap |
| Optional world model with automatic search | dropped | "gains only with frontier models"; navigate_to never called (28 Oct) | Tufa +2.7 to +4.2 on Flash-Next, used in ~half the games, but it pays only after 5-6 h at ~3,200 tok/s | right for our token budget |
| Codex-style harness | out of reach at our budget | not considered | Chen: Codex beat Duck at 800k tokens per game (64.7-70.0 vs 57.8) but lost at 150k (21-23 vs 36.1) | needs the throughput first |
| Distillation to repair a pruned model; INT3; drafter training | out of reach | no training budget | 2 x 8xB200 (Chen), 16 GB300 nodes (NVARC3), 8xB200 (Tufa) | out of reach, and not necessary: lamdang, 6th, 11th did without |
| RL / fine-tuning | dropped | "four teams report zero gain" (12 Oct) | confirmed by everyone (3.3) | **right** |
| Faster start-up (pre-read the checkpoint, prebuilt kernels) | partly tried | v1f multithreaded load (26 Oct) | Chen 939-2,062 s to 31 s load; Tufa boot 744 to 457 s | open, small |

## 5. Q3: why we did not find it (our assumptions, checked)

| Assumption | Where and when we wrote it | What the top teams showed | Verdict |
|---|---|---|---|
| "The scored run is time-bound, so throughput is the lever" | `TASKS-2026-10-29.md` | correct; the whole board above ~40 is a throughput story | **right premise** |
| "Serving is near its ceiling; no change worth more than ~+10% decode" | same, 29 Oct | true at the margin (Chen +6.5% = +0.17), false in aggregate: the top two decoded 4x our rate on the same GPU | **measured at the wrong operating point** |
| "More streams, higher mem-fraction, HiCache: negative at 10 streams" | same, 29 Oct | the gain exists only after memory is freed (pruning, 4-bit KV) and needs admission control | **tested one lever alone, not the combination** |
| "REAP, NVFP4: not loadable in Pennyroyal" | same, 29 Oct | a loader patch did it on our exact stack; others moved to public vLLM | **an engineering task called a verdict** |
| "No bigger or better model is servable" | same, P3 | everyone used the same model; the question was how many copies of its context fit, not which model | **asked the wrong question** |
| "No public notebook beats noise", read as "no available method beats Franzen" | `LANDSCAPE.md` 18 Oct; TASKS 29 Oct | true of notebooks; false of methods. Public pieces (pruned checkpoints from 4 Sep, sirikilohit's host tier and 16 streams, Lord Han Solo's vLLM NVFP4 at 14 streams, all public by 1 Oct) took lamdang +8 and konbu from 26 to 46 | **wrong inference** |
| "The top three published nothing", so there was nothing to learn | `LANDSCAPE.md` 18 Oct | we noted Chen's public DFlash drafters and on-policy distillation models "from a June competition" and moved on; the 4th-place entrant says they read Chen's earlier writeups as soon as Chen appeared on the board. In the 1 Oct forum thread, rellik13 wrote that memory, not decode speed, was their limit, and Son Pham wrote of starting to explore pruning | **ignored the leaders' prior public work** |
| "Fine-tuning gives no gain on Flash-Next" | `STATUS.md` 12 Oct | confirmed by every team | **right** |
| "This model does not call optional tools" | TASKS 29 Oct | Tufa's agent used an integrated optional world model in ~half the games | **partly wrong** (our tool was not integrated) |

The pattern: each lever was tested alone, at our operating point, and the negative result was written up as a
property of the problem. The winning route needed levers in combination (free memory, then run more games; a
host tier to go further), and none of them shows a gain on its own at 10 streams.

## 6. Q4: why we did not act (the decision points)

| Date | What we knew | What we chose | What was still open | What stopped us |
|---|---|---|---|---|
| 25 Mar - 11 Oct | (not entered) | | the whole window; Tufa posted on day 1 and made 180 submissions; we made 21 | not recorded in the repo |
| 12 Oct, entry | top 62.96 vs Franzen 25.8 +/- 3.9; forum's guess for headroom: more tokens per game through serving (pruned experts, KV quantisation); REAP-448 checkpoint and rellik13's host-tier recipe saved (`PLAN.md`) | "ship Franzen-faithful, change one mechanism at a time"; v5 throughput "recipe saved, not ported"; no RunPod spend without a specific question | make concurrency the main line; validate on a rented RTX Pro 6000 (~$2/h) without spending draws | GPU quota used by another project until 17 Oct; the paper's ablation plan; a no-spend policy |
| 13-14 Oct, external review | Tufa +12 in 3 days (56.52 to 68.91); our brief asked outright what explains 28 to 69 and listed REAP, KV dtype and stream count | adopted the ordering and memory variants; rejected "8 streams are faster" for lack of evidence | test 30+ streams with freed memory in one commit | the brief ruled out training and multi-GPU, and the review answered inside that frame |
| 18 Oct, top-3 check | 68.91 / 67.49 / 50.37, nothing published; Chen's earlier public models noted | queued v8 (D' scheduler, +1.5 in its author's simulation) | read the leaders' earlier work as the signal: speculative decoding, distillation, serving | "nothing published" read as "nothing to learn" |
| 18-19 Oct, Swift 4.92 | a model-level change through our own loader patch regressed by 21 points | dropped all model and serving work; moved to harness mechanisms on the Intel base | keep the serving line, add a skill gate (levels against the baseline) before any draw | days already lost to faults; the smoke gate checked liveness, not skill |
| 26 Oct, RCA (also the team-merger deadline) | gap "architectural or model-level"; detectable effect with two draws: 11 points; 7 draws left | maximise draws of v1f (faster load); stop mechanism tests | merge with a stronger team; one serving bet (lamdang's REAP-320 + 24 streams was +8 on the same stack) | time; paper filing due 6-8 Nov; judged nothing could close 25-40 points, and ignored partial gains of 8 |
| 29-31 Oct | "serving near ceiling", "not loadable" written down | v10 harness fixes, v11 trials, pre-registered stop | the same serving bet | the assumptions in section 5 |

Where the time went, 12 Oct to 2 Nov (subjects of 88 non-merge commits in this repo, classified by keyword;
rough): about 50 pipeline, scheduling and Kaggle operations, about 19 score variants, about 13 paper and release,
6 other. The paper workspace (`arc_prize_2026`) had 155 commits from 12 Oct to 9 Nov. Three of the first nine
GPU days (17-25 Oct) produced no valid draw: a sandbox bug and two platform kills; a double submission cost a
fourth slot (`docs/RCA-2026-10-26.md`).

**The comparison that settles it:** Dipam Chakraborty's team (11th, 51.03) also worked only the last three
weeks, also started from the Tufa harness and Franzen's Milestone-2 setup, and spent it on memory and concurrency
(pruned 2/4-bit experts, host-RAM KV, 24 to 55-60 streams). Starting late explains some of the gap; the axis we
chose explains more.

## 7. What we got right (keep)

| Decision | Why it held |
|---|---|
| No RL or fine-tuning (12 Oct) | Section 3.3: nobody got a measurable gain on Flash-Next. |
| Noise floor first (SD 3.93; power analysis in the 26 Oct RCA) | Chen measured a 5.9-point spread for one notebook; Turducken SD 1.9 over 8 controls; NVARC3 up to 8 points. |
| Pre-registered gates for trials (31 Oct) | Teams that skipped them report local gains that failed on Kaggle (Turducken: 3 of 12 carried over). |
| No verifier or reviewer model | Chen's reviewer: net about zero. |
| No mandatory world model or rulebook | Tufa -3.5. |
| Finals by public score (v1 + v10) | Every team reports public draws of one notebook spreading 4-10 points. |

## 8. Q5: lessons, each tied to the evidence

| # | Lesson | Evidence | Rule (Appendix A) |
|---|---|---|---|
| 1 | Decide the goal from the calendar on entry day. | started day 202 of 223; the top was 9.5 SD ahead the day before; Tufa had 180 submissions | A1 |
| 2 | A gap of many SD is a different method; tuning the open notebook draws from the same distribution. | 13 draws mean 26.35 vs copies 25.77; expected effects 1-2 points vs 11 detectable | A2 |
| 3 | Find the binding resource with arithmetic, at the leaders' operating point. | ~236k vs ~1M tokens per game; "more streams" tested at 10 | A3 |
| 4 | Rebuild a silent leader's route from public pieces. | Chen's June models, the 1 Oct forum thread, pruned checkpoints from 4 Sep, sirikilohit's host tier | A4 |
| 5 | "Not loadable" is a costed work item; and the paper plan is not the leaderboard plan. | lamdang's loader patch (+8); our RCA: "a set of paired ablations for the paper" | A5, A6 |

## 9. Retro score

Rule: **done** = answered from primary sources with dates; **partly** = answered with a gap named; **not yet** =
waits for material. Score = (done + half of partly) / items.

| Item from `RETRO-TODO.md` | State | Who moves it |
|---|---|---|
| Q1 top-10 methods | partly: 7 of the top 10 have public methods; 9, 10 have none (12th, mtg, none either) | the teams; recheck after 4 Dec |
| Q1 late jumpers | done (NVARC3 48.84 to 60.95 in the last week; the last dance's dated path; Zatravkin's live switch) | |
| Q2 ideas sorted | done (section 4) | |
| Q3 assumptions tested | done (section 5) | |
| Q4 decision points | done (section 6) | |
| Q5 lessons | done (section 8; Appendix A applied to the playbook skill 29 Nov) | |
| Private-board check | not yet | 4 Dec |
| Organisers' technical report | not yet | ARC Prize, after 4 Dec |

Score: 5.5 of 8 = 69%.

## 10. What waits for 4 Dec

- [ ] Private scores: does the public order hold (Chen's repeats spread 71.07-77.01; Turducken saw 3.4 points on one resubmit)?
- [ ] Our own private score: the expectation is about 26 (13-draw mean), not 29.93.
- [ ] Writeups from ranks 9, 10, 12 and any prize winner not yet public.
- [ ] arcprize.org results post and the ARC Prize 2026 technical report.
- [ ] Paper Track results (our level-transfer paper).
- [ ] Then: update this file and memory note `arc3-retro-todo`.

## Sources (all accessed 29 Nov 2026)

Kaggle, ARC-AGI-3 competition (`https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/...`):
- Public leaderboard CSV, downloaded 29 Nov 08:40 UTC (`kaggle competitions leaderboard --download`); our submissions (`kaggle competitions submissions`).
- 1st: forum `discussion/755795` (Chen overview, 4 Nov, with comments).
- 2nd: `writeups/general-approaches-now-beat-domain-specific-tricks`.
- 3rd: `writeups/arc-agi-3-nvidia-team-solution`.
- 4th: `writeups/public-lb-4th`.
- 5th: `writeups/public-lb-5th-stuffing-the-turducken`.
- 6th: `writeups/6th-public-54-55-let-the-model-tell-you-where-t`.
- 7th: `writeups/public-lb-7-short-overview`.
- 15th: `writeups/15th-public-tokens-are-progress-serving-enginee`; 19th: `writeups/19th-public-lb-place-writeup`;
  40th: `writeups/public-lb-41-cache-eviction-and-fp4-kv-cache`; 161st: `writeups/more-tokens-from-public-nb-to-lb-161th-missed-4`.
- Forum threads: 744792 (Milestone-2 comparison, 1 Oct), 745062 (copy variance, 2 Oct), 750885 (14 streams, 20 Oct), 752485, 754206, 755150, 755202 (post-competition, 3 Nov), 755352, 755466, 756672, 743723, 684724 (Tufa, 25 Mar).

Kaggle, Paper Track (`https://www.kaggle.com/competitions/arc-prize-2026-paper-track/writeups/...`):
- Chen `new-writeup-1793907209013`; Tufa `general-approaches-now-beat-domain-specific-tricks`; Turducken `new-writeup-1794166748883`;
  Zatravkin `let-the-model-tell-you-where-the-compute-goes`; Majkel `new-writeup-1794070358037`; Dipam `arc-agi-3-11th-public-lb-solution-repeat-less`;
  ARChitects `efficient-long-context-for-arc-agi-3`; konbu `new-writeup-1793937077113`; artificialagencylab `new-writeup-1794223587894`.

Code and reports:
- Chen and Frieder technical report and repo: https://github.com/ycchen-tw/ARC-Forge-2026 ; SGLang fork https://github.com/ycchen-tw/sglang-arc-2026
- Tufa: https://github.com/Tufalabs/arc-prize-2026 ; https://tufalabs.github.io/arc-writeups/supplementary/overview.html (throughput_and_serving, arc3_ablations, harness_comparisons, rl_training)
- Public notebooks (inputs and configs only): `threerabbits/arc-code-hs110-v14tk5an-cards-swv8`, `jeroencottaar/tufa-labs-arc3-final-solution`, `titericz/fn-duck-l4`, `xiaoz259/arc3-solution-2`, `sonphamorg/team-turducken-final-solution-1`, `grigoriyzatravkin/franzen-bulletk400hb1101`, `majkel1337/arcagi3-submission`, `dipamc77/arc-agi-3-hsplay4-s55-mg5c-25g2p-10m`.
- arcprize.org/blog and arcprize.org/competitions/2026 (no 2026 results yet).

Our own record: `docs/PLAN.md`, `docs/STATUS.md`, `docs/LANDSCAPE.md`, `docs/MASTER_BRIEF.md`, `docs/SUBMISSIONS.md`,
`docs/RCA-2026-10-26.md`, `docs/TASKS-2026-10-29.md`, and `git log` of this repo and `~/Projects/arc_prize_2026`.

Not checked or not verifiable:
- Chen's pre-11 Oct scores are read off a chart (+/-1 day, +/-1 point); Tufa's progress chart is an image without readable dates.
- Whether any top team's own notebooks were public before 2 Nov (only the Milestone-2 notebooks and the Hugging Face checkpoints are dated).
- Team sizes for Tufa and Chen beyond what their papers state; who paid for Chen's B200 nodes.
- Per-component credit for the top two: both papers say no leaderboard score isolates a single component.
- Tokens-per-game figures are our arithmetic (aggregate tok/s x 32,400 s / 110 games), not the teams' numbers.
- The official ARC Discord, where some top teams were active.

## Appendix A: addition to the `competition-playbook` skill (applied 29 Nov)

Applied on 29 Nov 2026 on Carson's approval: appended word for word to `~/.claude/skills/competition-playbook/SKILL.md`.

> ## Leaderboard code competitions: close the gap or change the goal (added 2026-11-29)
>
> ARC-AGI-3 2026 (Kaggle): we finished 995th at 29.93 while the top scored 75.56. The gap was on the board
> the day before we started (62.96 on 11 Oct, against 25.8 +/- 3.9 for copies of the best open notebook),
> and the route to it was in our own notes on day one. Retro: `~/Projects/arc-agi-3/docs/RETRO.md`.
>
> 1. **Decide the goal from the calendar on entry day.** Count the days left against the days the leaders
>    have had. With under a quarter of the window left (we started on day 202 of 223; the second-placed team
>    posted on day 1 and submitted 180 times), placing needs a different method, found fast; say so, and choose
>    between that, learning, and a paper before building anything.
> 2. **Measure the gap in noise units, and do not tune inside it.** If the top is more than about 5 SD above
>    the best open notebook, it runs a different method, and every variant of the open notebook draws from
>    the same distribution. Write each idea's expected effect next to the smallest effect the submission
>    budget can detect (one draw a day at SD 3.9: about 11 points with two draws). A smaller idea is not a
>    leaderboard idea.
> 3. **Find the binding resource with arithmetic, at the leaders' operating point.** Write the score as a
>    product (ARC-AGI-3: tokens per game x score per token) and compute ours against the hardware's limit,
>    not against the public stack. We gave each game ~236k tokens; the top two gave ~1M on the same GPU.
>    We tested "more streams" alone at 10 streams on an unpruned model and called serving "near its
>    ceiling"; every team above ~40 that explained its jump freed memory first (pruning, 4-bit KV, a host
>    KV tier) and then ran 24-110 games. Test levers in the combination a leader could be running.
> 4. **When the leaders are silent, rebuild their route from public pieces.** Read their earlier public
>    work (the winner's June models and earlier writeups previewed the winning stack), the milestone notebooks, the
>    model hubs and the forum posts of top-ranked accounts. "Nothing published" is not "nothing to learn".
> 5. **"Not loadable in our stack" is a work item with a price, not a verdict.** A 161st-place team patched
>    the loader we had ruled out and gained 8 points (2 SD) on our exact stack; every top team forked its
>    engine. Price the change against the lever before dropping the lever.
> 6. **Keep the paper's ablations out of the leaderboard plan, and date a switch point.** Our plan was "a set
>    of paired ablations for the paper". A leaderboard plan says: by day X, if our mean is within 1 SD of
>    the open baseline while the top is more than twice ahead, switch to the big-lever plan, or merge with
>    a stronger team before the merger deadline.
> 7. **Keep what held:** measure the noise floor from identical copies, pre-register gates, and check every
>    forum "it gave nothing" claim against the claimant's setup (here the RL negatives held for everyone).
