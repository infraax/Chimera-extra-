# Slot Machine Design, Engagement Engineering, and Harm-Reduction Research

### A rigorous-literature reference for developers building on the Stake Engine RGS

Prepared for: Dexter (NL) — slot developer, Stake Engine
Scope: peer-reviewed gambling research, regulator primary documents, and platform documentation. No social-media-era speculation. Where evidence is contested, conflicts are flagged in-line.

-----

## 1. Executive summary

Slot machine design is one of the most heavily studied consumer products in behavioural science. The literature is older, larger, and methodologically more mature than equivalent research on social media or game monetisation. Three decades of work, anchored by Natasha Schüll’s ethnography (Addiction by Design, 2012),  Mike Dixon’s psychophysiology programme at Waterloo, Luke Clark’s neuroimaging work at Cambridge/UBC, Mark Griffiths’s structural-characteristics analysis, and Kevin Harrigan’s reverse-engineered PAR sheets, has produced a near-consensus view: slot machines are not generic gambling products; they are continuous-reinforcement devices engineered to maximise time-on-device, and a small number of structural features (speed, losses disguised as wins, near misses, multi-line architecture, bonus-buy, auto-play) are repeatedly linked to harm in independent studies.

For a developer building on **Stake Engine** — Stake’s Curaçao-licensed RGS for third-party studios, with a 10% GGR revenue share,  pre-generated outcome files,  and distribution to ~20–36 million crypto-native players — the regulatory floor is materially lower than UKGC / Spelinspektionen / Dutch KSA standards. That floor is the most important fact in this document. Every harm-reduction feature mandated in the UK since 2021 (≥2.5 s spin floor, LDW prohibition, auto-play ban, slam-stop ban, £5/£2 max stake, mandatory reality checks, GAMSTOP integration) is optional on Stake. Bonus-buy, banned in Britain and never permitted in the Netherlands, is a flagship feature. The crypto-native audience further amplifies known risk vectors: younger, predominantly male, financially literate but volatility-tolerant, with weaker payment friction and weaker access to self-exclusion infrastructure.

This report is written at peer-developer level. It documents the mathematics, the psychology, the regulation, and the platform context in enough detail that design choices can be made with eyes open.

-----

## 2. Slot machine engineering as a discipline — historical and current

### From mechanical to server-based

Slot machines have passed through four engineering generations:

- **Mechanical reels (1895–1960s).** Charles Fey’s Liberty Bell and descendants. Payout determined by physical reel stops; volatility and RTP set by reel-strip geometry alone. Hit frequency typically 12–17%; spin time ~6 s.
- **Electromechanical (1960s–1980s).** Bally’s Money Honey (1963) introduced bottomless hoppers and multi-coin betting. The product was still bounded by the number of physical stops per reel (typically 22).
- **Video slots with virtual reels (1984 onward).** Inge Telnaes’s US Patent 4,448,419 (1984) decoupled the displayed reel from the underlying probability distribution: a “virtual reel” of arbitrary length (often 64, 128, or 256 stops) is mapped onto a 22-stop physical reel. This is the single most important design innovation in slot history — it allowed designers to engineer near-misses, to set jackpot probabilities orders of magnitude below the physical reel size, and to decouple symbol frequency from symbol position. Harrigan and Dixon’s FIPPA-obtained PAR sheets show Ontario IGT games using 256-stop virtual reels. 
- **Server-based / RGS (2000s onward).** Outcomes computed server-side, with the cabinet or browser as presentation layer. Stake Engine extends this further: all possible outcomes are **pre-generated as static files**, each weighted, and the RGS selects a simulation by weighted sampling. This collapses RTP estimation error to zero (the developer knows the exact distribution before launch)  and is now standard practice in crypto-native operators.

### Schüll’s “Addiction by Design” and the machine zone

Natasha Dow Schüll, anthropologist (MIT, now NYU), spent 15 years in Las Vegas  with designers, regulators, addicts, and Gamblers Anonymous groups.  The canonical claims of the book (Princeton, 2012):

- The product goal of modern machine design is **time-on-device**, not per-spin revenue. Wins per se are not the addictive currency; **continuous play** is.
- Players describe a dissociative state — “the machine zone” — in which “time, space, and monetary value recede.” This is reported across recreational and addicted players, not only the pathological.
- Schüll argues the player becomes an **“extender of the machine”** — the human nervous system is functionally integrated into the device’s reinforcement schedule.
- She develops the concept of **asymmetric schedules of reinforcement**: the machine delivers variable-ratio reinforcement (Skinnerian, the most resistant to extinction), but the player’s response set is constrained to a single action (push button / tap screen). The asymmetry is what produces the trance.
- Cabinet ergonomics (chair height, screen tilt, button placement, drink ledges, sightlines that obscure casino-floor distractions) are engineered to keep the player physically locked in.

For online and mobile design, the machine-zone concept translates directly: the relevant analogue is uninterrupted spin cadence, minimised “dead time” between spins, and a screen layout that requires no eye-movement off the reels.

### The Las Vegas studio industry

The three dominant land-based studios are **IGT (International Game Technology)**, **Aristocrat** (Australian, dominant in Asia-Pacific and increasingly North America after acquiring Big Fish and Plarium), and **Light & Wonder** (formerly Scientific Games, after the Bally/WMS/SG/L&W consolidation). Publicly disclosed organisational facts:

- Studios employ in-house **mathematicians** (often actuarial or statistical PhDs) whose job is to design the underlying probability distribution, the volatility profile, and the PAR sheet. The “math team” is distinct from the “game design” team.
- **Behavioural scientists** are increasingly publicly identified in studio job listings; the industry refers to “player insights” teams. There is essentially no peer-reviewed disclosure of their internal research.
- PAR sheets are routinely treated as **trade secrets**. Harrigan and Dixon’s papers (2009, 2010, 2011) were possible only because Ontario’s Freedom of Information legislation forced disclosure for 23 IGT games.  Manufacturers’ standard response to FOI requests cites “mathematical formulas and equations developed by their engineers” as protected. 
- Online studios (Pragmatic Play, Hacksaw Gaming, Nolimit City, Push Gaming, Relax Gaming, Play’n GO, ELK) have inherited this structure but operate on faster release cycles (1–4 weeks from concept to live in crypto markets).

-----

## 3. The PAR sheet and the design vocabulary

### What a PAR sheet contains

A **Probability Accounting Report (PAR) sheet** (also called PARS, “paytable and reel strips”) is the canonical engineering document of a slot. From Harrigan’s reverse-engineering work, it contains at minimum:

- Reel strip definitions (symbol sequence per virtual reel)
- Payout table (credit award per symbol combination per coin denomination)
- Theoretical RTP (per coin level)
- Hit frequency (overall and by symbol class)
- Volatility Index (VI)
- Plays per jackpot, plays per bonus
- Confidence intervals on payback over N spins
- Coin-in / coin-out cycle simulations

### Example: IGT Ontario PAR sheet data (Harrigan & Dixon 2009)

Real numbers, obtained under FOIPPA from four IGT games (23 PAR sheets total):

|Game                              |Reels/Lines   |Virtual reel stops|RTP (%)|Hit freq (%)|Plays per bonus|Plays per jackpot|Max wager|
|----------------------------------|--------------|------------------|-------|------------|---------------|-----------------|---------|
|Double Diamond Deluxe             |3/1           |72×72×72          |92.6   |14.3        |n/a            |46,656           |$0.75    |
|Phantom of the Opera v1           |3/1           |256×256×256       |98.0   |13.6        |n/a            |114,131          |$0.75    |
|Phantom of the Opera v8           |3/1           |256×256×256       |85.0   |11.7        |n/a            |155,345          |$0.75    |
|Lucky Larry’s Lobstermania (96.2%)|5/15 + scatter|47/46/48/50/50    |96.2   |5.2         |1,730          |8,107,500        |$3.75    |
|Lucky Larry’s Lobstermania (85%)  |5/15 + scatter|47/46/48/50/50    |85.0   |4.9         |1,730          |8,107,500        |$3.75    |
|Money Storm (96.2%)               |5/20 + scatter|35×35×35×35×35    |96.2   |16.7        |536 / 1,429    |2,188,411        |$5.00    |

