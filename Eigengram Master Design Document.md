# Eigengram Master Design Document

**Track 6 — Synthesis Layer**
**Version 1.0 · May 2026 · Internal**
**Status: Draft for repository (`eigengram-design-docs/06-synthesis.md`)**

-----

## 1. Executive summary

**The unifying insight.** Across all five prior tracks one mechanism appears under different names: *the engineered gap between anticipation and consummation, repeatedly closed by partial reward at an unpredictable schedule, in a sensory environment dense enough to short-circuit reflective control.* Berridge’s “wanting” (T1), Eyal’s variable-reward Hook (T2), Dixon’s LDW sound layering (T3), Cialdini’s scarcity + commitment loop (T4) and Telnaes’s virtual-reel near-miss (T5) are five vocabularies for the same dopaminergic loop. The slot machine is the purest expression of it because every other constraint — narrative, social state, identity — has been stripped away. **What remains is the gap, the schedule, and the sensory shell.** Eigengram’s job is to build that shell with craft, and to choose explicitly which side of the ethical envelope each game sits on.

**The strategic posture: B-default, C-documented.** Every Eigengram title ships as a **B variant** (defensible + disclosed gray): gray-zone techniques are used but made legible — visible volatility, honest near-miss framing, session timer on by default, fiat balance always visible, transparent RTP, no autoplay, no hidden LDW celebration. A **C variant** (match-market) is documented per game for commercial parity with Stake Engine competitors where the studio judges it necessary. The build system is structured so a **KSA/UKGC-compatible variant** is one config flag away — no game ships without that toggle existing.

**Why this posture is the right one for this studio.** Eigengram is Netherlands-based. KSA jurisdiction has already banned autoplay (T5 §14, reinforced by 2025 enforcement), is moving min slots age to 21, has industry-wide deposit limits, taxes GGR at 37.8% from 2026, and treats the player as a duty-of-care subject rather than an autonomous consumer. The studio’s home regulator is moving in one direction; Stake Engine’s Curaçao floor is moving in the other. A studio that builds only for the Curaçao floor is one geographic move or one acquisition away from a forced rewrite. A studio that builds B-default with C-toggle and KSA-flag preserves optionality.

**What this document delivers.**

- §2 — the four-layer model and how the tracks compose
- §3 — universal vs. platform-specific techniques, with the mechanism for each
- §4 — what survives the stateless constraint and what dies
- §5 — the 32-term transferable vocabulary (the master glossary)
- §6 — defensible / gray / over-the-line, with the B-variant and C-variant policies
- §7 — competitive landscape on Stake Engine and the underexploited cells
- §8 — the runnable rubric (engagement axis + harm axis, B and C thresholds)
- §9 — portfolio strategy and the orthogonal axes of differentiation
- §10 — a worked example: a single concept run end-to-end through the rubric
- §11 — open questions, judgment calls, and when to re-run this synthesis

This document is the design oracle. Hand it to a future self, a future LLM session, or a future collaborator, and it should be sufficient to evaluate any slot concept Eigengram is considering shipping.

-----

## 2. The four-layer model recapitulated

The five source tracks collapse cleanly into **four functional layers** stacked from the neural substrate up to the commercial product. Track 2 (social engagement) does not get its own layer — it sits between behavioral design and the slot layer as a *platform-specific instance* of universal behavioral principles.

### 2.1 Layer 1 — Neuroscience (T1)

**The findings the synthesis depends on:**

1. **Wanting ≠ liking** (Berridge/Robinson). Dopamine is the *incentive salience* signal, not the pleasure signal. Slots can be wanted without being liked — the long-term player population is overwhelmingly running on wanting, not hedonic enjoyment. (T1 §2.1)
1. **Reward prediction error is the engine** (Schultz). Dopamine fires on unexpected reward, not expected reward; variable-ratio schedules sustain the highest prediction-error rate. (T1 §2.3)
1. **Anticipation > consummation** (Knutson NAc). The ventral striatum activates more strongly during the gap *before* outcome than during outcome itself. This is the neural basis for “the spin is the product, not the result.” (T1 §3.1)
1. **Near misses recruit reward circuitry** (Clark 2009 fMRI; Chase & Clark 2010). Near-miss outcomes activate the ventral striatum *as if they were wins*, scaling with the player’s gambling severity. (T1 §4.2)
1. **Opponent-process / allostatic shift** (Koob). Repeated stimulation of the dopamine system shifts the baseline downward; over time the gambler plays to *relieve negative affect*, not to seek positive reward. This is the mechanism of escalation. (T1 §5.4)
1. **Ego depletion is NOT a load-bearing finding.** The Baumeister effect failed to replicate at d≈0.04. Do not architect harm-reduction strategies that depend on the player “running out of willpower.” (T1 §7.6)

### 2.2 Layer 2 — Behavioral design (T2 + T4)

**The findings the synthesis depends on:**

1. **Fogg B=MAP / Eyal Hook**. Behavior = Motivation × Ability × Prompt. The Hook = trigger → action → variable reward → investment. Slots are the canonical compressed Hook: trigger (idle reel), action (one tap), variable reward (the spin), investment (the next bet, fed by the prior). (T2 §2.1, §3.2)
1. **Variable reward is the active ingredient.** Among the four Eyal components, the variable-reward component carries the bulk of the engagement effect. (T2 §3.3)
1. **Cialdini’s principles compound on slots primarily through reciprocity (free spins, rakeback), commitment (deposit, sunk cost), and social proof (chat feeds, win tickers)**. Authority and liking are weaker on a stateless slot but reappear at the operator level. (T4 §3)
1. **Persuasive ≠ coercive.** The line is whether the player would, on reflection, endorse the technique. Disclosed gray is on the persuasive side; hidden gray is on the coercive side. (T4 §4.1)
1. **Belmont Report applied to design**: autonomy (informed, reversible choice), beneficence (do not deliberately harm), justice (do not concentrate harm on vulnerable subpopulations). (T4 §10)

### 2.3 Layer 3 — Sensory craft (T3)

**The findings the synthesis depends on:**

1. **Five-channel toolkit**: color, sound, haptics, motion, timing. Each channel has well-specified vocabulary; the synthesis treats them as composable. (T3 §1)
1. **Dixon’s LDW programme** (Addiction 2010): on losses-disguised-as-wins, *the audio cue is the dominant carrier* of the perceived-win effect. Visual cues without audio are much weaker. The implication: turning LDW audio off (or replacing it with neutral feedback) is the single highest-leverage harm-reduction move. (T3 §4.3, T5 §11)
1. **Apple Taptic vocabulary** is granular enough to encode win-tier choreography (3 classes × 5 impact styles × 3 notification types). Most Stake Engine competitors are not using it; this is a craft frontier. (T3 §6)
1. **Motion defaults**: iOS spring (0.55, 0.825), MD3 emphasized easing (0.2, 0, 0, 1). These should be the *floor* of polish, not the ceiling. (T3 §7)
1. **Anticipation timing**: typical reel-stop sequence 2500–4500ms, with selective extension to 6000ms on high-anticipation outcomes. Time is a *designed* sensory channel, not a free parameter. (T3 §8)

### 2.4 Layer 4 — Gambling / slot engineering (T5)

**The findings the synthesis depends on:**

1. **PAR sheet is the document of record** (T5 §2): RTP, hit frequency, volatility index, virtual reel weights, paytable, bonus trigger rate, RTP partition between base and feature.
1. **Telnaes patent (1984) is the structural origin of near-miss engineering**: virtual reels decouple symbol weight from physical reel position, allowing engineered near-miss density at no cost to the operator. (T5 §3)
1. **Revenue identity**: `revenue = bets/min × bet × edge × MINUTES`. The MINUTES term is the only one a designer controls without changing the math. Session-length engineering is the most powerful lever. (T5 §6)
1. **Volatility class drives player typology**: grinders favor low-vol/high-HF, chasers favor high-vol/low-HF with high max-win caps, casuals favor medium. The player a game attracts is largely set by volatility, not theme. (T5 §8)
1. **Stake Engine constraints are real** (T5 §14): no jackpots, no gamble feature, no early cashout, no progression systems. The game must be *fully stateless*.

### 2.5 How the layers stack