Key inferences from this table that any slot developer should internalise:

- **Visually identical machines ship at multiple RTPs.** Lobstermania alone ships at 96.2%, 95.0%, 94.0%, 92.5%, 90.0%, 87.5%, and 85.0%.  The operator chooses; the player cannot tell.
- **A $10 bankroll at $1/spin lasts ~263 spins on the 96.2% Lobstermania, but only ~67 spins on the 85% version** (4× shorter session).  This is the primary reason RTP transparency is a regulatory issue.
- **Hit frequency on a 5-reel, 15-line video slot (5.2%) is dramatically lower than on a 3-reel 1-line slot (14.3%).** But because it is multi-line, a player betting on all 15 lines will see a “win” on ~5.2 × 15 ≈ 78% of spins. Many of those are LDWs (Section 4).

### Volatility Index — actual calculation

The PAR sheet’s **Volatility Index** is the basis for confidence intervals on theoretical RTP. Slot Tech Magazine (Wilson 2004) and Harrigan’s exposition give the standard formula:

> Confidence interval on observed payback over N spins = theoretical RTP ± z × VI × √(1/N)

where z is the standard normal z-score (1.96 for 95%) and VI is the standard deviation of payout per coin wagered. Example VI values from Ontario IGT PAR sheets range from 10.5 (Double Diamond Deluxe) to 17.4 (high-payback Phantom). A modern high-volatility online slot (Hacksaw “Wanted Dead or a Wild”, Nolimit “Mental”, Push “Razor Shark”)  will have VI values typically 30–80+; max-win-targeting “extreme” volatility games can exceed 100.

### Industry volatility classes (current online standard)

There is no formally defined cut-off, but informal industry convention is:

|Class              |Typical VI / σ|Hit freq          |Max win        |Player experience                       |
|-------------------|--------------|------------------|---------------|----------------------------------------|
|Low                |<10           |25–35%            |<500×          |Frequent small wins, slow burn          |
|Medium-low         |10–15         |20–25%            |500–2,000×     |Balanced                                |
|Medium             |15–25         |18–22%            |1,000–5,000×   |“Classic” feel (Starburst, Book of Dead)|
|Medium-high        |25–40         |15–20%            |5,000–10,000×  |Pragmatic Play “Gates of Olympus”       |
|High               |40–60         |12–18%            |10,000–25,000× |Standard modern grind                   |
|Very high / extreme|60+           |18–25% (LDW-heavy)|25,000–100,000×|Nolimit City, Hacksaw                   |

Note: the very-high class can paradoxically have **higher** raw hit frequency than medium, because the base game pays out many micro-wins (often LDWs) while real value is concentrated in rare bonus features. This is a structural design choice, not an accident.

### Standard slot design vocabulary

- **RTP (Return to Player)**: long-run mean payout / wager.
- **Hit frequency**: P(any non-zero return on a spin).
- **Volatility / variance**: standard deviation of per-spin return.
- **Max win**: cap on payout, typically expressed as a multiple of stake (e.g. 5,000×, 50,000×).
- **Hit rate by category**: separate hit frequencies for low-pay symbols, high-pay symbols, scatter/bonus triggers. 
- **Bonus trigger frequency**: 1-in-N spins (Lobstermania: 1 in 1,730; modern: typically 1 in 100–500).
- **Bonus contribution to RTP**: % of total RTP delivered inside the bonus. In modern high-volatility games this is typically 50–80%.
- **Base game RTP**: residual after bonus contribution.
- **PAR**: the document itself, also “math model” or “math spec.”
- **Cycle**: full enumeration of all possible reel-stop combinations.

-----

## 4. Losses disguised as wins (LDW) — mechanism, evidence, regulatory state

### Mechanism

On a multi-line slot, a “win” can be paid on any single line while the total bet covers all lines. **If the credit return on the spin is less than the total wager, but the machine still triggers winning sights and sounds, the spin is a Loss Disguised as a Win (LDW).**  Example: bet 25 cents × 15 lines = $3.75, a 50-cent line win returns 50 cents — net loss $3.25, but the machine plays the win animation.

The architecture only became possible with the move from single-line to multi-line video slots (mid-1990s). On a single-line 3-reel game, every line win is by definition a real win.

### The Dixon programme (Waterloo)

Mike Dixon and colleagues at Waterloo published the foundational LDW papers:

- **Dixon, Harrigan, Sandhu, Collins & Fugelsang (2010), Addiction 105(10): 1819–1824.** N = 46 novice players (40 with CPGI = 0, 6 with CPGI = 1). On a Lucky Larry’s Lobstermania simulator, skin conductance response (SCR) amplitudes for LDWs were statistically indistinguishable from real wins, and both were significantly larger than for full losses.  Heart rate decelerated after wins and LDWs but not after losses. 
- **Jensen et al. (2013).** Players miscategorised LDWs as wins when asked to count their wins after a session  — they systematically overestimated wins, and the overestimation grew with the number of LDWs.
- **Dixon et al. (2014), Journal of Gambling Studies 30: 913–929.** “The impact of sound in modern multiline video slot machine play.” Removing reinforcement sounds for LDWs collapsed the arousal response. **Sound is the dominant cue.**
- **Dixon, Collins, Harrigan, Graydon & Fugelsang (2015), J Gambl Stud 31(1): 183–196.** “Using sound to unmask LDWs”: negative sound feedback for LDWs caused players to correctly categorise them, undoing the win-miscategorisation effect.
- **Barton et al. (2017) systematic review (J Gambl Stud).** Across 11 LDW/near-miss studies, 10 confirmed significantly elevated SCR for LDWs vs. true losses.  Problem gamblers preferred games with more LDWs than non-problem gamblers. 

### Neurological correlates

LDWs activate the same reward circuitry as wins to a meaningful degree — ventral striatum, anterior insula — though the literature is stronger for **near-misses** than LDWs for the fMRI evidence specifically (see Section 5). The convergent evidence from psychophysiology, behavioural choice, and self-report is that **LDWs function as reinforcers despite being losses**.

### Regulatory state of LDWs

- **UK (UKGC, 2021):** Banned. Specifically, “sounds or imagery which give the illusion of a win when the return is in fact equal to, or below, a stake”  are prohibited under the LCCP from 31 October 2021.
- **Netherlands (KSA):** Not banned by name, but the Responsible Gaming Policy 2024 expects operators to avoid features that “celebrate losses.” Enforcement is inconsistent.
- **Sweden (Spelinspektionen):** Not explicitly banned; operators must comply with the general duty-of-care framework.
- **Australia:** Not banned nationally; the topic is contested in the long-running Productivity Commission debate.
- **Curaçao:** No restrictions. LDWs are standard on Stake-distributed slots.
- **United States:** Not banned. State-level commercial slots remain LDW-enabled.

For a developer: **assume that any market with material UKGC influence will eventually move toward LDW restrictions; assume that crypto-native and Curaçao-licensed markets will not.**

-----

## 5. Near misses in the gambling research literature

### Definition

A **near miss** is a non-win outcome that displays elements of a winning outcome on the visible reels. The canonical case: two jackpot symbols on the payline and a third just above or below the payline. Mathematically a loss; perceptually a “close call.”

### The virtual-reel mechanism

On a virtual reel, the **mapping of symbols onto reel positions can be deliberately weighted** so that jackpot symbols appear more often above and below the payline than on it. Harrigan (2008, *International Journal of Mental Health and Addiction* 6: 353–368) showed that “high symbol-award ratios” — the ratio of how often a high-paying symbol appears just-off the payline vs. on it — are commonly engineered well above 1.0 in PAR sheets. The Nevada Gaming Commission was made aware of this practice in 1989 and did not act; near-misses engineered via virtual reel weighting are therefore legal in Nevada to this day.

### The Clark fMRI literature

- **Clark, Lawrence, Astley-Jones & Gray (2009), Neuron 61(3): 481–490.** Healthy volunteers performing a 2-reel slot task in an fMRI scanner. Near-miss outcomes recruited **ventral striatum and anterior insula** — the same regions activated by monetary wins — despite being objective non-wins. Critically, near misses also increased self-reported motivation to continue playing.
- **Chase & Clark (2010), J Neurosci 30(18): 6180–6187.** Twenty regular gamblers (SOGS range from recreational to probable pathological). The **midbrain dopaminergic response to near misses scaled with gambling severity (SOGS score)** — heavier gamblers had stronger near-miss-driven activation in the substantia nigra / VTA region.
- **Sescousse et al. (2016), Neuropsychopharmacology.** Compared pathological gamblers to controls; pathological gamblers showed **amplified striatal responses specifically to near misses** (left striatum peak −8,4,−2; right striatum 12,2,−2). This is one of the strongest neuroimaging dissociations between disordered and recreational gamblers in the literature.
- **Sharman, Clark and colleagues (2015 onward).** Behavioural extensions: near misses prolong gambling persistence in extinction trials and increase wager size on the following spin.

### Mechanism: dopaminergic prediction error

The current best-fit explanation is that the brain treats the near miss as a partial reward — visual similarity to the win pattern is sufficient to recruit reward prediction circuitry, even when the cognitive system has registered the loss. The dissociation between conscious knowledge (“I lost”) and the dopaminergic signal (“almost won”) is the theoretical hook.

### Design implication

Near-miss frequency is a tunable parameter. Studies of modern commercial slots (Harrigan 2009) estimate near-miss rates substantially above chance — i.e., the engineered ratio over and above what reel symbol density alone would predict. A near-miss rate of approximately 12–30% of all losses is typical in commercial games and is correlated with persistence in laboratory analogues. Reducing engineered near-misses below the chance baseline is technically straightforward (uniform reel weighting) but **degrades the player-experience signal that designers describe as “tension.”** This is the central design tradeoff.

-----

## 6. Session length engineering and the extension imperative

The single most important Schüll insight, restated as math: **revenue per player session = bets per minute × bet size × house edge × minutes played.** All four are levers, but minutes played dominates for two reasons:

1. House edge per spin is small (2–10% on most modern slots); volatility around it is large. Over short sessions, players win more often than the long-run mean predicts. Operator revenue **is asymptotic to RTP only over many thousands of spins**. Session extension brings the operator closer to the theoretical edge.
1. Player acquisition cost (CPA) is high (typically €100–€500 in regulated EU markets). Lifetime value scales with retained sessions, not single sessions.

### Mechanisms that extend session

- **Lower volatility / higher hit frequency** keeps bankroll alive longer. The Ontario data show: 96.2% Lobstermania gives ~4× the session length of 85% Lobstermania for a fixed bankroll. This is why “high RTP” is marketed as player-friendly while also being operator-friendly under most conditions.
- **Free spins and bonus rounds** extend session because they freeze base-game wagering for several spins (no balance erosion during the feature). Functionally, they are reinforcement breaks that reset the player’s frustration counter.
- **Auto-play** removes the click-based decision point, allowing players to enter passive mode and dramatically extends session length without conscious commitment to continue. (UK banned auto-play in October 2021 specifically on this basis.)
- **Hold-and-spin / collect-style features** create within-feature anticipation arcs that operate at a slower timescale than base-game spin cadence.
- **Cascading reels / tumble mechanics** chain multiple wins per spin without requiring a new commitment to bet — every cascade is an unsolicited continuation.

### Empirical anchor

The UKGC’s *Patterns of Play* research (2023, large-scale longitudinal of UK licensed operators) reports average **loss per minute** for online slots at **£0.318** vs. £1.12 for casino table games. Slots are lower per minute but produce dramatically longer sessions and substantially more bets — slot players lose more per month per player (~£67/month average) than casino product players (~£36/month). Session length is therefore the dominant lever.

### Bonus rounds as retention vs. revenue

Bonus rounds typically contribute 50–80% of total RTP in modern high-volatility games. Importantly, bonus rounds in this design pattern **deliver most of the actual money the player will ever see, but happen rarely (1 in 100–500 spins)**. This produces a structure in which the player spends most of session time in the base game (which is RTP-poor for the player) waiting for the bonus. The bonus functions as the schedule of reinforcement; the base game is the work.

-----

## 7. Volatility classes and player segmentation

### Player typology from the research literature

Slot researchers commonly distinguish three psychographic types, supported by survey work (Wood & Griffiths 2008, Lloyd et al. 2010) and by behavioural-data segmentation (LaPlante et al., Harvard Division on Addictions):

- **“Grinders” / “escapists”** seek long sessions, low volatility, high hit frequency. They play primarily for the machine-zone experience (Schüll). PGSI distribution skews toward moderate-risk and problem categories.
- **“Chasers”** seek high volatility, large max wins, bonus-buy. They play in shorter, more intense bursts. Crypto-casino audiences skew heavily this way; this is the dominant segment on Stake.
- **“Casuals” / “immersion seekers”** play for entertainment-value (themed games, story, visual richness). Volatility tolerance is low to medium. Less correlated with harm.

Personalised volatility — slot rooms that adjust game offerings per player based on historical play patterns — is technically feasible and has been documented in patents but is publicly opaque; UKGC has flagged “personalised marketing” as a concern but not formally regulated game offering personalisation.

### Volatility and harm correlation

Higher volatility correlates with longer-tailed loss distributions and is repeatedly associated with PGSI-moderate-to-problem in survey research (Walker et al. 2012, Leino et al. 2016, Auer & Griffiths 2017). Bonus-buy mechanics intensify this: they compress the variance into rapid clicks and produce the loss-distribution shape most strongly linked to chasing. 

-----

## 8. Bonus feature design and psychology

### The base architecture

- **Free spin bonuses**: triggered by N scatter symbols (typically 3+). Player gets X free spins, often with a multiplier or modifier (sticky wilds, expanding symbols, increasing multiplier). The defining property: no wager during the feature, so the player’s balance can only go up.
- **Pick-and-click bonuses**: player selects from N hidden prizes. Selection is a cosmetic illusion of control — the underlying distribution is fixed at trigger time. (Ladouceur & Sévigny 2005 showed that “stopping device” buttons on VLTs that allow the player to stop the reels produce no actual control but increase persistence via illusion of control.)
- **Hold-and-spin / “lock and respin”**: a symbol locks in place, remaining spins respin only the unlocked positions. The reinforcement arc is per-respin: every respin is a discrete potential reinforcement event. This mechanic, descending from IGT’s Lightning Link and the broader Aristocrat hold-respin lineage, has become the dominant new-feature pattern.
- **Wheel-spin / jackpot wheel**: terminal randomisation onto a discrete prize. Common in jackpot products.

### Why bonus features are psychologically dense

Three reasons, all documented:

1. **Anticipation freeze.** From the trigger animation to the first feature spin, base-game wagering pauses but reinforcement is anticipated. fMRI work on monetary anticipation (Knutson et al. 2001 onward) shows nucleus accumbens activation peaks during anticipation, not during outcome. Bonus triggers are pure anticipation events.
1. **Variable reward within a fixed envelope.** The player knows roughly what the feature can deliver but not what it will. This is a nested variable-ratio schedule within a fixed-interval frame.
1. **Cinematic punctuation.** Bonus features are designed to be the “story” of the session — the part the player remembers. Loss aversion makes losing sessions cognitively recede; the bonus highlight becomes the available narrative. (Griffiths 1991, Parke & Griffiths 2006, and the “near-win as memory anchor” line.)