```
Layer 4 (Slot)         RTP, volatility, paytable, virtual reel weighting, bonus trigger rate
       ↑                            distributes outcomes that the schedule above samples
Layer 3 (Sensory)      Color, sound, haptics, motion, timing — the perceptual envelope
       ↑                            shapes the anticipation curve and outcome celebration
Layer 2 (Behavior)     Variable-reward schedule, Hook loop, Cialdini compounding
       ↑                            interprets perceived outcomes into wanting / commitment
Layer 1 (Neuro)        Dopaminergic prediction error, NAc anticipation, allostatic drift
                                    the substrate that all the above is acting on
```

**Synergies — where layers compose into more than their sum:**

- **Variable-ratio (L2) × cue-rich anticipation reel (L3) × engineered near-miss density (L4) = the maximally engaging spin.** This is the canonical Stake Engine high-vol product. Every dominant 2025 release on the platform is built on this triad.
- **LDW audio (L3) × small-win paytable (L4) × incentive salience (L1) = the LDW effect.** Remove any one of these and the effect collapses. This is *why* turning off LDW audio is so high-leverage: it severs the chain at the cheapest point.
- **Sunk-cost framing (L2) × within-bonus multiplier escalation (L4) × bright-celebration choreography (L3) = the “I just have to see this bonus through” state.** Within-spin or within-bonus, this is fully stateless.

**Redundancies — where multiple tracks describe one mechanism under different names:**

- T1’s “near miss” = T5’s “virtual-reel-engineered miss” = T4’s “loss aversion exploit.” One thing, three vocabularies.
- T2’s “variable reward” = T1’s “variable-ratio schedule” = T5’s “volatility class.”
- T3’s “anticipation reel stretch” = T1’s “anticipation-consummation gap” = T5’s “presentation-layer outcome reveal.”
- T4’s “dark pattern: confirmshaming” doesn’t appear in slots, but its sibling “sunk-cost escalation” does — as the within-bonus multiplier ladder.

**Conflicts — where the tracks actively disagree:**

- **T1 §9.3’s “inverse primitives” (design for autonomy, slow the loop, surface costs) vs. T5’s commercial reality on Stake.** The Stake Engine player is a crypto-native, high-volatility, bonus-buy-loving customer (T5 §10). A pure T1-inverse design is unlikely to capture revenue on the platform. This is the central tension that the B-vs-C variant split exists to resolve.
- **T3’s craft maximalism (use every sensory channel to its fullest) vs. T4’s persuasion ethics (do not exceed disclosed intensity).** Resolved in §6: high craft is fine; high craft used to mask harm is not. Sensory excellence in service of an honest game is the studio’s positioning.
- **T2’s social-feedback hooks vs. T5’s stateless mandate.** Most of T2’s playbook (streaks, leagues, hearts) is structurally unavailable. Worked through in §4.

-----

## 3. Universal versus platform-specific techniques

The cross-track map. For each universal technique, the right column states the neural mechanism that makes it transferable across slots, social feeds, and mobile games — i.e., why it appears in three tracks under three names.

### 3.1 Universal techniques (work across slots, feeds, mobile games)

|Technique                               |Why universal — neural mechanism                                                                                                                                                                                     |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Variable-ratio reinforcement**        |Schultz RPE is maximised under unpredictable reward (T1 §2.3). Slot spins, feed scrolls, and gacha pulls share this schedule.                                                                                        |
|**Anticipation-consummation gap**       |NAc activates during anticipation, not outcome (T1 §3.1). The reel stretch, the pull-to-refresh latency, and the loot-box opening animation are the same neural event.                                               |
|**Near-miss / partial-reward signaling**|Clark fMRI shows ventral-striatum activation on near-misses (T1 §4.2). The “almost matched 3 scatters” and the “you ranked #2 in the league this week” are isomorphs.                                                |
|**Negative reinforcement of relief**    |Allostatic baseline drift means continued engagement relieves negative affect (T1 §5.4). The compulsive checker of a notification badge and the compulsive spinner are running the same circuit.                     |
|**Cue richness / Pavlovian pairing**    |Repeated pairing of sensory cues with reward turns the cues themselves into incentive salience triggers (T1 §3.4). LDW audio, Snapchat notification chime, TikTok “for you” hum — same mechanism.                    |
|**Habit-loop consolidation**            |Repetition under reward shifts behavior from goal-directed (ventral striatum) to habitual (dorsal striatum) (T1 §6). After ~200 spins or ~200 scrolls, the user is no longer choosing.                               |
|**Sleep / late-night vulnerability**    |Sleep-deprived prefrontal cortex shows reduced control over limbic activation (T1 §7.4). Both slot revenue and social-feed time-on-app peak between 22:00–02:00. Targeting this window is universal-and-harmful.     |
|**Idle-state capture**                  |Default-mode-network engagement on idle states (Wilson 2014 shock study, T1 §7.5) makes users prefer mild stimulation to boredom. Both slot lobbies and infinite feeds exploit this; so does the Stake.com side-chat.|

### 3.2 Platform-specific to feeds (require state, social graph, or recommender)

These do not transfer to a stateless slot. T2 inventory:

- Streaks (Snapstreaks, Duolingo streaks) — requires cross-session counter
- Leagues, XP, level progression — requires per-player state
- Hearts / energy — requires depleting per-player resource
- Read receipts, last-seen — requires per-user state
- Algorithmic feed ranking (MSI, “for you”) — requires recommender + history
- Identity-capture metrics (likes, followers, karma) — requires social graph
- Inbox-zero / unread debt — requires unread counter
- Notifications as re-engagement triggers — requires push channel + user state

### 3.3 Platform-specific to slots (require outcome distribution + bet)

These appear in T5 and have no direct feed analog:

- **Losses Disguised as Wins (LDW)** — requires a paytable where win < bet
- **Virtual-reel-engineered near-miss** — requires Telnaes-style symbol-weight decoupling
- **Bonus feature with RTP partition** — requires splitting the math budget between base and feature
- **Feature-buy / bonus-buy** — requires a defined bonus state and a stake-multiplier price
- **Volatility class as a design lever** — requires a wagered distribution
- **Hold-and-spin / lock-and-respin** — requires a within-spin state machine
- **Cascade / tumble** — requires a chained outcome inside one bet
- **Megaways** — requires a per-spin reel-height randomizer
- **Cluster pays** — requires a topological win evaluator
- **Max-win cap** — requires an outcome-distribution truncation

**Implication for Eigengram’s portfolio thinking.** The universals are where the design IP is most reusable across future product lines (if the studio ever ships anything non-slot). The slot-specific list is where competitive differentiation actually lives on Stake Engine — because every studio has the same universals, but their craft on cluster vs. cascade vs. hold-and-spin differs.

-----

## 4. The stateless constraint

**Lead conclusion.** Stake Engine’s no-state mandate (no jackpots, gamble features, early cashouts, progression systems — confirmed in the platform’s published approval rules) **kills roughly half of the T2 social-engagement playbook**, **preserves the entire T5 slot-engineering playbook**, and **opens a category of within-spin “simulated state” mechanics that mimic cross-session progression inside one pre-computed outcome**.

### 4.1 Techniques that die under statelessness

These require persistent server-side state across rounds and cannot be implemented within Stake Engine’s pre-generated outcome model:

|Technique                                  |Source|Why it dies                                                   |
|-------------------------------------------|------|--------------------------------------------------------------|
|Streaks (daily login, consecutive-win)     |T2 §5 |Needs cross-session counter                                   |
|Hearts / energy bars                       |T2 §6 |Needs depleting resource                                      |
|Player XP / leagues                        |T2 §6 |Needs per-player progression record                           |
|Cross-spin narrative continuity            |T2 §7 |Needs persisted story state                                   |
|Real loss-chasing detection in-game        |T1 §8 |Needs session telemetry game-side                             |
|Per-player session governor (game-enforced)|T5 §14|RGS is stateless to the game; governance lives at the operator|
|In-game self-exclusion / cool-down         |T5 §14|Same                                                          |
|Personalized recommendation surface        |T2 §4 |No per-player model accessible to the game                    |

**Note on the governance items.** Many of the harm-reduction techniques in §6 below (session timer, reality check, deposit cap) *exist* on Stake.com — but they live on the **operator layer**, not the game layer. Eigengram’s game can surface them, link to them, and respect them, but cannot enforce them. This is the responsibility split documented in T5 §13.

### 4.2 Techniques that survive (bake into the pre-computed outcome library)

These are properties of the outcome distribution itself, not of cross-round state. They survive without modification:

|Technique                       |Where it’s baked in                                   |
|--------------------------------|------------------------------------------------------|
|Variable-ratio schedule         |RTP × volatility distribution over the outcome library|
|Near-miss density               |Virtual-reel weighting per the Telnaes pattern (T5 §3)|
|LDW frequency                   |Paytable × bet structure (T5 §11)                     |
|Bonus trigger rate              |Weighted scatter outcomes in the library              |
|Anticipation reel stretch       |Presentation-layer timing keyed off outcome class     |
|Win-celebration choreography    |Presentation-layer keyed off win-tier band            |
|Sensory reinforcement layering  |T3 specs applied at outcome-class granularity         |
|Cue richness (Pavlovian pairing)|Symbol art + sound + haptic mapping in the asset pack |

### 4.3 Techniques that simulate state within one outcome

These are the **within-spin and within-bonus** mechanics that *feel* stateful to the player but are encoded as one pre-computed outcome in the file:

- **Cascade / tumble** — the chained win sequence inside one paid spin
- **Hold-and-spin** — the respin sequence triggered by 3+ money symbols, played out as one outcome
- **Buy-feature / bonus-buy** — the bought bonus sequence as one outcome (with its own internal cascade, multiplier escalation, etc.)
- **Sticky / increasing multipliers within a bonus** — multiplier ladder is part of the bonus-outcome record
- **Within-bonus “save” mechanics** (e.g., one retry within a bonus) — encoded as branching within one outcome record
- **Symbol collection within a bonus** — encoded as the bonus’s internal counter

**This is where Eigengram’s craft sits on Stake Engine.** The platform forbids the cross-round “Snapstreak” but actively encourages the within-bonus “I just need one more wild” — and the within-bonus sequence can be as elaborate as the studio is willing to author. Hacksaw, Nolimit City, and ELK have built their reputations on the *interior* complexity of these single-outcome bonus sequences. 

### 4.4 Stateful → stateless translation table

For each major engagement technique from T2 that requires cross-round state, the closest Stake-Engine-available stateless analog:

|Stateful (T2)                    |Closest stateless analog on Stake Engine                                                                                 |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------|
|Daily-login streak               |“Daily-themed” lobby placement (operator-controlled); within-game “today’s lucky symbol” baked into outcome library      |
|XP / leveling                    |Within-bonus collection mechanic (collect symbols inside one bonus round)                                                |
|League / leaderboard             |Operator-level race / tournament (Stake’s Daily Race) — not game-side                                                    |
|Hearts / energy regen            |None. Don’t try to simulate; this is fundamentally cross-session.                                                        |
|Streak freeze / save             |Within-bonus “second-chance” retry baked into the bonus outcome                                                          |
|Notification ping                |Operator-level push (Stake handles this)                                                                                 |
|Identity capture (handle, avatar)|Operator-level (Stake account); game gets only an opaque session ID                                                      |
|Narrative continuity             |Per-game “chapter” theming across a *series of games* (Le Bandit → Le Pharaoh → Le Viking,  ELK and Massive both do this)|

-----

## 5. The transferable design vocabulary

The master glossary. **32 terms.** Each term is defined, traced to its source track(s), and stated as a measurable parameter where the parameter is meaningful. The intent: any Eigengram slot concept can be fully described in 10–20 of these parameters.

### 5.1 Math / distribution layer

```
RTP                     Return to Player. Long-run % of wagered money returned.
                        T5 §2. Range typical 92–97. Stake Engine commercial
                        norm 96.0–96.5. KSA-compat allows operator variants
                        down to ~94.

HIT_FREQUENCY           Fraction of spins yielding any payout > 0.
                        T5 §2. Typical 0.18–0.35 base game.

VOLATILITY_INDEX        Standard deviation of per-spin return, often
                        normalised to bet. T5 §8. Classes: low (<10),
                        medium (10–20), high (20–40), extreme (>40).

MAX_WIN_CAP             Truncation ceiling on outcome distribution, as
                        bet multiple. T5 §2, §7. Stake Engine norm
                        5,000×–50,000×; Nolimit extreme 150k–500k×.

NEAR_MISS_DENSITY       Fraction of losing outcomes that present as
                        near-miss to the player. T1 §4.2, T5 §3.
                        Commercial norm ~0.05–0.12 of all spins.

LDW_RATE                Fraction of spins where return > 0 but return < bet.
                        T3 §4.3, T5 §11. Higher in cluster/Megaways formats.
                        Norm 0.10–0.25 of all spins.

BONUS_TRIGGER_RATE      Probability of bonus feature triggering per spin.
                        T5 §2. Norm 1/120 to 1/250.

RTP_PARTITION           Fraction of total RTP delivered through the
                        bonus feature vs base game. T5 §9.
                        Modern high-vol norm: 50–80% via feature.

VOLATILITY_VARIANCE_    Headroom in the variance budget before the
BUDGET                  game becomes uncomfortably swingy for its
                        target player typology. T5 §8.
```

### 5.2 Schedule / temporal layer

```
SPIN_CYCLE_FLOOR        Minimum time per spin. T3 §8, T5 §14.
                        UKGC mandate 2500ms; B-default 2500ms;
                        C-variant 2000ms; turbo 1500ms (off by default).

ANTICIPATION_CURVE      Timing function from spin trigger to outcome
                        reveal, ms across the reel-stop sequence.
                        T3 §8. Typical 2500–4500ms, with selective
                        extension to 6000ms on high-anticipation outcomes.

ANTICIPATION_REEL_      Extension applied to the final reel when 2 of 3
STRETCH                 scatters are already visible. T3 §8, T5 §3.
                        Norm +500–1500ms. >2000ms is gray-zone manipulative.

WIN_CELEBRATION_        Duration of the win-confirmed sensory burst, by
DURATION                win-tier band. T3 §6. Typical: small 400ms,
                        medium 1200ms, large 2500ms, mega 4500ms+.

DEAD_TIME_MIN           Time per spin in which nothing is happening
                        perceptually. T3 §8. Target <200ms.

DOPAMINE_SPIKE_SHAPE    The audio + visual + haptic triad at outcome
                        reveal. T1 §3, T3 §1, §6. Should be coherent
                        across channels (no audio without haptic).
```

### 5.3 Sensory layer

```
SENSORY_REINFORCEMENT_  How many of the 5 channels (colour, sound,
LAYERING                haptic, motion, timing) are recruited at each
                        win-tier band. T3 §1. Norm: small win 3/5,
                        medium 4/5, large 5/5.

LDW_AUDIO_POLICY        ON | NEUTRAL | OFF. T3 §4.3, T5 §11.
                        B-default = NEUTRAL (Dixon-mitigation);
                        C = ON; KSA-compat = OFF.

NEAR_MISS_AUDIO_POLICY  ON | DAMPENED | OFF. T1 §4.2, T3 §4.
                        B-default = DAMPENED; C = ON; KSA-compat = OFF.

WIN_TIER_CHOREOGRAPHY   Discrete win-tier bands (e.g., small / medium /
                        large / mega / max-win) with distinct
                        choreographies. T3 §6. Typical 4–6 bands.

CUE_RICHNESS_INDEX      Composite score (0–10) of how densely the
                        symbol art, soundscape, and motion design
                        carry meaningful information. T3 §3.

MACHINE_ZONE_           How much the visual + audio composition
AFFORDANCE              affords drift into the "machine zone"
                        (Schüll). T1 §7.5, T3 §4. Higher = more harm signal.
```

### 5.4 Cognitive / behavioral layer

```
ILLUSION_OF_CONTROL_    Surfaces that suggest skill / agency where
SURFACE                 there is none (quick-stop, gamble button, etc.).
                        T4 §6, T5 §14. UKGC explicitly bans quick-stop.

SUNK_COST_LOOP_DEPTH    How elaborate the within-bonus escalation
                        is (collection bars, multiplier ladders).
                        T4 §7. 0 = none, 5 = full multi-stage bonus
                        with multiple internal commitments.

SESSION_EXTENSION_      The architectural pressure of the game toward
ARCHITECTURE            longer sessions. T1 §6, T5 §6.

EGO_ENGAGEMENT_         Degree to which outcomes are framed as player
MULTIPLIER              skill / achievement. T4 §3 (commitment), T2 §6
                        (identity capture). Slots have low headroom
                        here vs. feeds; relevant for feature-buy framing.

ANTICIPATION_FREEZE_    The hold-still moment before final reveal.
DURATION                T3 §8, T1 §3.1. The single highest-leverage
                        timing parameter for engagement.
```

### 5.5 Social / identity layer (limited under statelessness)