### Buy-bonus / feature-buy

The bonus-buy mechanic lets the player pay a fixed multiple of base bet (typically 50×–500×, sometimes higher) to immediately trigger the bonus feature.  Mathematically, the buy variant typically has a slightly elevated RTP (e.g. 99% on the buy vs. 96% on base game) because the bonus contribution is deterministic.  Behaviourally:

- It removes the unrewarded waiting that constitutes most of a high-volatility slot session.
- It transforms slots into a near-pure variance product: each click is a high-stake outcome with no buildup.
- The UKGC concluded in its 2020 consultation and 2023 industry challenge updates that bonus-buy “compresses variance into rapid clicks” and is associated with problem gambling outcomes.  Buy features are **prohibited on UK-licensed slots** (effectively since 2019–2020, formalised in subsequent guidance). 
- The Netherlands KSA’s “high-risk online games” framework treats bonus-buy as elevated risk; the Dutch House of Representatives voted in April 2024 to consider banning “high-risk” slots,  which would encompass bonus-buy designs.
- In Curaçao-licensed crypto markets, including Stake, bonus-buy is unrestricted and is a flagship feature. ELK Studios’ X-iter,  Nolimit’s Feature Buy, Hacksaw’s BonusHunt FeatureSpins, Push Gaming’s Feature Drop are standard.

For a Stake Engine developer: a buy-feature design is permitted and commercially expected on the platform but **will not port to UKGC, KSA, or Spelinspektionen markets without substantial redesign.**

-----

## 9. The sensory layer specific to gambling environments

The audio-visual layer of slot design has its own dedicated research thread, anchored in Griffiths and Parke’s work (1990s onward) and extended by Dixon’s psychophysiological studies.

### Audio

- **Reinforcement sounds are sufficient to produce miscategorisation of LDWs as wins** (Dixon et al. 2014, 2015). Removing them eliminates the effect.
- **Cumulative casino-floor audio** — the ambient sound of dozens of nearby machines all ringing on partial wins — produces a perceived win-density that is higher than the actual win density. The casino’s soundscape advertises a population-level win rate to each individual player. (This effect translates online via “recent big wins” tickers, lobby spotlight notifications, and chat-overlay wins on streaming-integrated platforms like Stake.)
- **Tempo and key.** Bryce & Haworth, Marmurek, Bramley, and Dixon collaborators have shown that slot music tends toward major keys, ascending lines, and tempos in the 90–140 BPM range — physiologically activating without being unpleasant.
- **Silence is reserved for losses.** Many modern games’ “true loss” condition is the absence of audio. This is the perceptual baseline against which LDWs feel like wins.

### Visual

- **Animation duration ≥ spin time** on big wins; the win celebration becomes a session-extender because the next spin cannot begin until it ends. UKGC rules now require that animations may be skipped *after* a result is shown but the next spin cannot start until the 2.5 s game-cycle minimum has elapsed.
- **Colour-temperature shifts** during bonus modes (typically warmer / golden lighting) signal the “good place” of the bonus and produce contrast against base-game cool colours.
- **Particle and screen-shake effects** scale with multiplier size — perceptual amplification of nominally small wins.

### Cabinet and ergonomic (land-based)

For online developers this matters less, but the lineage is informative: slot cabinets are designed with curved screens (visual envelope), pedestal heights set at typical seated eye-line, button placement minimising arm fatigue (Schüll documented machines redesigned because of repetitive strain reports from players, not to reduce play but to allow longer sessions), and chair design that locks the player in the optimal screen position.

### Mobile / online translation

On mobile the equivalents are: portrait-orientation full-screen designs, haptic feedback timed to wins, push-notification re-engagement, and (on Stake-style platforms) the chat overlay producing social-proof of other players’ wins in real time.

-----

## 10. Online versus land-based — what changes

### Pace and density

- **Spin time**: land-based slots typically operate at 3–6 second cycles (with stop-button options pulling to ~1.5 s). UK B3 machines and UK online slots both now have a 2.5 s minimum. Crypto and offshore online slots routinely run at <1 s with turbo or quick-spin features.
- **Throughput**: ~600 spins/hour on a mechanical-reel, up to ~1,200 spins/hour on traditional video slots,  **up to ~3,600 spins/hour on uncapped online slots with turbo enabled**. Stake Engine’s high-throughput infrastructure (1M+ bets per second platform capacity) is consistent with sub-second cycle times.

### Friction

- **Payment friction**: land-based requires cash/ticket-in/ticket-out. Regulated online (UKGC, KSA) requires verified payment cards, banned credit cards (UK since April 2020), and increasingly affordability checks. Crypto-native online (Stake) operates with effectively zero payment friction: crypto deposits clear in minutes, no card limits, no bank fraud-prevention systems intervening.
- **Identity friction**: land-based requires physical presence and ID at cash-out. Regulated online requires KYC at first deposit. Crypto-native online typically requires minimal KYC for crypto-only operation (Stake’s policy is KYC on withdrawal triggers, not deposit).

### Accessibility and harm

The Lloyd, Hawton et al. (2010) and subsequent UK research consistently finds online gambling associated with higher PGSI scores than land-based, controlling for demographics. The mechanisms: 24/7 availability, no social monitoring, payment friction collapse, ability to gamble during work hours and at night, and intersection with mobile-phone always-on patterns. *Patterns of Play* (UKGC, 2023) data show online slots players had an order-of-magnitude wider distribution of monthly losses than retail slot players.

### Mobile convergence

Mobile slot apps inherit reinforcement-schedule patterns from social media: streaks, daily bonuses, push notifications. The convergence is most visible on social casino / sweepstakes operators (Stake.us, Chumba) and on crypto platforms where slot lobbies sit alongside sportsbook, originals, and chat. From a behavioural standpoint, the result is a **multi-modal high-frequency reinforcement environment** rather than a single-game reinforcement environment. There is no peer-reviewed research yet specifically on Stake-style integrated crypto-casino-chat ecosystems; the closest analogue is the Newall and Newall-Ferguson work on multi-product engagement.

-----

## 11. Problem gambling research and harm signals

### DSM-5 Gambling Disorder

DSM-5 (2013) reclassified pathological gambling from impulse-control to substance-related and addictive disorders, renamed it Gambling Disorder,  and lowered the diagnostic threshold from 5 of 10 to **4 of 9 criteria in a 12-month period**.  The illegal-acts criterion was dropped.  The nine criteria:

1. Tolerance — needs to gamble with increasing amounts  to achieve desired excitement.
1. Withdrawal — restless or irritable when trying to cut down. 
1. Unsuccessful efforts to control, cut back, or stop. 
1. Preoccupation. 
1. Gambles when distressed. 
1. After losing, returns another day to “get even” (chasing).
1. Lies to conceal extent.
1. Jeopardised or lost a significant relationship, job, or career opportunity.
1. Relies on others to provide money to relieve gambling-caused financial distress.

Severity: Mild (4–5), Moderate (6–7), Severe (8–9). 

### PGSI (Ferris & Wynne 2001)

The Problem Gambling Severity Index is the dominant population-survey instrument. Nine items, each scored 0–3 (never / sometimes / most of the time / almost always).  Total 0–27.

- 0: non-problem gambler
- 1–2: low-risk
- 3–7: moderate-risk
- 8+: problem gambler 

Recent UK Gambling Commission research (GSGB) uses PGSI as official statistic. Sweden’s Public Health Agency reports population prevalence at 4.2% low-risk, 1.3% moderate-risk, 0.4% problem gamblers.  UK population prevalence has been revised upward in the new GSGB methodology relative to older Health Survey for England estimates, though the methodological transition is contested.

### Harm-by-design correlations

The structural-characteristics literature (Parke, Griffiths, Harrigan, Dixon, Auer, Hayer) repeatedly identifies the following design features as correlated with PGSI severity in survey data and with persistence in lab studies:

- High event frequency (fast spin times)
- Multi-line / multi-way architecture enabling LDWs
- Near-miss frequency above chance
- Available auto-play
- Available stop-buttons / turbo / slam-stop
- Bonus-buy availability
- High maximum stake
- Cashless / wallet-integrated play
- 24/7 availability

This is the empirical basis for the UKGC, KSA, and Spelinspektionen design-restriction packages.

### Demographics most at risk

Consistent across population surveys:

- Male, under 35 
- Lower income / lower educational attainment (the picture is muddier for online and crypto, which skew more middle-class and educated)
- Co-morbid alcohol or other substance use
- Co-morbid depression / anxiety
- Younger age of gambling initiation
- Cryptocurrency holders (recent finding — Section 14)

-----

## 12. The regulatory landscape across major jurisdictions

### United Kingdom (UKGC)

Most restrictive design regime in the world for online slots. Key provisions (binding on all UKGC-licensed remote operators):

- **Minimum spin time of 2.5 seconds** per game cycle (October 2021). Mirrors land-based B3 machines.
- **Ban on auto-play** for slots (October 2021).
- **Ban on turbo / quick spin / slam-stop** features that compress cycle time (October 2021).
- **Ban on Losses Disguised as Wins** — sounds or imagery celebrating a return ≤ stake (October 2021).
- **Ban on reverse withdrawals** (permanent from 2021; emergency from 2020 Covid period).
- **Ban on credit-card gambling deposits** (April 2020).
- **Ban on bonus-buy** features (effectively from 2019/2020). 
- **Maximum stake limits**: £5 per spin for players 25+ (April 2025), £2 per spin for 18–24 (May 2025).
- **Mandatory GAMSTOP integration** — all licensees must check the national self-exclusion register. 
- **Mandatory financial vulnerability checks** (“affordability checks”) — light-touch on £150 net-monthly losses, deeper on higher thresholds (current implementation contested).
- **Mandatory bonus-wagering cap at 10×** (from January 2026 under the 2025 LCCP update referenced in HMRC policy paper and industry guidance).
- **Statutory levy** from April 2025, replacing voluntary contributions for research, education and treatment funding.
- **Stake transparency**: RTP and volatility must be disclosed within the game UI.

### Sweden (Spelinspektionen, under the 2018 Gambling Act effective Jan 2019)

- Mandatory national self-exclusion register **Spelpaus.se**, integrated via **BankID** authentication.
- From 1 August 2026 (announced 2025), tightened API-based Spelpaus verification using credentials issued by Spelinspektionen. 
- Duty-of-care obligation under Chapter 11 Section 5 of the Gambling Ordinance: **operator must contact a player who sets a monthly deposit limit above SEK 10,000 (~€900 / ~$1,080)**. 
- Mandatory reality checks during online sessions.
- Player must set deposit limits at registration.
- Temporary SEK 5,000/month  (then SEK 4,000/month) deposit cap during the Covid period (2020–2021, 2022)  — now expired.
- Approximately 85% channelisation (legal-market share), below the 90% policy target. 

### Netherlands (KSA, under the 2021 Remote Gambling / KOA Act, amended October 2024)

- Game system must be located in the EU/EEA; **control database must be physically in the Netherlands**. 
- **Mandatory CRUKS integration** — national self-exclusion register (analogous to GAMSTOP / Spelpaus).
- **Deposit limit thresholds (from 1 October 2024)**:
  - Players 18–24: must contact operator to set monthly gross deposit limit above €150;  net deposit threshold of €300/month triggers operator block. 
  - Players 25+: must contact operator to set monthly gross deposit limit above €350;  net deposit threshold of €700/month triggers a full financial-capacity duty-of-care check,  and the operator should block further deposits for the remainder of the calendar month  unless capacity is demonstrated.
- KSA’s first reported impact: average loss per account fell from €116 to €81/month (31% reduction);  accounts losing >€1,000 fell from 3.9% to 0.9%. 
- GGR for licensed operators fell ~16% by May 2025 vs. September 2024;  black-market search-volume rose, indicating channelisation cost.
- April 2024 motions in the Tweede Kamer to ban “high-risk” online games (slots) and to ban all online gambling advertising;  implementation timeline pending.
- Untargeted online advertising banned since July 2023. 
- Gambling tax: 30.5% (rising to 37.8% under the 2024 coalition agreement)  + 1.95% levy.
- KSA channelisation estimated ~50% by sector observers  (vs. ~80% legal in deposit value) — substantial black-market leakage.

### Curaçao (Curaçao Gaming Authority — Stake’s primary licensor)

- Single licence covers worldwide operation subject to local restrictions.
- **No mandatory deposit limits.**
- **No mandatory spin-speed floor.**
- **No mandatory ban on LDW, auto-play, turbo, or bonus-buy.**
- **No national self-exclusion register integration.**
- AML / CTF rules apply (Curaçao 2016 framework) and operators typically use blockchain-analytics partners (Chainalysis on Stake). 
- Operator-level RG tools required but the specific implementation is at operator discretion.
- The new National Ordinance on Gambling (LOK), in transition through 2024–2026, is intended to tighten oversight; in practice the reformed system continues to permit substantially lighter design and player-protection requirements than UKGC / KSA / Spelinspektionen.

### Australia (state-level, with federal interactive gambling oversight)

- $5–$10 max bet typical state cap on land-based EGMs (“pokies”); reform debate around $1 max bet (Productivity Commission recommendation, ongoing political fight) and $120 max load-up limits. 
- Victoria (2024 reform): mandatory pre-commitment and carded play for all EGMs; **3-second spin speed** floor; $100 load-up limit; mandatory 4 am–10 am closure of EGM areas in clubs/hotels. 
- NSW: cap of 95,739 EGMs (reduced from 99,000 in Dec 2024). 
- Online casino slots: prohibited under the Interactive Gambling Act 2001 (offshore operators routinely accessed regardless).

### “Provably fair” as a transparency mechanism

A cryptographic protocol: pre-commit to a server seed (hash published), accept a client seed from the player, derive outcomes from HMAC-SHA256 or similar, then reveal the server seed after the round. Players can independently verify each outcome.

What provably fair **does**:

- Eliminates operator manipulation of individual outcomes after commit.
- Provides cryptographic guarantee of RNG integrity per round.
- Allows independent verification.

What provably fair **does not**:

- Address house edge — the math model still defines RTP, and the player has no control over that.
- Address volatility or session-extension dynamics.
- Address LDW design, near-miss engineering, or bonus-buy mechanics.
- Substitute for affordability checks, self-exclusion, deposit limits,  or any duty of care.
- Restore funds lost to engineered structural features.

Provably fair is a useful integrity property for cryptographic RNG; **it is not a harm-reduction tool**, and it should not be presented as one.

-----

## 13. Duty of care frameworks and operator/studio responsibilities

### The UK duty-of-care evolution

The UKGC’s duty-of-care framework has tightened in roughly biannual increments since 2018:

- 2018: GAMSTOP launched as voluntary multi-operator self-exclusion; mandatory for licensees from 2020. 
- 2019: VIP/high-roller customer interaction rules.
- 2020: Credit-card ban; Covid-era enhanced customer-interaction expectations.
- 2021: Slot design package (above).
- 2023: White Paper proposals on affordability and statutory levy.
- 2024–25: Stake limits, affordability check thresholds, statutory levy commencing April 2025.

### Affordability checks (UK)

The contested mechanism. Operators must monitor net-loss trajectories and request financial-vulnerability information at threshold points  (light-touch ~£150/month net loss, more invasive at higher tiers). Open Banking integration has been piloted. Industry pushback centres on black-market channelisation; consumer-protection advocates argue it is the only feasible structural intervention given the scale of online losses.

### Self-exclusion ecosystems

- **GAMSTOP (UK):** Free, national, multi-operator. Registration durations: 6 months / 1 year / 5 years  / 5 years with auto-renewal.  Operator must check against the database on every login and registration attempt.  As of late 2025, >half of new long-term registrations selected the auto-renew option.  Does not block offshore (non-UKGC) sites.  
- **Spelpaus (Sweden):** Equivalent; BankID-authenticated.
- **CRUKS (Netherlands):** Equivalent; mandatory operator integration.
- **Stake (Curaçao):** Operator-level self-exclusion only — does not block other operators. Documented options: deposit limits (USD-denominated, 24h cooling-off for increases, immediate effect for decreases),  wager limits, loss limits, session time limits,  time-out (1 day–6 weeks),  indefinite self-exclusion (minimum 6 months).   No national-register integration possible under current licence.

### The studio’s role vs. the operator’s role

Standard division of responsibility:

- **Studio (developer)**: math model, game design, regulatory compliance of the build (banned features, RTP disclosure, audit-ready math files), default settings.
- **Operator**: account management, KYC/AML, deposit-limit enforcement, self-exclusion integration, marketing, VIP management, affordability checks, customer support.
- **RGS**: technical bridge — outcome generation, transaction integrity, integration with operator wallet, regulatory reporting feeds.

On Stake Engine specifically, the studio supplies the math files and front-end and the RGS handles outcomes and integration; **harm-reduction features are mostly operator-side and are scoped by Stake’s Curaçao posture, not by the studio.** This is an important fact for an in-Netherlands developer: even if you design a game with KSA-compatible defaults, the deployment context will not provide KSA-style player protections.

-----

## 14. Stake.com specifically — platform context (with crypto-gambling track)

### What is publicly documented

Stake.com is operated by **Medium Rare N.V.**, registered in Curaçao, licensed under Curaçao OGL/2024/1451/0918   (since 2024 under the GCB transitional system). It launched in 2017 from Australia (founders Ed Craven and Bijan Tehrani; Easygo is the technology company). Publicly reported scale: ~20 million  registered users (sources vary up to ~36 million claimed), $3.31 billion turnover via Stake Engine games in the past year, 10 billion+ monthly wagers, ~4% of global Bitcoin transactions processed.

Local/regional licences obtained or under operation:

- Brazil (SPA/MF #263)
- Colombia (Coljuegos C17)
- Peru (MINCETUR licenses 4748/4749-2024)
- Mexico (DGAJS) 
- Italy (via acquisition of Baldo Line / Idealbet.it) 
- Denmark (separately licensed)
- Various others under partner structures

Markets where Stake is **not** licensed locally and either operates under Curaçao only or is restricted: Netherlands (excluded under KSA terms — Stake is not on the KOA licence list and Stake’s branding was forced off Sauber’s car at the 2024 Dutch Grand Prix by KSA),  Germany (no GGL licence), Austria, France, US (Stake.us is a separate sweepstakes-model operation), and as of March 2025, the United Kingdom.

### Stake’s UK exit (Feb–Mar 2025)

- Stake.uk.com operated under a UKGC licence held by TGP Europe Limited via white-label arrangement. 
- February 2025: UKGC opened an investigation into a viral social-media video featuring an adult performer outside Nottingham Trent University with Stake branding. 
- TGP had earlier been fined £316,250 (April 2023) for AML and social-responsibility failures. 
- TGP agreed to shutter Stake.uk.com. Final closure: **11 March 2025**. 
- Stake stated the exit was strategic: focus on direct licensing in regulated markets, end white-label arrangements. 
- UKGC warned three Premier League clubs (including Everton, Stake’s shirt sponsor) about due-diligence obligations with respect to unlicensed sponsorship. 

### Stake Originals and what they reveal about the player base

Stake’s in-house product line — **Crash, Limbo, Mines, Plinko, Dice, HiLo, Keno, Wheel, Roulette, Blackjack, Baccarat**  — differs structurally from slots in important ways:

- House edge is published as **1%** across Originals (with VIP rakeback further reducing effective edge to ~0.85% at Diamond tier). 
- Round duration is player-controlled (often <1 second).
- Provably-fair verification is standard.
- Win/loss is binary or near-binary; no LDW architecture, no near-miss architecture, no bonus features.

The popularity of Crash, Limbo, and Mines tells the analyst something specific about the Stake audience: **a meaningful share of Stake players are seeking transparent variance with cryptographic verifiability, not the narrative-and-feature experience of modern slots.** They are closer to high-frequency trading retail behaviour than to traditional slot play. This is the crypto-native segment in concentrated form.

### Responsible-gambling tools that are present on Stake

From Stake’s published Stake Smart page and Help Center:

- Deposit limits  (daily; USD-denominated; cooling-off on increases) 
- Wager limits
- Loss limits (net)
- Session time limits 
- Self-exclusion: 6 months minimum,  up to indefinite 
- “Break in play” temporary exclusions
- Self-assessment questionnaire 
- Links to GamCare, BeGambleAware,  1-800-GAMBLER
- “Stake Vault” for crypto custody (security feature, not harm-reduction)
- Stake.us-only: 21+ age policy with KYC 

### Gaps relative to UKGC / Spelinspektionen / KSA standards

A neutral, evidence-based delta:

|Provision                             |UKGC                                  |Spelinspektionen             |KSA                                     |Stake                          |
|--------------------------------------|--------------------------------------|-----------------------------|----------------------------------------|-------------------------------|
|National multi-operator self-exclusion|GAMSTOP (mandatory)                   |Spelpaus + BankID (mandatory)|CRUKS (mandatory)                       |None                           |
|Mandatory deposit limit thresholds    |Yes                                   |Yes (>SEK 10k contact)       |Yes (€350/€150 contact, €700/€300 block)|Player-set only                |
|Affordability / source-of-funds checks|Required at thresholds                |Duty-of-care                 |Required at thresholds                  |Discretionary                  |
|Reality checks (mandatory in-session) |Yes                                   |Yes                          |Yes                                     |Optional / not enforced        |
|Spin-speed floor                      |2.5 s                                 |None specific                |None specific                           |None                           |
|Auto-play / turbo / slam-stop ban     |Yes                                   |No                           |No                                      |Allowed                        |
|LDW ban                               |Yes                                   |No                           |Discouraged                             |Allowed                        |
|Bonus-buy ban                         |Yes (effectively)                     |Allowed                      |Likely banned under “high-risk” motion  |Allowed (flagship)             |
|Maximum stake cap                     |£5 / £2                               |None                         |None                                    |None                           |
|Mandatory RTP transparency            |Yes                                   |Yes                          |Yes                                     |Per-game varies                |
|Credit-card gambling ban              |Yes                                   |n/a (crypto/local)           |Yes                                     |n/a (crypto-native)            |
|Statutory levy for research/treatment |Yes (Apr 2025)                        |Via tax                      |Via tax                                 |Voluntary                      |
|Independent dispute resolution (ADR)  |IBAS                                  |Spelinspektionen             |KSA                                     |Operator-internal + Curaçao GCB|
|Advertising restrictions              |Strict (no-VIP, vulnerable-protection)|Strict                       |Untargeted ban + role-model ban         |Light                          |

The aggregate picture: Stake offers a recognisable RG toolkit at the **individual-account level** but lacks essentially every **structural** intervention — register integration, design-feature restrictions, financial-vulnerability checks, advertising controls, statutory funding for treatment — that defines the UK/Swedish/Dutch frameworks. The platform is licensed legitimately in Curaçao; the licence simply imposes fewer constraints.

### Crypto-gambling as its own player-psychology track

The crypto-native gambling audience is materially different from the regulated fiat-market audience. The evidence:

**Demographics.**

- Cryptocurrency users who also gamble are disproportionately young, male, well-educated, and higher-income  (Mills & Nower 2019, Delfabbro et al. 2021, Oksanen et al. 2022, German representative-sample study 2022). This inverts the traditional EGM problem-gambler demographic (older, lower SES).
- A representative German survey (n=3,864) found cryptocurrency-and-gambling users had significantly higher domain-specific knowledge, ideological motivation, and trust-perceptions about crypto than non-gamblers. 
- Finnish population study (Oksanen 2022, n=1,530): real-time stock-trading platform use and crypto trading were associated with younger age, male gender, and higher excessive-behaviour scores (gambling, gaming, internet use). 

**Behavioural overlap with problem gambling.**

- Johnson et al. (UQ, 2022) scoping review: 8 studies showing  strong overlap in behaviours — time spent monitoring, chasing losses, borrowing to recoup, impulsiveness, novelty seeking — between cryptocurrency traders and problem gamblers.
- Recent cross-sectional studies (2023–2024) using PGSI on cryptocurrency-trader samples report problem-gambling prevalence many times the general-population baseline; the youngest crypto-trader cohorts had average ages ~35  with elevated PGSI scores.

**Structural drivers specific to crypto-betting.**

- **24/7 markets**: crypto markets do not close;  gambling on a crypto platform sits in the same screen real estate as live price tickers and exchange tabs.
- **Payment friction collapse**: no card limits, no banking-hours, no fraud-prevention systems intervening, no deposit clearance delays. Funds move from wallet to wager in seconds.
- **Volatility tolerance is selected for**: users who hold crypto are already operating in a high-variance environment; their baseline for what counts as “high volatility” on a slot is shifted right.
- **Anonymity / pseudonymity**: lighter KYC reduces the social-monitoring effect even relative to other online operators.
- **Self-exclusion limits**: a player who self-excludes from a regulated operator can move to a Curaçao operator with the same crypto wallet within minutes. National registers do not bind across licensing regimes.
- **Loss-chasing infrastructure**: instant withdrawals to the same wallet that funds re-deposits make the friction between “I lost” and “deposit again” essentially nil.

**Regulatory arbitrage.**

- Curaçao licensure provides a globally-accepted operating posture without UK/EU-level player-protection requirements. Stake’s stated business model — direct licensing where it makes sense (Italy, Brazil, Colombia, Peru, Mexico, Denmark), Curaçao for the rest — concentrates rather than randomises this arbitrage.
- VPN usage to access geo-blocked sites is widely reported among crypto-gambling users; Stake’s terms of service prohibit it but the operator’s enforcement is limited  and the regulatory community has flagged this. The UKGC explicitly cited VPN bypass in its February 2025 communication about Stake. 
- The Dutch KSA forced Stake branding off the Sauber F1 car at the 2024 Dutch GP on the basis of brand exposure to vulnerable groups  even though Stake is not KSA-licensed and is geo-blocked from NL. The wider point: regulators are increasingly attacking the **advertising and sponsorship vector** when they cannot reach the operator.

**Harm implications for studios building on crypto RGS platforms.**

- The audience is more volatility-tolerant and bonus-buy-seeking than regulated-market audiences. This shifts design incentives toward higher-variance, max-win-targeting, feature-buy-dense games.
- Player-protection signals (reality checks, deposit-limit prompts, session timers) are easier to dismiss in a chat-and-action environment than on a regulated solo-game interface.
- The session-extension imperative is even stronger because acquisition-and-retention dynamics in crypto-casino are driven by streaming integration, VIP rakeback (which incentivises wager volume), and chat-overlay social proof.
- Self-regulation by a single studio is structurally weak: the studio’s KSA-compatible design (e.g. no bonus-buy, default session limits) will be commercially dominated by competitor studios shipping the same game on the same platform with the unrestricted feature set.

For a Netherlands-based developer publishing on Stake Engine specifically: the **most defensible posture** is to (a) build the math model and front end such that a KSA/UKGC-compatible variant can be shipped without rework (separate config files for spin-speed floor, no-LDW audio, no-auto-play, no-bonus-buy variants), (b) default to the more protective settings even in the crypto build where competitively feasible, (c) treat RTP and volatility transparency as a non-negotiable in-game UI element, and (d) be honest with yourself that the regulatory floor on Stake is well below the floor at which the harm research has produced any evidence of safety.

-----

## 15. Design vocabulary glossary

|Term                                |Definition                                                                                                                                |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
|**RTP (Return to Player)**          |Long-run expected return / wager, as percentage. Modern online slots: 92–98%.                                                             |
|**Hit frequency**                   |P(any non-zero return per spin).                                                                                                          |
|**Volatility / variance**           |Standard deviation of per-spin return.  Often labelled low/medium/high; numerically VI 5–100+.                                            |
|**Volatility Index (VI)**           |PAR-sheet specific metric: σ of payout per wagered unit; basis for confidence intervals.                                                  |
|**PAR sheet / PARS**                |Probability Accounting Report. Engineering doc with reel strips, paytable, RTP, hit freq, VI.                                             |
|**Virtual reel**                    |Probability-weighted reel strip mapped onto a displayed reel; decouples symbol probability from screen position (Telnaes 1984).           |
|**Cycle**                           |Full enumeration of all possible reel combinations.                                                                                       |
|**Payline**                         |Pattern of positions on which symbol matches count as wins.                                                                               |
|**Ways win / “All ways”**           |Win counts for any adjacent matching symbols from leftmost reel regardless of position (e.g. 243 ways, 1024 ways, Megaways up to 117,649).|
|**Scatter**                         |Symbol paying regardless of position;  usually triggers bonus.                                                                            |
|**Wild**                            |Substitutes for paying symbols.                                                                                                           |
|**Multiplier**                      |Multiplies a win; can be sticky, increasing, or per-feature.                                                                              |
|**Free spins**                      |Bonus mode in which spins do not cost wager.                                                                                              |
|**Bonus buy / feature buy / X-iter**|Direct purchase of bonus feature for a multiple of base bet.                                                                              |
|**Hold and spin / hold ’em**        |Locked-symbol respin feature.                                                                                                             |
|**Cascade / tumble**                |Winning symbols removed; new symbols fall in; chained wins per spin.                                                                      |
|**Megaways**                        |Big Time Gaming-licensed variable-reel-height mechanic; ways count varies per spin.                                                       |
|**LDW (Loss Disguised as Win)**     |Spin where credit return < wager but win sights/sounds play.                                                                              |
|**Near miss**                       |Loss outcome perceptually close to a win (e.g., two of three jackpot symbols on payline).                                                 |
|**Anticipation reel / mystery reel**|Slowed-stop reel creating tension.                                                                                                        |
|**Stop button / slam stop / turbo** |Player input that reduces visible spin time. UK-banned.                                                                                   |
|**Auto-play**                       |Pre-committed sequence of spins without manual press. UK-banned.                                                                          |
|**Max win cap**                     |Hard ceiling on payout, in multiples of stake (e.g. 5,000×, 50,000×, 100,000×).                                                           |
|**Bonus contribution to RTP**       |Share of total RTP delivered inside bonus feature.                                                                                        |
|**Plays per bonus**                 |Average spins between bonus triggers (e.g. 1 in 150).                                                                                     |
|**Plays per jackpot**               |Average spins between jackpot wins.                                                                                                       |
|**Provably fair**                   |Cryptographic outcome verification (server seed + client seed + nonce → HMAC).                                                            |
|**RGS (Remote Gaming Server)**      |Backend that generates outcomes, manages wallet, integrates with operator.                                                                |
|**PGSI**                            |Problem Gambling Severity Index (Ferris & Wynne 2001); 9 items, 0–27.                                                                     |
|**DSM-5 Gambling Disorder**         |4-of-9 criteria over 12 months.                                                                                                           |
|**Channelisation**                  |Share of total gambling spend captured by licensed operators in a market.                                                                 |

-----

## 16. Annotated reference list

**Canonical books**

- **Schüll, N. D. (2012).** *Addiction by Design: Machine Gambling in Las Vegas.* Princeton University Press. The ethnographic foundation. The concepts of “machine zone,” “asymmetric schedules of reinforcement,” and “extender of the machine” originate here. 15 years of Las Vegas fieldwork.  Essential.
- **Hannum, R. (2005, 2017 editions).** *Practical Casino Math.* University of Nevada / Trace Publications. The math reference. Treatment of slot probability, house edge, volatility, jackpot expectations.
- **Barboianu, C. (2013).** *The Mathematics of Slot Machines: Probability, Combinatorics, and Statistics for Players and Researchers.* PhilScience Press. Combinatorial enumeration of slot outcomes; useful for math-model verification.

**Core peer-reviewed papers — PAR sheets and structural characteristics**

- **Harrigan, K. A. (2007, 2008, 2009).** Slot machine structural characteristics series in *International Journal of Mental Health and Addiction* and *Journal of Gambling Issues*. The reverse-engineering programme. 2008 paper documents virtual-reel-engineered near-misses; 2009 paper (with Dixon) is the most detailed PAR-sheet analysis publicly available.
- **Harrigan, K. A., & Dixon, M. (2009).** “PAR sheets, probabilities, and slot machine play: Implications for problem and non-problem gambling.” *Journal of Gambling Issues* 23: 81–110. The FIPPA-obtained IGT PAR sheets analysis. **Read this first.**
- **Turner, N., & Horbay, R. (2004).** “How do slot machines and other electronic gambling machines actually work?” *Journal of Gambling Issues* 11. Useful pre-FIPPA explanatory paper.

**Losses Disguised as Wins**

- **Dixon, M. J., Harrigan, K. A., Sandhu, R., Collins, K., & Fugelsang, J. A. (2010).** “Losses disguised as wins in modern multi-line video slot machines.” *Addiction* 105( 10): 1819–1824. The foundational LDW paper. SCR amplitudes show LDWs ≈ wins ≠ losses.
- **Dixon, M. J., Harrigan, K. A., Santesso, D. L., Graydon, C., Fugelsang, J. A., & Collins, K. (2014).** “The impact of sound in modern multiline video slot machine play.” *Journal of Gambling Studies* 30(4): 913–929. Sound is the dominant LDW cue.
- **Dixon, M. J., Collins, K., Harrigan, K. A., Graydon, C., & Fugelsang, J. A. (2015).** “Using sound to unmask losses disguised as wins in multiline slot machines.” *J Gambl Stud* 31(1): 183–196. 
- **Barton, K. R., Yazdani, Y., Ayer, N., et al. (2017).** “The effect of losses disguised as wins and near misses in electronic gaming machines: A systematic review.” *J Gambl Stud*. The current best meta-review.

**Near misses and gambling neuroscience**

- **Clark, L., Lawrence, A. J., Astley-Jones, F., & Gray, N. (2009).** “Gambling near-misses enhance motivation to gamble and recruit win-related brain circuitry.” *Neuron* 61(3): 481–490. The first major fMRI demonstration. Ventral striatum and anterior insula.
- **Chase, H. W., & Clark, L. (2010).** “Gambling severity predicts midbrain response to near-miss outcomes.” *Journal of Neuroscience* 30(18): 6180–6187. SOGS-graded midbrain response, n=20 regular gamblers.
- **Sescousse, G., Janssen, L. K., Hashemi, M. M., et al. (2016).** “Amplified striatal responses to near-miss outcomes in pathological gamblers.” *Neuropsychopharmacology*. Pathological-gambler-specific striatal hyperresponse.
- **Clark, L. (2010).** “Decision-making during gambling: An integration of cognitive and psychobiological approaches.” *Phil Trans R Soc B* 365: 319–330. Theory paper.

**Structural characteristics — broader**

- **Griffiths, M. D.** Multi-decade programme on slot/EGM structural characteristics (1993, 1994, 1995, 1999), often with Parke. The British corollary to Harrigan’s Canadian programme.
- **Parke, J., & Griffiths, M. D. (2006).** “The psychology of the fruit machine: The role of structural characteristics (revisited).” *International Journal of Mental Health and Addiction* 4: 151–179.
- **Ladouceur, R., & Sévigny, S. (2005).** “Structural characteristics of video lotteries: Effects of a stopping device on the illusion of control and gambling persistence.” *J Gambl Stud* 21: 117–131. Stopping-device-driven illusion of control.
- **Auer, M., & Griffiths, M. D.** Multiple papers on behavioural tracking and structural correlates of harm.

**Problem-gambling measurement**

- **Ferris, J., & Wynne, H. (2001).** *The Canadian Problem Gambling Index: Final Report.* Canadian Centre on Substance Abuse. The PGSI source.
- **American Psychiatric Association (2013).** *DSM-5.* Gambling Disorder, 312.31 (F63.0). 4-of-9 threshold.
- **Williams, R. J., Volberg, R. A., & Stevens, R. M. G. (2012).** *The Population Prevalence of Problem Gambling.* Cross-national prevalence review.

**Regulator primary sources**

- **UK Gambling Commission.** “Online games design and reverse withdrawals” consultation response (2021). “Patterns of Play” research (2023). LCCP and RTS updates. GSGB statistics.
- **Spelinspektionen (Sweden).** Gambling Act 2018:1138; Gambling Ordinance 2018:1475 (Chapter 11 Section 5 deposit-limit duty). 2025–2026 Spelpaus API tightening.
- **Kansspelautoriteit (Netherlands).** Remote Gambling Act (KOA, 2021). Responsible Gaming Policy Rule (June 2024, effective October 2024). Effects measurement report (2025).
- **Curaçao Gaming Control Board.** Licensing framework; OGL/2024/1451/0918 (Medium Rare N.V. = Stake).
- **Productivity Commission, Australia (2010).** *Gambling.* Two-volume report; $1 max bet recommendation lineage.

**Crypto-gambling research**

- **Mills, D. J., & Nower, L. (2019).** “Preliminary findings on cryptocurrency trading among regular gamblers: A new risk for problem gambling?” *Addictive Behaviors*.
- **Delfabbro, P., King, D. L., & Williams, J. (2021).** Various papers on cryptocurrency-trading and gambling overlap.
- **Oksanen, A., et al. (2022).** Finnish population sample (n=1,530); crypto traders had elevated PGSI, IGD, and CIUS scores.
- **Johnson, B., et al. (2022).** “Cryptocurrency trading and its associations with gambling and mental health: A scoping review.” *Addictive Behaviours*. UQ NCYSUR. The most useful single review.
- **Steinmetz, F., et al. (2022).** German representative sample (n=3,864); demographic profile of crypto-and-gambling overlap users. *Telematics and Informatics.*

**Journals to track**

- *Journal of Gambling Studies* (Springer). Primary venue.
- *International Gambling Studies* (Taylor & Francis). Secondary primary venue.
- *Addiction*; *Addictive Behaviors*; *Journal of Behavioral Addictions*. Mixed-topic but high-quality gambling content.
- *Journal of Gambling Issues* (open-access; CAMH-affiliated historically; declining frequency). Harrigan/Dixon primary outlet.

**Industry / trade**

- *Slot Tech Magazine* (Wilson, Locke et al.). Technician-facing PAR-sheet exposition; historically the only public source on PAR structure pre-Harrigan.
- *Global Gaming Business*, *Casino Journal*, *iGaming Business*, *SBC News*, *CasinoBeats*. Trade press; useful for regulatory tracking.

**Industry-funded research caveat**
A material share of gambling research is funded by industry-derived sources (GambleAware in the UK historically, hypothecated tax in Australian states, operator-funded ARC partnerships). Methodological quality varies; the systematic reviews (Barton 2017, Williams 2012, Johnson 2022) are reasonably robust. The neuroscience literature (Clark, Sescousse) is largely independently funded and has the strongest methodological standing.

-----

*End of report. Treat this as a reference document, not a strategy document. The design choices are yours; the evidence is in the literature, and most of it is older, larger, and more replicated than the equivalent evidence base for any other consumer-product harm domain you are likely to be aware of.*