```
CHAT_OVERLAY_SOCIAL_    Whether the game surfaces Stake.com's live chat
PROOF                   feed of other players' wins. T2 §4, T4 §3.
                        Operator-level on Stake; game can opt in/out.

RECENT_BIG_WIN_TICKER   Same as above, scrolling win feed.

PROVABLY_FAIR_          Visibility and accessibility of the seed /
TRANSPARENCY_SURFACE    hash verification UI. T5 §10.
                        Crypto-native expectation. Eigengram opportunity:
                        make this front-and-center, not buried.
```

### 5.6 Harm-reduction layer

```
REALITY_CHECK_          Frequency of optional session-time popups.
CADENCE                 T4 §10, T5 §13. B-default = every 30 min,
                        on by default; C = every 60 min, off by default;
                        KSA-compat = every 15 min, on and non-dismissable.

FIAT_BALANCE_           Whether the player sees fiat (€/$) alongside
VISIBILITY              crypto. T4 §6, T5 §14. B = always on; C = toggle;
                        KSA-compat = mandatory.

TURBO_POLICY            Turbo (faster spin) availability. T5 §14.
                        B = off by default, requires intent to enable;
                        C = on by default; KSA-compat = removed.

AUTOPLAY_POLICY         Autoplay availability. T5 §14, KSA enforcement
                        2025. B = NOT IMPLEMENTED (KSA-aligned);
                        C = available with spin cap; KSA-compat = removed.

MAX_STAKE_SURFACE       Whether max stake is clearly displayed and
                        clickable. T4 §10. B/C = visible; KSA-compat
                        = visible + per-spin warning above threshold.

KSA_COMPAT_BUILD_FLAG   Config flag enabling KSA/UKGC-compatible build:
                        AUTOPLAY=off, TURBO=off, LDW_AUDIO=off,
                        BONUS_BUY=off, SPIN_CYCLE_FLOOR=2500,
                        REALITY_CHECK=15min mandatory. T5 §14.

POST_SPIN_              Optional clear breakdown of bet, return,
BREAKDOWN_SCREEN        net delta after a spin or session. T4 §10.
                        B = available; C = absent; KSA-compat = on.
```

**Coverage check.** Any Eigengram slot concept should be describable by selecting ~15 of these parameters and assigning values. If a concept cannot be expressed in this vocabulary, either the vocabulary is incomplete (extend the glossary) or the concept is doing something that does not fit the platform.

-----

## 6. The ethical envelope

**Lead conclusion.** Three tiers — defensible, gray, over-the-line — map cleanly across all four layers. Eigengram’s B variant uses gray techniques *with disclosure*; the C variant uses gray techniques *as the market does*; both variants exclude over-the-line techniques unconditionally. KSA-compat is a third build that drops gray entirely.

### 6.1 Defensible (no harm signal, regulator-tolerant)

|Technique                                                    |Source            |
|-------------------------------------------------------------|------------------|
|Provably-fair seed/hash disclosure surface                   |T5 §10            |
|Fiat balance always visible                                  |T4 §6, T5 §14     |
|Max-win cap stated up-front in the game info                 |T5 §2             |
|Honest volatility labeling (low/medium/high/extreme)         |T5 §8             |
|Optional session timer                                       |T4 §10            |
|Transparent RTP per game                                     |T5 §2, KSA mandate|
|Real-time loss display (running net)                         |T4 §10            |
|Post-spin breakdown screen                                   |T4 §10            |
|Optional turbo with no autoplay                              |T5 §14            |
|Tasteful win-celebration choreography for real wins (not LDW)|T3 §6             |
|Sensory craft (haptics, motion polish) on real outcomes      |T3 §6             |

Defensible techniques **should be the loud, visible features of every Eigengram game.** The studio’s positioning is “craft + transparency”; this list is the substantive form of that positioning.

### 6.2 Gray zone (mixed evidence, jurisdictional variation, debated)

|Technique                                          |Source         |Where the line bends                                       |
|---------------------------------------------------|---------------|-----------------------------------------------------------|
|Standard near-miss density (within commercial norm)|T1 §4.2, T5 §3 |Above commercial norm → over-the-line                      |
|LDW with audio enabled                             |T3 §4.3, T5 §11|Dominant Dixon harm cue; B variant uses NEUTRAL            |
|Bonus-buy / feature-buy                            |T5 §9          |Banned in UK 2019,   MGA permitted, Stake-Curaçao permitted|
|High volatility classes (VI > 30)                  |T5 §8          |Player-attracted typology overweights chasers              |
|Chat-overlay social proof of other wins            |T2 §4          |Survivorship bias by design                                |
|Multipliers escalating within a feature            |T4 §7, T5 §9   |Sunk-cost amplifier                                        |
|Anticipation reel stretch > 4000ms                 |T3 §8          |Over the Dixon-derived comfort threshold                   |
|Win-celebration on LDW                             |T3 §6          |Active LDW manufacture                                     |

### 6.3 Over the line (strong harm signal, regulators acting, consensus against)

These are excluded **in both B and C variants** without exception:

- Virtual reels deliberately weighted to produce near-miss above commercial norm (T5 §3 — Telnaes patent baseline is bad enough)
- Targeting identified problem spenders with feature unlocks
- Hidden fiat balance / credits-only display
- Uncapped autoplay with no spin or loss limit (KSA banned;  T5 §14)
- Sound on LDW with no off-switch (Dixon-validated harm; T3 §4.3)
- Deceptive max-win marketing (“up to 500,000×” with sub-0.0001% probability without disclosure)
- Mechanics deliberately designed to trigger loss-chasing (T1 §6, T4 §7)
- Quick-stop / “skill stop” implying agency over outcome (T4 §6, UKGC banned)
- Loss-disguised celebration effects (UKGC banned, T5 §14)

### 6.4 B variant — what’s used, what’s disclosed, what’s excluded

**Used WITH disclosure:**

- **Bonus-buy** — offered, but with a “this is a high-variance product; you may lose your entire purchase” surface on first use of the buy button per session, and the buy-RTP is shown alongside the base-RTP. (T5 §9)
- **High volatility** — labelled clearly in the game info as “high” or “extreme”; the max-loss potential is shown. (T5 §8)
- **Near-miss density** — held at commercial norm, not above. The studio’s PAR sheet documents the near-miss-rate as a deliberate design parameter, not an accident. (T5 §3)
- **LDW** — `LDW_AUDIO_POLICY = NEUTRAL`. The win-confirmation chord is replaced by a neutral feedback sound on LDW outcomes. The visual still tallies the partial return because hiding it would be dishonest in the other direction.
- **Within-bonus multiplier escalation** — used, but the bonus is finite (defined number of free spins or cascades, not open-ended).

**Excluded entirely from B:**

- Autoplay (KSA-aligned; Eigengram home-jurisdiction posture)
- Quick-stop / skill-stop
- Anticipation reel stretch > 4000ms on standard outcomes (>4000ms reserved for genuine 2-of-3-scatter moments)
- Win-celebration on LDW (the choreography is gated on `return > bet`)

### 6.5 C variant — what’s matched to market

The C variant is the studio’s documented option for commercial parity. Per game, the producer decides which gray techniques to flip from the B baseline:

|Parameter                      |B value        |C value      |Trade-off                        |
|-------------------------------|---------------|-------------|---------------------------------|
|`LDW_AUDIO_POLICY`             |NEUTRAL        |ON           |+engagement; +Dixon harm signal  |
|`TURBO_POLICY`                 |off-by-default |on-by-default|+revenue/min; -reflective control|
|`BONUS_BUY`                    |with disclosure|standard     |revenue uplift; chasing risk     |
|`ANTICIPATION_REEL_STRETCH`    |≤4000ms        |up to 6000ms |+arousal; +near-miss intensity   |
|`REALITY_CHECK_CADENCE`        |30 min on      |60 min off   |-friction; -player welfare       |
|`FIAT_BALANCE_VISIBILITY`      |always on      |toggle       |-friction; -loss legibility      |
|`MAX_STAKE_SURFACE`            |prominent      |standard     |minimal                          |
|Within-bonus multiplier ceiling|bounded        |uncapped     |-predictability for player       |

**The reputational/regulatory exposure of shipping C-only.** A C-only studio is fine *today* on Stake-Curaçao. It is exposed if (a) Eigengram ever applies for a KSA, UKGC, MGA, or Spelinspektionen licence directly; (b) the EU DSA’s “manipulative design” provisions are interpreted to reach gambling design (T4 §9); (c) Stake itself faces a jurisdictional event (it has already exited the UK market). The C-only studio has to rebuild. The B-default-with-C-toggle studio has to flip a config.

### 6.6 Recommendation for Eigengram

1. **B-default.** Ship every game as B unless there is a specific revenue projection that justifies C.
1. **C-documented per game.** If C is shipped, the producer must write a one-page memo: which gray levers are flipped, the revenue rationale, the reputational risk note. File it in `eigengram-design-docs/games/{slug}/c-variant-memo.md`.
1. **KSA-compat is a build, not an afterthought.** Every game’s repo has `config/variant-{B,C,KSA}.json`. The KSA build sets `AUTOPLAY=off, TURBO=off, LDW_AUDIO=off, BONUS_BUY=off, SPIN_CYCLE_FLOOR=2500, REALITY_CHECK=15min, MAX_WIN_DISPLAY=verbose`. It must build green in CI from day one — not “we’ll figure that out later.”
1. **No game ships without the KSA build at least compiling.** Even if Eigengram has zero KSA distribution today, the structural exercise of forcing KSA-compat to compile catches the worst design accidents.

-----

## 7. Competitive landscape on Stake Engine and the underexploited space

**Lead conclusion.** Stake Engine’s first year (April 2025–April 2026) is dominated by a tight cluster: **high-volatility cluster/cascade games with bright cartoon aesthetics (food, animals, pixel-retro)** plus **a smaller dark-horror cluster aping Nolimit City**. The underexploited cells are (a) medium-volatility sensory-craft-led titles, (b) provably-fair-transparent “ethical disclosure” slots, (c) cross-cultural themes outside the candy/Western/horror/mythology cluster, and (d) anything that leans on T3-level haptic and motion craft.

### 7.1 Who is publishing on Stake Engine

Confirmed from the Stake Engine catalogue and trade-press coverage (Stake.com lobby, iGamingToday June 2025, NEXT.io, Bettors Insider, Roshtein guide):

|Studio                                                                                       |Notable Stake-Engine titles                                                                                                                                    |Pattern                                                                               |
|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
|**Massive Studios**                                                                          |Jawsome (#17 by total bets Q1 ’25), Serpentina (#23),  Drac Stacks, Bonsai Banzai, Le Bandit, Le Pharaoh, Le Viking, Le King, Le Zeus, Le Cowboy, BattleSheeps |Cluster pays, multi-themed series, cartoon aesthetic, high-vol, super-cascade variants|
|**Twist Gaming**                                                                             |Samurai Dogs Unleashed (#25),  Realm of Rats, Lab of Lunacy, Pixel Farm (>1M bets/month), Pixel Cafe (>3M bets/month), Biker Bucks                             |Pixel-art aesthetic, animal/quirky themes, hold-and-spin and cluster                  |
|**Paperclip Gaming**                                                                         |Deadspin Bonanza, Pinball Peak, Candy Party, Scroll Keeper                                                                                                     |Hot indie; candy/arcade theme, cluster pays                                           |
|**Titan Gaming**                                                                             |Puffer Stacks, Dragon Fiesta, Drop the Boss, Pixel Castle                                                                                                      |Stacks mechanic, cartoon                                                              |
|**Mirror Image Gaming, 18 Gaming, MadLab Gaming, Rubber Duck Gaming, Shady Lady, Rise Games**|Various                                                                                                                                                        |Smaller indies; varied                                                                |
|**BGaming**                                                                                  |Some Stake distribution                                                                                                                                        |Bonus-buy heavy, mid-vol to high-vol                                                  |

Plus the dominant non-Stake-Engine studios that crypto-native players also encounter in the Stake.com lobby: **Pragmatic Play** (Sweet Bonanza, Gates of Olympus,  Sugar Rush — the candy/scatter-pays cluster), **Nolimit City** (San Quentin, Tombstone, Mental — extreme volatility, dark themes, xMechanics, 100,000×–500,000× max wins), **Hacksaw Gaming** (Wanted Dead or a Wild, Chaos Crew, Stack ‘Em — high-vol cluster, configurable RTP, Wild West and crime themes), **Push Gaming** (Jammin’ Jars — cluster, fruit), **ELK Studios** (Pirots series — cluster, hold features),  **Play’n GO** (Book of Dead and successors — payline classic).

### 7.2 Dominant patterns (Stake Engine specifically)

1. **Volatility class** — high or extreme dominates. Medium-vol is rare. Low-vol is essentially absent.
1. **Mechanic family** — cluster pays + cascade is the modal pair. Hold-and-spin is the second cluster. Classic paylines are present but not commercially leading.
1. **Theme cluster** —
- Candy / sweets / food (Candy Party, Sugar Rush, Sweet Bonanza, Le Pharaoh confectionery, Bonsai Banzai) — saturated
- Animal cartoony (Jawsome shark, Samurai Dogs, Puffer Stacks, Dragon Fiesta, BattleSheeps, Biker Bucks) — saturated
- Pixel-retro / arcade (Pixel Farm, Pixel Cafe, Pixel Castle, Pinball Peak) — emerging cluster, possibly saturating
- Mythology / cultural (Le Pharaoh, Le Viking, Le Zeus, Le King, Serpentina, Realm of Rats) — partially saturated by Massive’s series
- Dark / horror (Drac Stacks, Lab of Lunacy, Scroll Keeper, Sew) — present but lighter than the Nolimit “extreme” cluster
- Heist / crime — light, mostly Hacksaw external
1. **Max-win caps** — Stake Engine titles tend to cluster 5,000×–25,000×. The 100k+ extreme cap is still Nolimit’s signature off-platform.
1. **Bonus-buy as default** — yes. Most Stake Engine titles include feature-buy.
1. **Sensory craft** — most titles use stock-grade motion and audio. Haptic design is essentially absent. This is the craft gap.

### 7.3 Saturated cells

Each of these has 5+ active titles and at least one breakout hit:

- High-vol cluster pays + candy theme + bonus-buy
- High-vol cluster + cartoon-animal theme + bonus-buy
- High-vol pixel-retro + hold-and-spin
- Extreme-vol dark-horror (off-Stake-Engine, but the comparison set the players see)
- Mythology (Egyptian / Norse / Greek) on cluster or Megaways

### 7.4 Underexploited cells

|#|Concept direction                                                                                                                                                                                                                      |Why open                                                                                                                            |Why plausibly viable                                                                                              |
|-|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
|1|**Medium-volatility, sensory-craft-led, cluster or cascade**, with extreme polish on Apple Taptic + spring motion + audio composition.                                                                                                 |Everyone is chasing the extreme-vol bonus-buy crowd; the medium-vol casual is underserved on Stake.                                 |T5 §8 player typology — casuals are a real cohort; T3 craft is differentiating.                                   |
|2|**Ethical-disclosure slot** — provably-fair UI as the *aesthetic centerpiece*, with the RTP, hit-frequency, volatility, and seed/hash literally visible during play. Theme: “the casino backstage.”                                    |No one in Stake Engine’s first wave has tried this; it goes against the prevailing aesthetic.                                       |Crypto-native players self-report as caring about provable fairness; the aesthetic of transparency *is* the genre.|
|3|**Non-Western cultural themes** — Iranian, North African, South-East Asian, Andean, West African motifs. Done with research (not pastiche).                                                                                            |The Massive “Le” series uses French diminutives but the actual themes are Western-mythology recoded; genuine cross-cultural is open.|Crypto-gambler demographic is global, not US/EU only.                                                             |
|4|**“Slow-burn” anticipation craft** — payline or low-ways game where every spin has a fully-composed anticipation-reel-stretch musical phrase. Treat each spin as a 4–6 second composition, not a spin.                                 |Everyone is chasing turbo. The reflective player is underserved.                                                                    |Pairs naturally with KSA-compat; ages well as regulators tighten.                                                 |
|5|**Skill-flavored slot** (note: not actual skill, but *agency-feeling* mechanics that don’t cross into illusion-of-control deception). E.g., “choose your bonus mode before the spin” — fully disclosed, deterministic RTP across modes.|Closest analog is Hacksaw’s pick-bonus pattern, but the field is shallow.                                                           |Differentiation that doesn’t depend on max-win arms race.                                                         |

### 7.5 The craft gap (the studio’s actual edge)

Across the Stake Engine catalogue, the median title uses generic motion (linear easing, no spring), stock audio, and zero haptic vocabulary. T3’s specs (iOS spring 0.55/0.825, MD3 emphasized easing, Apple Taptic 3×5×3 vocabulary, anticipation timing) are a moat the studio can credibly invest in. The benefit compounds: a craft-led game ages better, ports to KSA-compat without losing identity, and is harder to clone than a math model.

-----

## 8. The concept evaluation rubric

**How to use this rubric.** For any candidate Eigengram concept, score each row 0–5 on the engagement axis (E) and 0–5 on the harm axis (H). Sum the two axes separately. **Apply the threshold rules at the bottom.** Where the B and C variants diverge, score B for the B-variant build and C for the C-variant build; the harm threshold is variant-specific.

Notation: `[E /H]` per cell.

### 8.1 Math

|Row|Vocabulary term   |Scoring guide                                                                 |B threshold    |C threshold    |
|---|------------------|------------------------------------------------------------------------------|---------------|---------------|
|M1 |RTP               |E: 96.5=2, 96.0=3, 95.0=4; H: <94 = 4, 94–95.5 = 2, 95.5–97 = 1               |RTP ≥ 95.5     |RTP ≥ 94.0     |
|M2 |Volatility class  |E: low=1, med=3, high=4, extreme=5; H: low=0, med=1, high=3, extreme=5        |VI ≤ 30        |VI ≤ 45        |
|M3 |Hit frequency     |E: 0.15=2, 0.25=4, 0.35=3 (over-hitting bores); H: very low HF on high-vol = 3|HF ≥ 0.18      |HF ≥ 0.14      |
|M4 |Max-win cap       |E: 1000×=1, 10000×=3, 50000×=4, 100k+=5; H: scales similarly                  |cap ≤ 25,000×  |cap ≤ 50,000×  |
|M5 |Bonus trigger rate|E: 1/100=4, 1/200=3, 1/400=2; H: very low rate on bonus-buy game = +2         |trigger ≥ 1/300|trigger ≥ 1/500|

### 8.2 Schedule / temporal

|Row|Term                            |Scoring                                                                                |B threshold                   |C threshold             |
|---|--------------------------------|---------------------------------------------------------------------------------------|------------------------------|------------------------|
|S1 |Anticipation curve total ms     |E: 2500=2, 3500=4, 5000=4, 6000=3; H: >4000 default = 3, >6000 = 5                     |≤ 4000 default, 6000 selective|≤ 6000 default          |
|S2 |Win-celebration duration tiering|E: 4+ tiers = 4; H: celebration on LDW = 5                                             |LDW celebration off           |LDW celebration optional|
|S3 |Dead time                       |E: <200ms = 4; H: pacing-driven, not punitive                                          |<200ms                        |<200ms                  |
|S4 |LDW rate                        |E: 0.20=3 (engagement up); H: rate × audio policy. With NEUTRAL audio H=1; ON audio H=4|rate ≤ 0.20, audio NEUTRAL    |rate ≤ 0.30, audio ON   |

### 8.3 Sensory

|Row|Term                                                                 |Scoring                                                      |B threshold|C threshold|
|---|---------------------------------------------------------------------|-------------------------------------------------------------|-----------|-----------|
|Sn1|Cue richness index                                                   |E: 0–10 scaled to 0–5; H: 0 (cue richness is craft, not harm)|≥ 7        |≥ 5        |
|Sn2|Sensory reinforcement layering (channels recruited at large-win tier)|E: 5/5=5; H: 0                                               |5/5        |5/5        |
|Sn3|Win-tier choreography (number of distinct bands)                     |E: 4–6 bands = 4                                             |≥ 4        |≥ 3        |
|Sn4|Haptic vocabulary depth                                              |E: zero-haptic=1, 3-impact mapped=4; H: 0                    |depth ≥ 3  |depth ≥ 1  |

### 8.4 Mechanic

|Row|Term                           |Scoring                                                                                     |B threshold        |C threshold     |
|---|-------------------------------|--------------------------------------------------------------------------------------------|-------------------|----------------|
|Mc1|Feature complexity             |E: 1 bonus mode=2, 3 modes=4; H: 0 directly                                                 |≥ 2 modes          |≥ 1 mode        |
|Mc2|Feature-buy presence           |E: yes=3 (revenue), 0 (engagement is in base); H: 4 if undisclosed, 2 if disclosed          |buy WITH disclosure|buy standard    |
|Mc3|Cascade/cluster vs. paylines   |E: cluster/cascade = 4 (modern expectation), paylines = 2; H: cascade increases LDW rate, +1|n/a                |n/a             |
|Mc4|Hold-and-spin depth            |E: shallow=2, mid=4, deep=5; H: 1 (single-outcome state, low risk)                          |n/a                |n/a             |
|Mc5|Within-bonus multiplier ceiling|E: uncapped=5, capped=3; H: uncapped=3, capped=1                                            |capped             |uncapped allowed|

### 8.5 Social / transparency

|Row|Term                       |Scoring                                                                           |B threshold|C threshold|
|---|---------------------------|----------------------------------------------------------------------------------|-----------|-----------|
|T1 |Provably-fair surface      |E: 0 (it’s a transparency move, not engagement); H: −2 (negative harm, beneficial)|prominent  |present    |
|T2 |Fiat-balance visibility    |E: 0; H: hidden=4, toggle=2, always-on=0                                          |always on  |toggle     |
|T3 |RTP disclosure in game info|E: 0; H: hidden=4, present but buried=1, prominent=0                              |prominent  |present    |
|T4 |Chat overlay / win ticker  |E: 3; H: 2                                                                        |opt-in     |default-on |

### 8.6 Harm-reduction

|Row|Term                      |Scoring                                         |B threshold |C threshold |
|---|--------------------------|------------------------------------------------|------------|------------|
|H1 |Autoplay policy           |E: off=0, on=3; H: on=5, capped=2, off=0        |off         |capped      |
|H2 |Turbo policy              |E: off=0, on=2; H: on-default=3, opt-in=1, off=0|opt-in      |on-default  |
|H3 |Reality check cadence     |E: 0; H: none=4, hourly=1, 30min=0              |30min on    |60min off   |
|H4 |KSA-compat build readiness|E: 0; H: not built=5, builds in CI=0            |builds in CI|builds in CI|
|H5 |Max-stake surface         |E: 0; H: hidden=2, visible=0                    |visible     |visible     |

### 8.7 Aggregating

```
ENGAGEMENT_SCORE = sum of E values across all rows
HARM_SCORE = sum of H values across all rows

Rows total ~22, so E and H each in 0–110 range.

Thresholds (calibrated against the rubric structure):
  HARM_SCORE > 18  → do not ship in B variant (rework or drop)
  HARM_SCORE > 24  → review even for C variant (executive sign-off)
  HARM_SCORE > 32  → drop the concept entirely

  ENGAGEMENT_SCORE < 35 → game is unlikely to find market on Stake Engine.
                          Reconsider — either lift engagement or position as
                          a KSA-compat ethical-disclosure title for a
                          different distribution path.
```

The rubric is **directional, not actuarial.** Two concepts within 5 points of each other on either axis are not meaningfully distinguished. Treat the rubric as a forcing function for honest conversation across the producer, math, and design seats — not as an oracle.

-----

## 9. Portfolio strategy and the axes of differentiation

**Lead conclusion.** Ship a portfolio across orthogonal cells. Most slots die fast; the question is which combinations have asymmetric upside. The portfolio heuristic: **cover 4–6 orthogonal cells before doubling down on any one**.

### 9.1 The orthogonal axes

|Axis                        |Cells                                                                                               |
|----------------------------|----------------------------------------------------------------------------------------------------|
|**(a) Volatility class**    |low / medium / high / extreme                                                                       |
|**(b) Mechanic family**     |payline / ways / cluster / hold-and-spin / cascade / hybrid                                         |
|**(c) Sensory style**       |cartoon / cinematic / minimalist / horror-dark / cyberpunk / classic-fruit / mythology / pixel-retro|
|**(d) Theme**               |fantasy / sci-fi / heist / food / animals / mythology / horror / sports / cultural-specific         |
|**(e) Feature-buy presence**|none / single-tier / multi-tier                                                                     |
|**(f) Ethical envelope**    |B-only / B+C / B+C+KSA                                                                              |

That’s 4 × 6 × 8 × 9 × 3 × 3 ≈ 15,000 cells, of which maybe 500 are commercially plausible at all.

### 9.2 Saturated cells (avoid doubling up)

- **High-vol / cluster / cartoon / food / multi-tier buy / C** — Massive, Paperclip, BGaming territory; clone risk
- **High-vol / cascade / pixel-retro / arcade / single-tier buy / C** — Twist territory
- **Extreme-vol / cluster or ways / horror-dark / prison or asylum / multi-tier buy / C-only** — Nolimit territory
- **High-vol / ways / mythology / Greek-Norse-Egyptian / single-tier buy / C** — Pragmatic-style; field is heavy
- **High-vol / cluster / cartoon / animal-cute / single-tier buy / C** — Twist/Massive overlap

### 9.3 Open cells (target list)

|# |Volatility|Mechanic                        |Sensory                                   |Theme                                          |Feature-buy          |Envelope|
|--|----------|--------------------------------|------------------------------------------|-----------------------------------------------|---------------------|--------|
|1 |medium    |cluster                         |minimalist                                |cultural-specific (e.g., Persian miniature)    |single-tier disclosed|B+KSA   |
|2 |medium    |cascade                         |cinematic                                 |sci-fi-noir (not cyberpunk)                    |none                 |B+C+KSA |
|3 |high      |hold-and-spin                   |cartoon                                   |sports (cycling, sailing — not football)       |single-tier disclosed|B+C     |
|4 |medium    |hybrid (cluster + hold-and-spin)|classic-fruit modernised                  |food (savoury, not candy)                      |none                 |B+KSA   |
|5 |low-med   |payline                         |minimalist                                |“casino backstage” provably-fair aesthetic     |none                 |B+KSA   |
|6 |high      |ways                            |cinematic                                 |heist (specific period — Edo-era, Belle-Époque)|single-tier disclosed|B+C     |
|7 |medium    |cascade                         |horror-dark (Gothic, not Nolimit-edgelord)|folklore-specific (Slavic, West African)       |single-tier disclosed|B+C     |
|8 |high      |cluster                         |cyberpunk-restrained                      |finance / market-cycle metaphor                |multi-tier disclosed |B+C     |
|9 |extreme   |hybrid                          |minimalist                                |abstract-geometric                             |single-tier disclosed|B+C     |
|10|medium    |hold-and-spin                   |cinematic                                 |nature (deep-sea, alpine)                      |none                 |B+KSA   |

### 9.4 Portfolio diversification heuristic

- **First 4 titles**: cover 4 distinct cells across (a, b, c, d). Do not repeat any cell value.
- **Titles 5–6**: cover 2 more cells. By title 6, the studio has tested 4 distinct sensory styles, 4 mechanics, 4 themes, and at least 3 volatility classes.
- **Title 7 onward**: doubling down is permitted, but only on a cell where titles 1–6 have shown signal.
- **Always**: at least one B+KSA build in the first 4. This protects against a Stake-jurisdictional surprise and forces the team to maintain KSA-compat tooling.

### 9.5 The “one hit” hypothesis

The math says most slots die in their first 90 days. Of Stake Engine titles, the public top-50 has ~3 names (Jawsome, Serpentina, Samurai Dogs) generating a disproportionate share of the $3.31B annual turnover the platform reports.  **Most studio-output is statistical noise; the portfolio question is which cells have asymmetric upside.**

Asymmetric-upside hypotheses for Eigengram:

1. **Craft moat** — a sensory-led medium-vol title in an underexploited theme can age into a long-tail evergreen (cf. Sweet Bonanza in its category) while clones of last quarter’s hit die quickly.
1. **KSA optionality** — a B+KSA-compat title can ship to NL/DE/SE without rework, giving distribution multiples beyond Stake.
1. **Provably-fair-as-aesthetic** — first-mover in this micro-category captures the segment of the crypto audience that self-identifies as caring about transparency. Small segment, low competition, high stickiness.

-----

## 10. A worked example

**Concept slug: `taar`** (working title — a Persian stringed instrument, sounded “tar”). Drawn from open cell #1 in §9.3.

### 10.1 Concept description in §5 vocabulary

```yaml
title:                  Taar
theme:                  Persian classical music — a single musician's
                        evening in a traditional setting, with the
                        symbols being instruments, musical notation,
                        tea, and traditional motifs (NOT mythology,
                        NOT exoticised — researched, restrained).
sensory_style:          minimalist + cinematic. Indigo, saffron,
                        warm-white. No neon. No high-contrast cartoon.

mechanic_family:        cluster pays on a 6×6 grid + cascade
volatility_class:       medium (VI ~18)
RTP:                    96.20 (B) / 96.20 (C) / 95.50 (KSA-operator
                        variant available)
HIT_FREQUENCY:          0.28
MAX_WIN_CAP:            8,000×
NEAR_MISS_DENSITY:      0.08 (commercial-norm low end)
LDW_RATE:               0.18
BONUS_TRIGGER_RATE:     1/180
RTP_PARTITION:          62% via feature, 38% base

SPIN_CYCLE_FLOOR:       2500ms (B), 2000ms (C), 2500ms (KSA)
ANTICIPATION_CURVE:     3200ms default, 5500ms on 4-of-5 cascade
                        chain (B) / 3200ms / 6000ms (C)
                        — the curve is composed: each spin is a
                        4-bar musical phrase on the taar, and
                        anticipation moments are the held-note
                        before resolution.
WIN_TIER_CHOREOGRAPHY:  5 bands. Each band corresponds to a longer
                        musical phrase and an additional instrument
                        joining the ensemble.
ANTICIPATION_FREEZE_    180ms (the breath-before-note)
DURATION:

LDW_AUDIO_POLICY:       NEUTRAL (B) / ON (C) / OFF (KSA)
NEAR_MISS_AUDIO_POLICY: DAMPENED (B) / ON (C) / OFF (KSA)
SENSORY_REINFORCEMENT_  3 channels small, 4 medium, 5/5 large.
LAYERING:               Haptic vocabulary uses Apple Taptic
                        3-impact for plucked-string analogues.

ILLUSION_OF_CONTROL:    none. No quick-stop. No gamble button.
SUNK_COST_LOOP_DEPTH:   2 (within-bonus, the musician completes
                        sections of a piece; multiplier rises
                        with each section completed)
EGO_ENGAGEMENT:         low — the player is the audience, not
                        the performer.

PROVABLY_FAIR_          prominent — the seed and hash are
TRANSPARENCY_SURFACE:   surfaced in a small "ledger" element in
                        the bottom-left corner.

CHAT_OVERLAY:           opt-in (B) / default-on (C) / off (KSA)
FIAT_BALANCE:           always on (B/C/KSA)
REALITY_CHECK_CADENCE:  30 min on by default (B) / 60 min off (C) /
                        15 min mandatory (KSA)
AUTOPLAY:               not implemented in any variant
TURBO:                  opt-in (B) / on-default (C) / off (KSA)
BONUS_BUY:              available with disclosure card on first use
                        (B) / available standard (C) / disabled (KSA)
KSA_COMPAT_BUILD:       config/variant-KSA.json, builds in CI
```

### 10.2 Why this concept

- **Open cell** (medium-vol cluster + cultural-specific theme + minimalist + B+KSA-friendly)
- **Craft showcase** — the musical-phrase anticipation curve is something competitors are not doing
- **Ages well** — does not depend on bonus-buy or extreme volatility for headlines
- **KSA-shippable** — minor config flips, no structural rework
- **Theme integrity** — Persian classical music is a 1,000-year tradition, not a slot trope. Done with research it differentiates; done as pastiche it offends. The studio commits to the former or doesn’t ship.

### 10.3 Running the rubric

**B variant scoring (illustrative; exact values are judgment calls within ranges):**

|Row|Term                   |Value                |E|H |
|---|-----------------------|---------------------|-|--|
|M1 |RTP                    |96.20                |2|1 |
|M2 |Volatility             |medium (VI 18)       |3|1 |
|M3 |Hit freq               |0.28                 |4|0 |
|M4 |Max-win cap            |8,000×               |3|1 |
|M5 |Bonus trigger          |1/180                |3|1 |
|S1 |Anticipation curve     |3200/5500            |4|1 |
|S2 |Win-celebration tiering|5 bands, no LDW celeb|4|0 |
|S3 |Dead time              |<200ms               |4|0 |
|S4 |LDW rate, audio NEUTRAL|0.18 NEUTRAL         |3|1 |
|Sn1|Cue richness           |9                    |5|0 |
|Sn2|Sensory layering       |5/5 large            |5|0 |
|Sn3|Win-tier choreography  |5 bands              |4|0 |
|Sn4|Haptic depth           |3+ mapped            |4|0 |
|Mc1|Feature complexity     |2 modes              |3|0 |
|Mc2|Feature-buy            |with disclosure      |3|2 |
|Mc3|Cluster + cascade      |yes                  |4|1 |
|Mc4|Hold-and-spin          |n/a                  |0|0 |
|Mc5|Within-bonus multiplier|capped               |3|1 |
|T1 |Provably-fair surface  |prominent            |0|−2|
|T2 |Fiat balance           |always on            |0|0 |
|T3 |RTP disclosure         |prominent            |0|0 |
|T4 |Chat overlay           |opt-in               |1|0 |
|H1 |Autoplay               |off                  |0|0 |
|H2 |Turbo                  |opt-in               |1|1 |
|H3 |Reality check          |30 min on            |0|0 |
|H4 |KSA-compat build       |builds in CI         |0|0 |
|H5 |Max-stake surface      |visible              |0|0 |

```
B ENGAGEMENT_SCORE = 63
B HARM_SCORE       = 8
B verdict: SHIP. Engagement above the 35 floor; harm well under the
           18 B-threshold. The provably-fair prominence and the
           NEUTRAL LDW give measurable harm-axis credit. Engagement
           is carried by craft and choreography, not by the
           dark-pattern levers.
```

**C variant scoring (flipping `LDW_AUDIO_POLICY → ON`, `TURBO → on-default`, `BONUS_BUY → standard`, `REALITY_CHECK → 60min off`, `CHAT_OVERLAY → default-on`, `ANTICIPATION_CURVE → up to 6000ms default`):**

|Δ row|Δ values                 |Δ E|Δ H|
|-----|-------------------------|---|---|
|S1   |anticipation 6000 default|+0 |+2 |
|S4   |LDW audio ON             |+1 |+3 |
|Mc2  |buy standard             |+0 |+2 |
|T4   |chat overlay default-on  |+1 |+1 |
|H2   |turbo on-default         |+1 |+2 |
|H3   |reality check 60 off     |+0 |+1 |

```
C ENGAGEMENT_SCORE = 66
C HARM_SCORE       = 19
C verdict: under the 24 C-threshold but above the 18 B-threshold,
           so C must be a deliberate producer decision. Engagement
           uplift is +3 — modest. The Taar concept's commercial
           case lives in craft + cell positioning, not in
           LDW-audio uplift. RECOMMEND: ship B only for the first
           release. Reserve C variant for a re-skin sequel if and
           when revenue data justifies it.
```

### 10.4 What the design choices look like in practice

**B variant — the Taar reveal:**

- Spin trigger: a fingertip pluck (haptic class 1, light impact). Audio: single open string.
- Reels resolve in 3200ms, each one’s stop scored as a note in the underlying phrase.
- On a 2-of-3-scatter near-miss: the third reel holds for an additional 800ms; the audio dampens the underlying phrase but does not “stage a heart-attack moment.” The visual is restraint.
- On a small win below bet (LDW): the win is tallied visually but the audio cue is a neutral cadence resolution, not a victory chord. No celebration animation.
- On a medium win: all five sensory channels recruit; the underlying musical phrase resolves with a second instrument joining.
- On a max-win: the ensemble plays a complete passage; haptic class 3 distinctive vocabulary; reality check offered immediately after (because at this win level the player may want to bank).

**C variant — what changes:**

- Spin trigger: same pluck, but anticipation can extend to 6000ms on standard outcomes (the audio masks the extension as “tension building”). Dixon-style.
- LDW now has a soft victory chord; the player perceives more wins than there are.
- Turbo button is prominent; first spin is at full speed.
- Bonus-buy is just there with no disclosure card.
- No reality check by default.

The producer comparing the two views the trade — +3 engagement points for +11 harm points — and decides on B. The C-variant memo is filed but not built into the launch.

-----

## 11. Open questions and where the synthesis is uncertain

**Lead.** This document is a synthesis of evidence-based mechanisms applied to a fast-moving commercial and regulatory environment. Several places below the synthesis is making a judgment call, not reporting a finding. Future Eigengram should re-run this synthesis on the triggers below.

### 11.1 Real literature gaps

- **No peer-reviewed evidence specifically on Stake-style integrated crypto-casino-with-side-chat ecosystems.** All the LDW, near-miss, and machine-zone findings are from EGM (electronic gaming machine) and laboratory-online-slot studies. The crypto-onboarding, instant-deposit, no-KYC-friction context may be additive in harm potential, but it’s empirically uncharacterised as of 2026.
- **No peer-reviewed evidence on bonus-buy harm specifically.** The UK ban (2019) was a regulatory judgment call, not based on a controlled study. Sweden’s 2024 Play’n GO survey is industry-funded preference data, not harm data. The synthesis treats bonus-buy as gray (use with disclosure in B) rather than over-the-line, because the evidence does not yet support stronger language.
- **Sensory craft (T3) harm signal is uncharacterised.** No study shows that high-craft animation per se produces more harm than low-craft. The synthesis assumes craft is harm-neutral; if a sensory-craft-vs-harm study emerges, the §6 framing may need revision.
- **The Wilson 2014 shock-vs-boredom result has had mixed replication.** The synthesis uses it as a directional point about idle-state vulnerability, not a load-bearing finding.

### 11.2 Where the synthesis is making judgment calls

- **The B-vs-C threshold of harm-score 18.** Calibrated against the rubric’s own structure; not derived from external data. The number is defensible because the rubric is internally consistent, but the specific cutoff is not a measured threshold.
- **The “medium-volatility sensory-craft” cell is asymmetric upside.** This is a hypothesis from §7, not a tested claim. It’s plausible because the cell is empty and the typology supports it, but Eigengram’s first medium-vol title is the experiment.
- **The Taar example’s parameter values** (RTP 96.20, hit frequency 0.28, etc.) are illustrative. Real math design happens against a PAR sheet with monte-carlo simulation; the rubric guides the design, the math team finalises the values.
- **Treating bonus-buy as gray-with-disclosure rather than over-the-line.** Defensible given current evidence; a closer call than the synthesis text might suggest. If post-2026 Dutch/German evidence accumulates, this should be revisited.

### 11.3 Where future research would change the synthesis

- **EU AI Act provisions on emotion-manipulating systems** (in force in stages 2025–2027). If gambling design is interpreted as covered, several gray techniques migrate to over-the-line, and §6 needs rewrite.
- **EU DSA “dark pattern” enforcement** extending to gambling UX. Same vector.
- **Dutch KSA’s 2025-2026 high-risk-slot legislative package** (slots-age-21 bill, deposit-limit financial-capacity checks). If passed in its strong form, the KSA-compat build becomes the *only* shippable build in NL, and the B variant becomes the export build only.
- **A successful replication or strong refutation of the Clark near-miss fMRI in a properly-powered study.** The 2009 finding is the load-bearing study for the near-miss section of §3 and §6.
- **Curaçao’s own 2024–2026 license overhaul.** The Stake Engine regulatory floor is not stable. A meaningful Curaçao tightening would compress the gap between B and C.
- **Stake.com’s commercial trajectory.** The platform has already exited the UK; an exit from any second major market (or, conversely, a successful KSA application) would reshape the distribution arithmetic for any studio building exclusively for Stake.

### 11.4 When to re-run this synthesis

Trigger any of the following → re-run §6, §7, §8:

1. **After Eigengram’s first three game launches.** A/B-style data on actual engagement and session-length distributions will allow the rubric thresholds to be calibrated against real outcomes, not analytical estimates.
1. **After any KSA, UKGC, MGA, or Spelinspektionen regulatory event** that changes the legal status of bonus-buy, autoplay, LDW, or near-miss design.
1. **After EU AI Act gambling-design clarifications** (expected 2026–2027).
1. **After any Curaçao license tightening or Stake jurisdictional event.**
1. **At the start of every fiscal year regardless** — fast-moving field, low cost to re-check.

Re-running means: revisit §6 envelope categorisation, §7 saturated/open cells, §8 rubric thresholds. Sections 2 through 5 are stable — they encode the underlying mechanism vocabulary, which changes much more slowly than the commercial or regulatory state.

-----

## Closing note

This document is the design oracle for Eigengram. It is intentionally opinionated, because a design vocabulary that hedges every claim cannot be used. Where the synthesis is making a judgment call, §11 names the call. Where the synthesis is reporting evidence, §2–§5 trace it back to the source track.

The studio’s positioning, in one sentence: **craft-led, B-default, KSA-ready slots that ship a documented C variant only when the producer can defend it on the harm axis as well as on the revenue axis.**

Build the portfolio across orthogonal cells. Treat statelessness as a constraint that focuses craft, not a limitation that excuses laziness. Build the KSA-compat config from day one. Re-run this document on the schedule in §11.4.

— *End of Track 6.*