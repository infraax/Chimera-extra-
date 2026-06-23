# Persuasion, Manipulation, and Influence: A Cross-Domain Toolkit for Game Design Ethics

## 1. Executive summary

This report maps major traditions in persuasion and influence research, from Cialdini’s lab-based persuasion principles and Voss’s tactical empathy to behavioral economics, propaganda studies, intelligence-agency behavioral programs, contemporary information operations, and dark patterns in digital products. It distinguishes evidence-backed mechanisms from speculative or exaggerated claims and then translates the robust parts of this toolkit into ethically constrained applications for game design and monetization.[^1][^2][^3][^4][^5][^6][^7][^8][^9][^10]

Across traditions, some recurring levers appear: social proof and in‑group identity; authority and expertise; commitment and consistency; salience and framing; default and status quo bias; scarcity and urgency; and control of information flows and attention. Where these are deployed transparently, aligned with users’ interests, and with meaningful choice, they fall under legitimate persuasion; where they systematically exploit biases, obscure material information, or target vulnerabilities, they cross into manipulation.[^3][^11][^12][^6][^13]

For regulated domains such as gambling or games with significant monetization, the report recommends a three‑tier classification: (1) usable techniques (e.g., clear social proof, benign reciprocity, competence signaling, motivational nudges with easy opt‑out); (2) gray-zone techniques that demand safeguards and transparency (e.g., loss aversion framing in offers, progression systems that can drive commitment escalation); and (3) off‑limits practices that regulatory bodies increasingly treat as unfair or abusive (e.g., dark patterns like “hard‑to‑cancel” subscriptions, fake scarcity, manipulative defaults aimed at minors).[^6][^7][^8][^14][^15]


## 2. Cialdini’s principles in depth

### 2.1 The seven principles and evidence base

Robert Cialdini’s core model began with six principles of influence—reciprocity, commitment and consistency, social proof (consensus), authority, liking, and scarcity—formalized in *Influence* (1984) and later extended with a seventh principle, unity, in *Pre‑Suasion*. His work is grounded in social psychology experiments and field studies, many of which he and others synthesized into the “weapons of influence” framework.[^16][^17][^3]

- **Reciprocity**: People feel obliged to return favors or concessions; classic demonstrations include higher tip rates when waiters add a small unexpected gift and higher compliance when a small freebie precedes a purchase request. A famous related field study showed high rates of reciprocal Christmas cards sent by strangers after unsolicited cards were mailed to them.[^16]
- **Commitment and consistency**: Once people commit publicly or in writing, they are more likely to act consistently with that commitment later, as in the classic “foot‑in‑the‑door” studies where agreeing to a small request increased compliance with a larger one.[^3][^16]
- **Social proof / consensus**: Individuals use others’ behavior as a heuristic, illustrated by experiments where hotel towel reuse increases when signs emphasize that “most guests reuse their towels,” and by compliance boosts when testimonials or “most popular” indicators are shown.[^3]
- **Authority**: Perceived expertise or institutional authority increases compliance; Cialdini’s synthesis leans on classic work such as Milgram’s obedience studies and many marketing experiments demonstrating the influence of expert endorsements, titles, and professional cues.[^16][^3]
- **Liking**: People are more easily persuaded by those they like—similar, attractive, or complimentary messengers; field data include higher sales by physically attractive or personable salespeople and increased agreement when similarity is highlighted.[^3]
- **Scarcity**: Items or opportunities framed as limited in time or quantity are perceived as more valuable; experiments show demand jumps when availability is restricted or when information is presented as “exclusive.”[^6][^3]
- **Unity**: Added later, unity captures influence grounded in shared identity (“we”) rather than just liking—family, tribe, or cause membership. The evidence base overlaps with social identity theory and in‑group bias research rather than new proprietary experiments.[^17][^3]

The replication picture is mixed but generally supportive: while some specific effect sizes vary, the broader heuristics—reciprocity, social proof, authority, scarcity, and consistency—are among the most robust findings in applied social psychology and continue to be used in contemporary field experiments and conversion optimization.[^12][^17][^3]

### 2.2 Implementation in product design and marketing

Digital products and marketing routinely instantiate these principles:

- **Reciprocity in products**: Free samples, starter packs, or bonus loot on first session create a felt obligation to reciprocate through engagement or purchases, especially when framed as personalized or unexpected (welcome gifts, loyalty drops).[^16]
- **Commitment and consistency**: Onboarding flows that ask players to select goals (“I’m here to play daily,” “I want to master ranked mode”) or to make low‑stakes commitments (daily login streaks) then increase the pressure to act in line with those commitments to preserve self‑image.[^3]
- **Social proof**: UI elements such as “X million players online,” “Most popular cosmetic,” leaderboards, concurrent player counts, and friend activity feeds weaponize consensus to steer choice and time allocation.[^7][^3]
- **Authority**: Featuring developer statements, pro‑player recommendations, or “editor’s choice” style labels leverages authority cues to legitimize purchases or modes (“Pro meta build,” “Developer recommended difficulty”).[^3]
- **Liking**: Parasocial design (friendly avatars, chatty tutorial characters) and brand personae foster liking and trust; crossovers with beloved IPs borrow pre‑existing liking from other franchises.[^3]
- **Scarcity**: Limited‑time events, battle pass seasons, and rotating shops create scarcity and urgency, especially when coupled with countdown timers and “almost sold out” cues.[^6][^3]
- **Unity**: Guilds, clans, and factions create an in‑group; cosmetics and tags signaling membership (“founder,” “beta tester,” national teams) harness unity to drive coordinated behavior and peer‑norm enforcement.[^17][^3]

From an ethical standpoint, these principles become manipulative when:

- Exchange is asymmetric or deceptive (e.g., “free” gifts contingent on hidden commitments).
- Scarcity is fake (fake timers, fake stock) rather than grounded in actual constraints.[^6]
- Social proof is fabricated (bots, fake reviews, fake “friends playing”).[^6]


## 3. Voss’s tactical empathy and its applications

### 3.1 Core elements of Voss’s framework

Chris Voss’s *Never Split the Difference* is a field‑driven negotiation framework derived from FBI hostage negotiation, emphasizing emotional attunement (“tactical empathy”) over rational trade‑offs. Key techniques include:[^18][^19]

- **Tactical empathy**: Actively naming and validating the counterpart’s emotions and perspective (“It seems like you are frustrated by…”), without necessarily agreeing, to reduce defensiveness and foster trust.[^18]
- **Mirroring**: Repeating the last few critical words of the other person’s statement in a calm, inquisitive tone, encouraging elaboration and deeper disclosure.[^19][^18]
- **Labeling**: Using phrases like “It seems like…,” “It sounds like…,” or “It looks like…” to articulate the other side’s emotional state, followed by silence to let the label sink in.[^18]
- **“Late‑night FM DJ” voice**: Lowered, slow, calm delivery to de‑escalate tension and convey control and safety.[^19][^18]
- **Calibrated questions**: Open‑ended “what” and “how” questions that force the counterpart to solve your problem for you (“How am I supposed to do that?”), maintaining their sense of agency while shifting constraints.[^18]
- **Accusation audit**: Preemptively naming all the negative things the counterpart could say about you (“You probably think we’ve been ignoring your concerns…”) to neutralize them.[^18]
- **“That’s right” vs. “You’re right”**: Seeking genuine alignment (“That’s right”) rather than dismissive agreement (“You’re right”), using summarization and mirroring to reach shared understanding.[^18]

The empirical base is thinner than Cialdini’s formal lab research; Voss’s framework is largely built from case histories and applied negotiation practice, though it is broadly consistent with conversation analysis and counseling micro‑skills (active listening, reflection, validation).[^20][^18]

### 3.2 Contrast with Cialdini

- **Origin**: Cialdini’s model arises from controlled experiments and broad field studies on compliance and persuasion; Voss’s from high‑stakes hostage and kidnapping negotiations optimized for safety and practical success.[^18][^3]
- **Level of abstraction**: Cialdini offers general heuristics (“reciprocity”, “social proof”) applicable to mass audiences; Voss describes interactional micro‑techniques (tone, phrasing, sequencing) for one‑to‑one negotiations.[^18][^3]
- **Ethical posture**: Cialdini explicitly frames his principles as tools that can be used ethically or exploitatively; Voss frames his techniques as ways to reach better, safer agreements but they can clearly be weaponized in sales or manipulation.[^3][^18]

### 3.3 Transferability to product and game design

Direct transfer is partial, because Voss’s methods presume live, synchronous dialogue:

- **Transfers reasonably well**:
  - Conversational UX: Support chatbots, NPC dialogue systems, or live ops support can use mirroring and labeling to de‑escalate angry players (e.g., “It sounds like you’re feeling blindsided by this balance change.”).[^18]
  - Onboarding and live service comms: “Late‑night FM DJ” voice maps to tone guidelines—calm, reassuring copy during outages, bans, or billing incidents.
  - Calibrated questions in surveys: Asking “What made you stop playing ranked?” rather than yes/no prompts yields richer feedback and preserves player agency.

- **Transfers poorly / easily becomes manipulative**:
  - Embedding tactical empathy into in‑game monetization dialogues (“It sounds like you’re frustrated about failing this level… here’s a limited‑time offer”) risks crossing into emotional exploitation, especially for frustrated or vulnerable players.
  - Designing scripted “accusation audits” that anticipate and neutralize objections to spending can mirror coercive sales scripts; at scale, this starts to look like automated high‑pressure selling.

Ethically, Voss‑style techniques in games are best constrained to conflict resolution, support, and safety contexts (e.g., moderating harassment), not to drive monetization or exploit frustration loops.


## 4. Behavioral economics and choice architecture

### 4.1 System 1 / System 2 and dual‑process framing

Kahneman’s *Thinking, Fast and Slow* popularized the System 1 / System 2 distinction: System 1 is fast, automatic, associative, and heuristic; System 2 is slow, deliberate, and effortful. Behavioral biases often arise from System 1 shortcuts, while traditional rational choice models implicitly assume System 2 dominance. In UX and game design, almost all moment‑to‑moment interaction runs through System 1 (habitual play, quick menu decisions), while some metagame and spending decisions may recruit System 2 (comparing subscription tiers).[^12]

Designers are effectively choice architects: they structure defaults, information presentation, and available options so that System 1 heuristics are triggered in particular ways. Thaler and Sunstein’s “libertarian paternalism” in *Nudge* argues that it is impossible not to influence choices via design, so designers should steer people toward welfare‑enhancing choices while preserving easy opt‑out.[^4]

### 4.2 Key biases: defaults, framing, anchoring, endowment, loss aversion

- **Defaults and status quo bias**: People are more likely to stick with pre‑selected options or the current state, as highlighted by work on status quo bias and default effects in savings plans and safety choices. In digital products, default opt‑ins, auto‑renewals, and preselected checkboxes leverage this bias.[^11]
- **Framing**: Equivalent outcomes framed as gains or losses can produce different choices, as in prospect theory’s finding that people are risk‑averse over gains and risk‑seeking over losses. UI copy like “You’ll lose your streak” versus “Keep your streak going” uses this asymmetry.[^12]
- **Anchoring**: Initial numeric values shape subsequent judgments, even when arbitrary; anchoring is robust across expert and non‑expert populations. Price anchoring appears in the classic three‑tier pricing layout where the high‑priced tier makes the mid‑tier seem reasonable.[^2]
- **Endowment effect**: People demand more to give up something they own than they would pay to acquire it, as documented by Kahneman, Knetsch, and Thaler’s experiments with mugs and wine. In games, temporary ownership (trial items, loaned characters) can increase willingness to pay when the item is about to be removed.[^11]
- **Loss aversion**: Losses loom larger than same‑sized gains; early estimates suggested a loss aversion coefficient around 2–2.5, though more recent work shows that magnitude and context moderate the effect and meta‑analyses challenge its universality.[^2][^4]

### 4.3 Replication and critique

Behavioral economics has been hit by the broader replication crisis, especially for small‑sample lab effects and some priming‑style findings. However:[^4]

- Core biases like anchoring and endowment effects have substantial replications, including recent work showing endowment effects even for non‑instrumental information.[^21][^2]
- Large‑scale field experiments suggest that the average impact of “nudges” in the wild is smaller than early meta‑analyses claimed, with publication bias inflating reported effect sizes.[^4]
- Some critics argue that once publication bias is corrected, aggregate evidence for nudging’s efficacy is weaker than proponents suggest, especially for generic, low‑salience interventions.[^4]

The takeaway for game design is that these biases are real but their effect sizes and boundary conditions matter. Over‑reliance on lab‑derived micro‑effects without field validation is risky; robust effects like defaults, salience, and clear incentives are more reliable than subtle priming.

### 4.4 Choice architecture in products and games

Examples of behavioral design choices:

- **Defaults**: Auto‑enrollment in newsletters or data sharing; auto‑renewing subscriptions; pre‑selected “confirm” options in dialogs. In games, enabling in‑app purchases by default or pre‑selecting “buy again” relies on status quo bias.[^8]
- **Anchoring and price ladders**: Presenting high‑priced bundles first to set anchors; using “most popular” tags on mid‑priced options to steer choice.[^2]
- **Endowment and trials**: Granting temporary access to premium skins or passes, then asking players to pay to keep them; progress bars that show “90% complete, don’t lose your progress.”[^11]
- **Loss aversion and streaks**: Daily login streaks or league ranks where players are told what they stand to lose; time‑limited boosts that expire unless the player pays to extend.[^12]

Ethically, the libertarian paternalism frame supports nudges when they help players achieve their own stated goals (e.g., reminders to take breaks, spend caps, default privacy protections), but using the same tools to drive over‑spending or compulsive engagement conflicts with respect for autonomy.


## 5. Historical propaganda research (Bernays, wartime)

### 5.1 Bernays and the founding of public relations

Edward Bernays, a nephew of Freud, is widely described as a pioneer or “father” of public relations; his books *Crystallizing Public Opinion* (1923) and *Propaganda* (1928) systematized how elites can shape mass opinion using psychology and media. He argued that invisible “governments” of propaganda specialists are necessary to manage mass democracies, using staged events, expert endorsements, news framing, and the creation of symbols.[^5][^22][^23][^24][^25]

Key techniques from Bernays’s work include:

- **Third‑party endorsements**: Using respected organizations or experts to legitimize a product or policy (e.g., medical endorsements for cigarettes before health risks were widely known).[^23][^5]
- **Event engineering**: Staging newsworthy events that embody the desired message (e.g., “Torches of Freedom” march to link women’s smoking with liberation).[^23]
- **Segmentation and targeting**: Identifying “opinion leaders” and crafting campaigns that ripple through networks.[^5]
- **Symbolic association**: Linking products or policies with deep‑seated values (freedom, modernity, patriotism).[^23]

These techniques map cleanly onto modern marketing, influencer campaigns, and live‑ops events in games, though Bernays’s unapologetic elitism and manipulation raise clear ethical flags.

### 5.2 Frankfurt School critique

The Frankfurt School, particularly Adorno and Horkheimer’s “culture industry” thesis in *Dialectic of Enlightenment*, argued that mass‑produced culture functions as an industry that standardizes entertainment to pacify the masses and reproduce capitalist ideology. Culture becomes a commodity that manufactures pseudo‑needs and distracts from structural injustice; propaganda and advertising are seen as continuous with entertainment rather than distinct domains.[^13][^25][^26][^27]

Applied to Bernays, Frankfurt School thinkers emphasize how PR and propaganda subsume “public opinion” into orchestrated mass manipulation, eroding critical autonomy. For game design, the critique is a warning: highly optimized engagement and monetization systems can become part of a broader apparatus that shapes desires and norms in ways users cannot easily contest.

### 5.3 World War II propaganda research

World War II catalyzed systematic propaganda research:

- **Harold Lasswell**’s *Propaganda Technique in the World War* (originally analyzing WWI) and his Wartime Communications Project used content analysis to study war propaganda and developed his famous “Who says what to whom, through what channel, with what effect?” communication model.[^28][^29][^30][^31]
- Lasswell identified propaganda objectives such as mobilizing hatred against the enemy through atrocity stories, maintaining allied morale, winning over neutrals, and demoralizing opponents.[^29][^30]
- **Yale communication program (Hovland et al.)**: Post‑war, Carl Hovland and colleagues ran experiments on message order, source credibility, fear appeals, and one‑sided vs. two‑sided messages in persuasion, directly linking wartime propaganda questions to academic social psychology.[^32]

These traditions underpin later influence work: Cialdini draws on the source credibility and message framing lines; modern information‑ops research extends Lasswell’s framework to social media. The ethical fault line is clear: the same techniques can inform civic education or disinformation.


## 6. Declassified intelligence agency behavioral research — what is actually known

### 6.1 MKULTRA, ARTICHOKE, and related programs

**MKULTRA** was a CIA program in behavioral modification and chemical interrogation run by the Office of Scientific Intelligence from the early 1950s into at least the late 1960s, using unwitting U.S. and Canadian subjects to test drugs (notably LSD), hypnosis, sensory deprivation, and other methods. The program’s full scope is hard to reconstruct because then–CIA Director Richard Helms ordered many records destroyed in 1973, so much of what is known comes from surviving documents and 1970s Congressional investigations (e.g., Church Committee hearings).[^33][^34][^35][^36]

Declassified and archival materials indicate:

- Research on LSD and other psychoactive substances as “truth serums” or tools to destabilize subjects during interrogation.[^34][^35][^33]
- Experiments with sensory deprivation, isolation, electroshock, and sleep deprivation, influenced by academic work from Donald Hebb and Ewen Cameron.[^37][^34]
- Programs BLUEBIRD and ARTICHOKE that preceded or paralleled MKULTRA, exploring drugs, hypnosis, and extreme isolation for interrogation and incapacitation.[^33][^34]

Speculative claims about full “mind control,” implanted commands, or successful long‑term behavioral programming exceed the declassified evidence; documents show aggressive, unethical experimentation and attempts at behavioral influence but also significant technical failure and lack of systematic success.[^35][^36]

### 6.2 KUBARK and interrogation manuals

The 1963 **KUBARK Counterintelligence Interrogation** manual, declassified and available via the National Security Archive, synthesizes research on interrogation and coercive techniques. It cites “scientific inquiries” into debility, dependency, and dread, as well as sensory isolation, hypnosis, and reactions to pain and fear.[^38][^39][^40][^41]

Key influence‑related themes:

- **Debility, dependency, dread**: The idea that breaking resistance involves inducing physical and psychological weakness, creating dependence on the interrogator for relief, and instilling fear and uncertainty.[^39][^37]
- **Environmental and sensory control**: Manipulating light, sound, sleep, and social contact to disorient the subject.[^39]
- **Non‑coercive vs. coercive approaches**: The manual distinguishes “non‑coercive” rapport‑based questioning from “coercive” methods, while clearly describing techniques that today would be classified as torture.[^40][^38]

These documents are about interrogation, not consumer persuasion; ethically, they sit far outside acceptable practice and are relevant mainly as cautionary boundaries.

### 6.3 Stargate and remote viewing

The **Stargate Project** (and its predecessors) was a small U.S. Army and DIA unit established in the late 1970s to investigate “remote viewing” and other purported psychic phenomena for intelligence purposes. Declassified summaries indicate that:[^42][^43][^44][^45]

- The program funded laboratory experiments and operational taskings using remote viewers to describe distant targets.[^44][^42]
- Reviews in the mid‑1990s, including an American Institutes for Research (AIR) evaluation for the CIA, concluded that remote viewing had not provided useful, actionable intelligence, although some lab studies showed small statistical anomalies that could reflect methodological artifacts.[^46][^43][^45]
- The program was terminated and declassified in 1995.[^43][^42]

The mainstream scientific consensus is that remote viewing lacks replicable evidence and is best treated as pseudoscience; its main relevance here is to mark the outer boundary of speculative influence research versus empirically grounded behavior science.[^45]

### 6.4 NSA, Five Eyes, and data‑driven behavioral inference

Documents from the Snowden leaks and subsequent reporting describe large‑scale surveillance and data processing by the U.S. NSA and allied Five Eyes agencies (U.K., Canada, Australia, New Zealand). Programs such as PRISM, XKEYSCORE, and upstream collection ingest bulk communications metadata and content, with subsequent analysis aiming at “actionable intelligence.”[^47][^48][^49][^50]

- **PRISM**: Access to data from major U.S. tech companies under FISA orders, enabling collection of stored communications and metadata on foreign targets.[^48]
- **XKEYSCORE**: A search and analysis system described as a “one‑stop shop” for querying collected content and metadata, including real‑time tracking.[^49]
- **Five Eyes alliance**: A cooperative arrangement where member states share signals intelligence and, according to human‑rights reporting, engage in mass surveillance practices that raise privacy and civil‑liberty concerns.[^50]

While the disclosed documents focus on collection and targeting, not on explicit “behavioral modification” programs, scholars such as Shoshana Zuboff argue that the same data infrastructures enabling surveillance capitalism also support new forms of instrumentarian power, where behavioral data are used to predict and shape actions rather than merely observe them.[^10][^51][^52][^53]


## 7. Modern information operations and influence campaigns

### 7.1 Academic and think‑tank literature on information warfare

Information warfare and influence operations are now mature topics in security studies and communication research. Definitions typically emphasize the use of information and communication technologies to gain advantage by manipulating adversaries’ perceptions and decisions, often blending cyber operations, propaganda, and psychological operations.[^54][^55]

- Information warfare is described as manipulating information trusted by a target, without their awareness, so they act against their interests but in favor of the operator, often via propaganda, disinformation, and denial of accurate information.[^55]
- RAND and other think tanks analyze disinformation “chains” from content creation through amplification to audience effects, and model policy interventions across each link.[^56][^57]
- NDU and similar institutions frame social media as a “force multiplier” for information operations, emphasizing techniques such as identity theft, bot amplification, targeted ads, psychometric profiling, and algorithm gaming.[^58]

### 7.2 Cambridge Analytica and Facebook data

The Facebook–Cambridge Analytica scandal involved the harvesting of tens of millions of Facebook profiles via a personality‑quiz app and subsequent use of that data for political micro‑targeting in U.S. and U.K. campaigns.[^59][^60][^61][^62]

Key points where narrative exceeds evidence:

- **Data harvesting**: Facebook acknowledged that data from up to ~87 million users were improperly shared with Cambridge Analytica through the “thisisyourdigitallife” app, which collected data on users and their friends.[^60][^62]
- **Psychographic targeting claims**: Cambridge Analytica advertised itself as using detailed psychographic models (e.g., OCEAN scores) to micro‑target persuadable voters; independent analyses suggest their models were less effective than claimed, and much of the work resembled standard data‑driven political advertising with richer data.[^63][^60]
- **Impact on elections**: There is no consensus empirical proof that Cambridge Analytica’s work decisively swung major elections; evidence supports that it was part of a broader ecosystem of targeted political advertising and disinformation, but causal attribution is very difficult.[^61][^60][^63]

For influence taxonomy purposes, Cambridge Analytica represents:

- Large‑scale **behavioral data extraction** without meaningful consent.
- Targeting based on inferred vulnerabilities and identity clusters.
- Blending of legitimate persuasion (tailored messaging) with opaque profiling and disinformation.

### 7.3 State‑actor influence operations

Russian, Chinese, and other state actors have conducted extensive social‑media‑based operations:

- The Russian **Internet Research Agency** (IRA) ran social media campaigns targeting U.S. and European audiences, creating fake personas, pages, and groups to stoke existing divisions, amplify conspiracies, and depress turnout; U.S. indictments and academic analyses detail tactics including identity theft, theme pages, botnets, and targeted ads.[^64][^65][^58]
- Russian operations are described as one of the most effective influence campaigns in history, leveraging social media’s affordances (micro‑targeting, algorithmic amplification, low‑cost account creation) to scale classic propaganda techniques.[^65][^58]
- Chinese information operations similarly mix state media content, coordinated inauthentic behavior, and diaspora targeting, particularly around issues such as Hong Kong protests, COVID‑19 narratives, and Xinjiang.[^66][^67][^68][^69]

Techniques include:

- Creation of **sockpuppet personas** posing as ordinary citizens.[^58]
- **Cross‑platform amplification** via bots and coordinated posting.[^66][^58]
- **Narrative seeding**: using small, targeted interventions early in a news cycle and letting organic users propagate the content.[^67][^54]
- **Exploitation of platform mechanics** (trending, recommendation systems) to increase reach.[^70][^58]

### 7.4 RAND, Brookings, and other analyses

- RAND reports on Russian social media influence propose disinformation “chains” and policy options, highlighting that counter‑measures must address discovery, labeling, and resilience, not just content takedown.[^56]
- Brookings working papers on “(Dis)information wars” and related events analyze how disinformation supply on social media differs from traditional propaganda, with inauthentic accounts pretending to be ordinary users significantly boosting spread.[^71][^68][^70]
- Policy‑oriented work emphasizes transparency in ad targeting, platform accountability, and digital literacy as key defenses.[^68][^57]


## 8. Dark patterns taxonomy and regulatory state

### 8.1 Brignull’s deceptive design taxonomy

Harry Brignull coined “dark patterns” (reframed as “deceptive patterns”) to describe interface designs that trick users into actions they did not intend, such as buying, subscribing, or sharing more than they would have otherwise. The deceptive.design taxonomy includes patterns directly relevant to games:[^72][^7][^6]

- **Roach motel / hard to cancel**: Easy to sign up, hard to leave—complex cancellation flows, opaque account deletion.[^72][^6]
- **Confirmshaming**: Using guilt‑inducing copy in opt‑outs (“No thanks, I hate saving money”).[^6]
- **Sneak into basket / sneaking**: Adding items or services by default into the cart or upgrading without clear consent.[^72][^6]
- **Forced continuity / hidden subscription**: Free trials that silently auto‑renew without clear reminders or easy cancellation.[^72][^6]
- **Privacy Zuckering**: Nudging users to share more data than they realize or intend, often via misleading defaults or confusing privacy settings.[^7][^72]
- **Disguised ads**: Ads that look like native content or system UI.[^72][^6]
- **Misdirection and trick questions**: Visual hierarchy and wording that steer people toward the option beneficial to the service, obscuring the more privacy‑ or user‑protective choice.[^72][^6]
- **Friend spam**: Triggering invitations or posts to a user’s contacts in ways they did not clearly authorize.[^72][^6]

Academic work builds on Brignull, grouping patterns into higher‑level strategies such as nagging, obstruction, sneaking, interface interference, and forced action.[^72]

### 8.2 European Commission and OECD analyses

A 2022 European Commission behavioral study on unfair commercial practices in the digital environment found that 97% of popular websites and apps used at least one dark pattern, with hidden information/false hierarchy, preselection, nagging, difficult cancellations, and forced registration particularly prevalent. The study emphasizes that these patterns often operate in a gray zone between persuasion and manipulation and can exploit consumer vulnerabilities and inertia.[^73][^8]

OECD work on “dark commercial patterns” and legal analyses of the EU Digital Services Act (DSA) map how many patterns are already covered by the Unfair Commercial Practices Directive (UCPD), GDPR, and new DSA/DMAs, especially when they materially distort consumer behavior.[^74][^73]

### 8.3 Regulatory actions: FTC, EU DSA, and others

- **FTC vs. Epic Games (Fortnite)**: In 2022, Epic agreed to pay about $520 million to settle FTC allegations, including $245 million in refunds related to “dark patterns” that tricked players into unwanted purchases and obstructed cancellation and refund processes. The FTC highlighted privacy‑invasive defaults and deceptive interfaces, especially impacting children and teens.[^14][^75][^15][^76][^77]
- **FTC vs. Amazon (Prime)**: Separate actions have targeted “roach motel”‑style Prime subscription cancellation flows and manipulative renewals (not detailed in sources above but part of the same enforcement trend).[^75]
- **EU Digital Services Act (DSA)**: The DSA explicitly prohibits dark patterns on online platforms and complements existing rules like the UCPD and GDPR. Dark patterns that subvert or impair user autonomy or choice—especially for minors—are particularly scrutinized.[^78][^73][^74][^7]

For game design, this regulatory trajectory suggests that using dark patterns for monetization is increasingly risky, especially when minors are involved or when billing and cancellation flows are affected.

### 8.4 Dark patterns in games specifically

Games often exhibit:

- **Roach motels / hard to cancel**: Difficult paths to cancel subscriptions or recurring passes on consoles or mobile.[^8][^14]
- **Nagging and forced action**: Repeated pop‑ups encouraging spending or account linking mid‑game.[^72]
- **Sneaking and hidden costs**: Adding extra consumables at checkout; unclear conversion rates between fiat and in‑game currency.[^77][^72]
- **Privacy‑invasive defaults**: Voice chat on by default, public profiles, and permissive friend discovery exposing minors to harassment.[^15][^76][^14]

Regulators now interpret many of these practices as unfair or deceptive, not just “aggressive marketing,” especially when combined with vulnerable audiences and complex virtual economies.[^73][^77][^8]


## 9. Commitment escalation and sunk cost mechanics

### 9.1 Academic literature on sunk cost and escalation of commitment

The **sunk cost fallacy** and **escalation of commitment** describe a tendency to persist in a failing course of action due to prior investments of time, money, or effort. Early lab work (e.g., Staw, 1976; Arkes & Blumer, 1985) showed that participants invest more into failing projects when they are responsible for the initial decision and have already invested resources.[^79][^80]

Subsequent literature has explored:

- **Escalation bias**: Preference for reinvesting in poorly performing projects over successful ones; some experiments find limited evidence for this in realistic managerial tasks, while others support it, suggesting context and framing matter.[^81][^82][^83]
- **Inaction effect**: After negative outcomes, people may feel a stronger obligation to take action (rather than inaction) to avoid further losses, which can interact with sunk costs.[^80][^79]

The empirical picture is mixed: some recent experimental economics work finds weaker sunk cost effects when real monetary stakes and clean designs are used, suggesting that classic demonstrations may overstate the effect or be partly driven by demand characteristics. Still, field data in domains like corporate investment and military escalation show patterns consistent with escalation of commitment.[^82][^81]

### 9.2 Implementation in subscriptions, freemium games, and gambling

Games and gambling products leverage sunk costs and escalation in several ways:

- **Progression systems**: Long‑term grinds and battle passes encourage players to “get full value” from past playtime by finishing tracks; near‑completion framing (“You’re almost there”) taps sunk costs and loss aversion.[^12]
- **Subscription design**: Time‑gated content and “loyalty” rewards tied to consecutive months of subscription increase psychological costs of cancelling; players may continue paying to avoid “wasting” prior investment.[^7]
- **Freemium and microtransactions**: Small early purchases lower future spending resistance; players rationalize further spending to justify initial outlays.
- **Gambling mechanics**: Near‑misses, variable ratio reinforcement schedules, and loyalty programs all encourage chasing losses and staying “just one more spin” longer than rational EV would justify.[^81]

From a regulatory perspective, many gambling and loot‑box regulations aim to limit or disclose mechanics that foster escalation, especially for minors or problem gamblers.

### 9.3 Fresh start effects as a countermeasure

The **fresh start effect** research by Dai, Milkman, and Riis shows that salient temporal landmarks (e.g., New Year, birthdays, start of week/month) increase goal‑pursuit behaviors such as diet search, gym visits, and goal commitments. These landmarks psychologically separate the “old self” from the “new self,” making it easier to reset and change behavior.[^84][^85][^86][^87][^88]

For game design, this suggests counter‑design strategies:

- Providing explicit “fresh start” options—resetting progress, switching modes, or taking a “season off” without penalty—can help players break escalation cycles.
- Temporal landmarks (new seasons, anniversaries) can be framed as opportunities to rebalance time and spending, not just upsell new content.


## 10. The ethics demarcation — where the legitimate–manipulative line sits

### 10.1 Belmont Report principles applied beyond research

The Belmont Report defined three core principles for human subjects research—respect for persons (autonomy), beneficence, and justice—which have been widely adopted in research ethics and are increasingly referenced in tech ethics.[^9][^89][^90][^91][^92]

- **Respect for persons (autonomy)**: Treating individuals as autonomous agents, requiring informed, voluntary participation with adequate information and freedom to withdraw.[^89][^91][^9]
- **Beneficence**: Do not harm; maximize possible benefits and minimize possible harms; ensure risks are reasonable in relation to anticipated benefits to individuals or society.[^91][^9][^89]
- **Justice**: Fair distribution of risks and benefits; avoid exploiting easily available or vulnerable populations simply because they are easier to manipulate.[^90][^92][^9]

Transposed to product and game design, these principles suggest:

- **Autonomy**: Interfaces should enable informed, revocable consent; dark patterns that subvert user intentions violate respect for persons.[^8][^7]
- **Beneficence**: Engagement and monetization mechanics should not create foreseeable, significant harm (e.g., fostering addiction, inducing large unplanned expenditures, exploiting minors’ developmental vulnerabilities).[^14][^77]
- **Justice**: Design choices should not concentrate harms on vulnerable groups (children, low‑income players, people with gambling problems) while extracting disproportionate value.[^73][^8]

### 10.2 Industry and regulatory boundaries

Industry “best practices” are evolving under regulatory pressure:

- **Dark patterns**: Increasingly recognized as manipulative, not merely persuasive; the EU DSA explicitly bans them on platforms, and the FTC frames them as unfair or deceptive acts under Section 5 of the FTC Act.[^78][^74][^77][^14][^7]
- **Children and teens**: COPPA in the U.S., GDPR‑K in the EU, and enforcement actions against Epic demonstrate stricter expectations around defaults, communications, data collection, and monetization for minors.[^76][^15][^14]
- **Data and surveillance**: Zuboff and others criticize surveillance capitalism’s extraction and use of behavioral surplus to manipulate users as incompatible with democratic autonomy; even when legal, many such practices are ethically suspect.[^51][^52][^53][^10]

Practically, a defensible line can be drawn:

- **Legitimate persuasion**: Accurate information, transparent pricing, clear social proof, optional incentives, and motivational framing aligned with user‑stated goals; default settings that enhance privacy and well‑being.[^8][^4]
- **Manipulation**: Designs that exploit cognitive biases in ways users cannot reasonably anticipate, particularly when obscuring material information or limiting meaningful choice—e.g., hidden subscriptions, misleading countdowns, fake scarcity, obfuscated cancel flows, data‑driven targeting of vulnerabilities.[^14][^7][^73][^6]


## 11. Direct transfer notes for game design

### 11.1 Usable techniques (within ethical and regulatory constraints)

These techniques can generally be used in conventional games and even regulated gambling, provided implementation is transparent and non‑exploitative:

- **Clear social proof and unity**: Showing real concurrent player counts, honest popularity indicators, and authentic community stories; fostering guilds and co‑op play that build genuine relatedness rather than creating pressure to overspend.[^17][^3]
- **Benign reciprocity**: Welcome gifts, loyalty rewards, and surprise cosmetics that are not contingent on hidden commitments or automatic billing; gifts that do not condition future access on payment.[^16]
- **Competence‑aligned difficulty and feedback**: Flow‑oriented challenge curves, clear feedback, and skill‑based progression support player agency and mastery rather than frustration loops.[^12]
- **Goal‑supportive nudges**: Break reminders, budgeting tools, optional spending limits, and “session goals” that help players align play with their own intentions, analogous to welfare‑enhancing nudges in behavioral economics.[^86][^4]
- **Transparent defaults**: Privacy‑protective and spending‑protective defaults (voice chat off for minors, no saved cards by default, explicit confirmation for purchases) consistent with regulatory expectations.[^14][^8]

### 11.2 Gray‑zone techniques that require safeguards

These are powerful mechanisms that can easily tip into manipulation, especially when combined with vulnerable users or opaque systems:

- **Scarcity and urgency**: Limited‑time events and rotating shops are acceptable when scarcity is real and clearly communicated; fake timers, endless “last chance” banners, or intentionally confusing event endpoints are manipulative.[^8][^6]
- **Streaks and loss framing**: Daily streaks and ladder systems are strong engagement drivers; to avoid unhealthy escalation, provide forgiving grace periods, “freeze” tokens, or the option to reset without penalty.[^86][^12]
- **Endowment and trials**: Temporary access to premium items can be fair if the conditions and end date are clear and if loss framing is not overly aggressive (e.g., no high‑pressure “pay or lose everything now” popups at emotionally charged moments).[^11]
- **Personalized offers**: Using behavioral data to personalize bundles or discounts can be acceptable if pricing is non‑discriminatory and players understand that personalization is happening; targeting heavy spenders or vulnerable patterns with tailored “rescue” offers is ethically fraught.[^10][^51]

Safeguards include: disclosure of personalization, spending dashboards, self‑exclusion or cooling‑off features, and independent audits of algorithmic targeting.

### 11.3 Off‑limits techniques in regulated gambling and high‑risk products

Given current regulatory trends and ethical standards, certain techniques should be considered off‑limits or extremely constrained, especially in regulated gambling or games with loot‑box‑like mechanics:

- **Classic dark patterns in billing and cancellation**: Hard‑to‑cancel subscriptions, hidden subscriptions, sneaking extra items into carts, and deceptive refund flows are squarely in the crosshairs of the FTC and EU regulators.[^7][^14][^8][^6]
- **Manipulative defaults for minors**: Voice chat, public profiles, stored payment methods, and social discovery “on” by default for children and teens have already triggered enforcement actions.[^15][^76][^14]
- **Targeting identified problem spenders**: Using behavioral or financial signals to push high‑risk players toward more spending (loss‑chasing offers, VIP pressure) conflicts with beneficence and justice and is likely to be treated analogously to predatory gambling practices.[^50][^81]
- **Borrowing from coercive interrogation research**: Any attempt to model game loops on debility, dependency, and dread (e.g., mechanics aimed at sleep deprivation or social isolation) crosses clear ethical boundaries and risks regulatory backlash.[^37][^39]

For a regulated gambling product, design should be defensible under the Belmont‑inspired triad: it should preserve autonomy via informed, revocable consent; limit harm via robust responsible‑gambling tools; and avoid concentrating harms on vulnerable populations.


## 12. Annotated reference list (selected)

This section highlights key sources and how they contribute to the influence toolkit.

- **Cialdini, Robert – *Influence* and *Pre‑Suasion***: Foundational articulation of the seven principles of influence, heavily cited in marketing and UX practice; good for understanding reciprocity, social proof, authority, and unity in mass persuasion.[^17][^16][^3]
- **Voss, Chris – *Never Split the Difference***: Field‑driven negotiation manual introducing tactical empathy, mirroring, labeling, calibrated questions, and the “late‑night FM DJ voice”; useful for interpersonal influence and conversational design, but empirically less formal than Cialdini.[^19][^18]
- **Kahneman, Daniel – *Thinking, Fast and Slow***: Synthesizes decades of work on heuristics and biases, prospect theory, and dual‑process models; essential backdrop for understanding how System 1/2 interact with interface design.[^12]
- **Thaler, Richard & Sunstein, Cass – *Nudge***: Introduces libertarian paternalism and choice architecture; provides conceptual grounding for defaults, framing, and welfare‑enhancing nudges and a foil for debates about the limits of behavioral interventions after the replication crisis.[^4]
- **Kahneman, Knetsch, & Thaler – “The Endowment Effect, Loss Aversion, and Status Quo Bias”**: Classic JEP paper documenting endowment effects and status quo bias, tightly linked to prospect theory.[^11]
- **Replication and critique literature**: Meta‑analyses and critiques of nudging and loss aversion that correct for publication bias and challenge over‑generalization of lab findings.[^21][^2][^4]
- **Bernays, Edward – *Crystallizing Public Opinion* and *Propaganda***: Early systematic manuals on PR and propaganda that prefigure modern strategic communications and influence campaigns; relevant both as technique catalogues and as objects of ethical critique.[^24][^25][^5][^23]
- **Frankfurt School – Adorno & Horkheimer’s “Culture Industry”**: Critical theory framing of mass media and entertainment as tools of ideological control and pacification; useful as a macro‑level critique of engagement‑centric design.[^26][^27][^13]
- **Lasswell, Harold – *Propaganda Technique in the World War* and WWII communication projects**: Early empirical work on propaganda objectives and content analysis, giving a communication‑theory backbone to understanding modern information operations.[^30][^31][^28][^29]
- **CIA KUBARK manual and MKULTRA documentation**: Declassified materials showing the extremes of coercive behavioral research and interrogation tactics; important mainly as ethical boundary markers rather than practical templates.[^41][^36][^38][^40][^34][^35][^37][^39][^33]
- **Stargate and remote viewing evaluations**: Declassified reports and external reviews demonstrating that some speculative programs lacked actionable value despite modest lab anomalies, underscoring the need to separate serious behavioral science from pseudoscience.[^42][^43][^44][^45]
- **Snowden‑era surveillance and Five Eyes analyses**: Journalistic and NGO reporting on programs like PRISM and XKEYSCORE and the Five Eyes alliance, clarifying how large‑scale data collection feeds both intelligence and potential behavioral inference systems.[^47][^48][^49][^50]
- **Zuboff, Shoshana – *The Age of Surveillance Capitalism***: Conceptual framework for surveillance capitalism, behavioral surplus, and instrumentarian power; invaluable for thinking about data‑driven personalization, monetization, and influence in platforms and games.[^52][^53][^51][^10]
- **RAND, Brookings, NDU, and related information‑ops literature**: Provide structured views of disinformation chains, Russian and Chinese operations, and policy responses; support understanding platform‑scale influence dynamics beyond individual persuasion.[^69][^57][^71][^68][^54][^70][^65][^56][^58]
- **Harry Brignull – deceptive.design & *Deceptive Patterns***: Original taxonomy and ongoing documentation of dark patterns in digital products; key for mapping manipulative UI techniques and tracking regulatory responses.[^93][^94][^7][^6][^72]
- **European Commission 2022 behavioral study on dark patterns**: Large‑scale mystery‑shopping study quantifying dark pattern prevalence and typology in EU digital markets; crucial empirical baseline.[^73][^8]
- **FTC settlements and guidance (Epic Games, Amazon Prime)**: Concrete regulatory case law around dark patterns, deceptive interfaces, and children’s privacy in games and subscriptions.[^75][^76][^77][^15][^14]
- **Sunk cost and escalation literature**: Classic and modern studies on escalation of commitment, sunk cost effects, and inaction bias; help explain why players over‑invest in failing strategies or products.[^83][^79][^82][^80][^81]
- **Fresh start effect research (Dai, Milkman, Riis)**: Empirical evidence on temporal landmarks motivating goal initiation; offers conceptual tools for designing break points and recovery mechanisms in games.[^85][^87][^88][^84][^86]
- **Belmont Report and derivative guidance**: Foundational ethical framework for autonomy, beneficence, and justice; increasingly applied to AI and tech design as a normative benchmark.[^92][^9][^89][^90][^91]

Taken together, these sources map a broad but coherent influence toolkit with clear lines between evidence‑backed mechanisms and speculative or ethically unacceptable practices. For game design, the challenge is not to avoid influence altogether—that is impossible—but to wield it in ways that respect player autonomy, avoid foreseeable harm, and withstand both scholarly and regulatory scrutiny.

---

## References

1. [Cialdini's 6 Principles of Persuasion: A Simple Summary - People-Shift](https://people-shift.com/articles/cialdinis-6-principles-of-persuasion/) - The six key principles Cialdini identified are: reciprocity, scarcity, authority, commitment and con...

2. [Loss Aversion and Anchoring Effect: A Review of Behavioral ...](https://direct.ewa.pub/proceedings/aemps/article/view/27733) - The anchoring effect and loss aversion are two key ideas in behavioural economics that are examined ...

3. [How to Use Cialdini's 6 Principles of Persuasion to Boost Conversions](https://cxl.com/blog/cialdinis-principles-persuasion/) - The principles are reciprocity, commitment or consistency, consensus or social proof, authority, lik...

4. [Behavioral Economics Reading List: Replication Failures ...](https://www.thebehavioralscientist.com/articles/behavioral-economics-reading-list-replication-failures-critical-views) - A collection of papers that are critical of behavioral economics and its findings.

5. [Crystallizing Public Opinion: The Classic Work That Shaped the ...](https://books.google.com/books/about/Crystallizing_Public_Opinion.html?id=v_N60QEACAAJ) - First published in 1923, Crystallizing Public Opinion by Edward L. Bernays laid the groundwork for t...

6. [Types of Deceptive Pattern](https://www.deceptive.design/types) - Types of deceptive pattern. Tricks used in websites and apps that make you do things that you didn't...

7. [Deceptive Patterns (aka Dark Patterns) - spreading awareness since ...](https://www.deceptive.design) - Deceptive patterns (also known as “dark patterns”) are tricks used in websites and apps that make yo...

8. [Behavioural study on unfair commercial practices in the digital ...](https://op.europa.eu/en/publication-detail/-/publication/606365bc-d58b-11ec-a95f-01aa75ed71a1/language-en) - Unfair business-to-consumer commercial practices like dark patterns and manipulative personalisation...

9. [Belmont Report - Human Research Protection Program](https://irb.wisc.edu/regulatory-information/belmont-report/) - IRBs, Quality, Compliance, and Reliance

10. [Microsoft Word - Nedzhvetskaya EJS Review.docx](https://escholarship.org/content/qt5rr3k1bt/qt5rr3k1bt_noSplash_78819800729a9b08e0ad4109f4e162d4.pdf?t=rszyjr)

11. [The Endowment Effect, Loss Aversion, and Status Quo Bias](https://www.aeaweb.org/articles?id=10.1257%2Fjep.5.1.193) - Anomalies: The Endowment Effect, Loss Aversion, and Status Quo Bias by Daniel Kahneman, Jack L. Knet...

12. [The empirical relationship between nonstandard economic behaviors | PNAS](https://www.pnas.org/doi/10.1073/pnas.1821353116) - We study the joint distribution of 11 behavioral phenomena in a group of 190 laboratory subjects and...

13. [Culture industry - Wikipedia](https://en.wikipedia.org/wiki/Culture_industry) - The Frankfurt School. edit. Members of The ... Adorno and Horkheimer postulated that the culture ind...

14. ['Fortnite' Maker Epic Games Agrees to Pay $520 Million to Settle ...](https://finance.yahoo.com/news/fortnite-maker-epic-games-agrees-150826417.html) - 'Fortnite' Maker Epic Games Agrees to Pay $520 Million to Settle FTC Charges of Kids Privacy Violati...

15. [Fortnite settles child privacy and trickery claims - BBC](https://www.bbc.com/news/business-64030272) - Epic Games pays $520m over claims it violated child privacy laws and tricked players into making pur...

16. [The 6 Principles of Persuasion — 42courses.com](https://www.42courses.com/blog/home/2022/2/21/the-6-principles-of-persuasion) - 1. Reciprocity · 2. Consistency/Commitment · 3. Social proof · 4. Liking · 5. Authority · 6. Scarcit...

17. [Cialdini's 7 principles of persuasion: each one explained](https://www.suebehaviouraldesign.com/en/blog/cialdini-principles-of-persuasion/) - Cialdini's seven principles of persuasion are: reciprocity, commitment and consistency, social proof...

18. [Unlocking Negotiation Power at VC25: Lessons from Chris Voss's ...](https://www.keenindependent.com/news/unlocking-negotiation-power-at-vc25) - Voss's mirroring process involves practical steps that build a positive rapport with your counterpar...

19. [[PDF] Never Split the Difference​ by Chris Voss Summary Cheat-Sheet ...](http://www.famvestor.com/wp-content/uploads/2019/01/NeverSplitTheDifference-Negotiating-Techniques.pdf) - Mirror Process. 1. Use Late Night FM DJ Voice. 2. Start sentences with ​I'm sorry… 3. Mirror. 4. Sil...

20. [[PDF] Chris Voss: Art of Negotiation Questions](https://violin-fiddle-sapp.squarespace.com/s/Chris-Voss-Questions-sz9y.pdf) - What is the “Mirroring” technique in negotiation, and how does it work? 3. How does Chris Voss defin...

21. [Replication of a study from “Loss Aversion, the Endowment Effect ...](https://replications.clearerthinking.org/replication-2022pnas119-34/)

22. [Crystallizing Public Opinion by Edward L. Bernays | Goodreads](https://www.goodreads.com/book/show/1196248.Crystallizing_Public_Opinion) - Bernays was an Austrian-American pioneer in the field of public relations and propaganda, referred t...

23. [Crystallizing Public Opinion - Project Gutenberg](https://www.gutenberg.org/files/61364/61364-h/61364-h.htm) - The book, for instance, emphasized ten years ago that industrial organizations dealing with the publ...

24. [Crystallizing Public Opinion - Wikipedia](https://en.wikipedia.org/wiki/Crystallizing_Public_Opinion) - Crystallizing Public Opinion is a book written by Edward Bernays and published in 1923. It is perhap...

25. [Bernays, Horkheimer, and Adorno - OUCI](https://ouci.dntb.gov.ua/en/works/40OB1837/) - The thought of Edward Bernays can be useful in examining and interrogating today's media, especially...

26. [[PDF] The Frankfurt School and the Problem with Popular Culture](https://digitalcommons.xula.edu/cgi/viewcontent.cgi?article=1105&context=xulanexus) - This article addresses the roles that economic and cultural trends have in the production of culture...

27. [The Culture Industry: Enlightenment as Mass Deception](https://www.marxists.org/reference/archive/adorno/1944/culture-industry.htm) - A chapter from Adorno and Horkheimer's Dialectic of Enlightenment on mass-production of culture.

28. [WWII Propaganda and Comparative Communications | PDF - Scribd](https://www.scribd.com/document/851260921/dead-mens-propaganda-5-world-war-ii-comparative-communications-the-instit-1) - This chapter examines the collaborative efforts of policy scientists, émigré scholars, and military ...

29. [Harold Lasswell's Communication Theory | PDF | Propaganda - Scribd](https://www.scribd.com/document/957129068/Harold-Lasswell) - Lasswell particularly studied the government campaign that was made. to change American public opini...

30. [[PDF] Harold Lasswell's Concept of Propaganda](https://www.ifp.uran.ru/netcat_files/638/740/6c424fc6cbb3716e33fbf6fea4c19fd1) - An examination of Lasswell's subsequent investigations into propaganda uncovers two main stages of h...

31. [Propaganda Technique in the World War - Harold Dwight Lasswell](https://books.google.com/books/about/Propaganda_Technique_in_the_World_War.html?id=vB1WAAAACAAJ) - His doctoral dissertation was published in 1927 as Propaganda Technique in the World War, a major wo...

32. [The Emergence of Communications Study: Psychological Warfare or ...](https://cjc.utppublishing.com/doi/10.22230/cjc.1996v21n4a961) - To be sure, he challenges the “four founders myth” (Paul Lazarsfeld, Kurt Lewin, Harold Lasswell, an...

33. [Declassified Files: Secret CIA MKULTRA Mind-Control Operation](https://brobible.com/culture/article/declassified-files-cia-mkultra-mind-control-operation/) - The Digital National Security Archive of The George Washington University recently published over 1,...

34. [New CIA Documents Expose the Dark Legacy of Mind Control ...](https://slguardian.org/new-cia-documents-expose-the-dark-legacy-of-mind-control-experiments/) - The National Security Archive, in collaboration with ProQuest (part of Clarivate), has unveiled a ne...

35. [PROJECT MK-ULTRA](https://www.cia.gov/readingroom/document/06760269)

36. [PROJECT MKULTRA, THE CIA'S PROGRAM OF RESEARCH IN BEHAVIORAL MODIFICATION -- JOINT HEARING BEFORE THE SELECT COMMITTEE ON INTELLIGENCE AND THE SUBCOMMITTEE ON HEALTH AND SCIENTIFIC RESEARCH OF THE COMMITTEE ON HUMAN RESOURCES](https://www.cia.gov/readingroom/document/00163357)

37. [Part 1, Chapter 1: The Torture Lab - The Shock Doctrine](https://tsd.naomiklein.org/shock-doctrine/resources/part1/chapter1.html) - A summary of CIA research into “special interrogation techniques,” including experiments with LSD, h...

38. [KUBARK Counterintelligence Interrogation Manual: 1963 Overview](https://www.studocu.com/cl/document/universidad-del-bio-bio/cia-documents/kubark-counterintelligence-interrogation/16870530) - Yet they have conducted scienti inquiries into many subjects that arc closely related to interrogati...

39. [[PDF] KUBARK Counterintelligence Interrogation](https://nsarchive2.gwu.edu/NSAEBB/NSAEBB27/docs/doc01.pdf) - closely related to interrogation: the effects oC debility and isolation, the polygraph, reactions to...

40. [[PDF] KUBARK Counterintelligence Interrogation manual - The Black Vault](https://documents.theblackvault.com/documents/terrorism/kubarkinterrogationmanual.pdf) - Yet they have conducted scientific inquiries into many subjects that are closely related to interrog...

41. [[PDF] CIA Kubark 1-60.pdf - The National Security Archive](https://nsarchive2.gwu.edu/NSAEBB/NSAEBB122/CIA%20Kubark%201-60.pdf) - Yet they have conducted scientific inquiries into many subjects that are closely related to interrog...

42. [SUMMARY REPORT. STAR GATE OPERATIONAL TASKING AND EVALUATION](https://www.cia.gov/readingroom/document/cia-rdp96-00791r000200300006-8)

43. [Stargate Project (U.S. Army unit) - Wikipedia](https://en.wikipedia.org/wiki/Stargate_Project_(U.S._Army_unit))

44. [Stargate Project](https://ia802308.us.archive.org/1/items/eml-mmo-attchmnts-rqsr-1-avrnmnts-2-mcgrg-lw-clnc-08232019/Stargate_Project.pdf?rut=a97bb422a28b198f6a99ebfe3efe783a2dcf25b5f0a6254baa182d08a16ead39)

45. [Remote viewing - Wikipedia](https://en.wikipedia.org/wiki/Remote_viewing)

46. [A review of the CIA / AIR Report on the Star Gate Remote Viewing ...](https://rviewer.com/a-review-of-the-cia-air-report-on-the-star-gate-remote-viewing-program/) - Back in 1995 and early 1996 I published* a four-part review of the study released by the American In...

47. [Surveillance, Snowden, and Big Data: Capacities, consequences ...](https://journals.sagepub.com/doi/10.1177/2053951714541861) - Big Data intensifies certain surveillance trends associated with information technology and networks...

48. [NSA slides explain the PRISM data-collection program - Vrijbit](https://www.vrijbit.nl/onze-dossiers/dossier-prism/item/1027-nsa-slides-explain-the-prism-data-collection-program) - The program is court-approved but does not require individual warrants. Instead, it operates under a...

49. [Surveillance Programmes](https://dcssproject.net/category/technology/surveillance-programmes/) - Purpose: XKEYSCORE is an NSA search and analysis system for data collected by other surveillance pro...

50. [[PDF] TWO YEARS AFTER SNOWDEN | Amnesty.nl](https://www.amnesty.nl/content/uploads/2015/06/two_years_after_snowden_final_report_en_a4.pdf?x32866) - The Five Eyes Alliance is a secretive, global surveillance arrangement of States comprised of the Un...

51. [Book Review - The Age of Surveillance Capitalism: The Fight for a ...](https://www.american.edu/sis/centers/security-technology/book-review-the-age-of-surveillance-capitalism.cfm) - Book review of The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier ...

52. [The Age of Surveillance Capitalism: The Fight for a Human ...](https://www.hbs.edu/faculty/Pages/item.aspx?num=56791)

53. [The Age of Surveillance Capitalism Summary – Shoshana Zuboff](https://jamesbachini.com/the-age-of-surveillance-capitalism-summary-shoshana-zuboff/) - Shoshana Zuboff's The Age of Surveillance Capitalism is a landmark work of political economy and soc...

54. [Understanding Influence Operations in Social Media - JSTOR](https://www.jstor.org/stable/27033648) - This article suggests that understanding how influence operations in social media may affect individ...

55. [Information warfare - Wikipedia](https://en.wikipedia.org/wiki/Information_warfare) - Information warfare may involve the collection of tactical information, assurance(s) that one's info...

56. [RAND's Countering Russian Social media Influence](https://information-professionals.org/countering-russian-social-media-influence/) - This report analyzes different approaches and policy options to respond to the specific threat of Ru...

57. [[PDF] COUNTERING MALIGN MESSAGING AND INFLUENCE CAMPAIGNS](https://www.mitre.org/sites/default/files/2025-01/PR-23-2055-Countering-Malign-Messaging-and-Influence-Campaigns-25.pdf) - Creating Infuence: Campaigns may focus on government (including military) infuence or more comprehen...

58. [[PDF] Social Media as Information Operations Force Multiplier - NDU Press](https://ndupress.ndu.edu/Portals/68/Documents/jfq/jfq-94/jfq-94_8-17_Jakubowski.pdf?ver=2019-07-25-162024-817) - Opponents claimed the reforms would make Americans vulnerable to govern- ment disinformation campaig...

59. [Observer's Carole Cadwalladr: Data harvesting scoop was a 'hornet's nest' but working with other news outlets gave us 'strength in numbers'](https://pressgazette.co.uk/publishers/nationals/observers-carole-cadwalladr-data-harvesting-scoop-was-a-hornets-nest-but-working-with-other-news-outlets-gave-us-strength-in-numbers/) - Observer journalist Carole Cadwalladr says she “owes a debt” to the New York Times and Channel 4 New...

60. [Revealed: 50 million Facebook profiles harvested for Cambridge Analytica in major data breach](https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election) - Whistleblower describes how firm linked to former Trump adviser Steve Bannon compiled user data to t...

61. [Carole Cadwalladr: How Did Social Media Manipulate Our Votes And Our Elections?](https://www.npr.org/transcripts/740771021) - After the Brexit vote, journalist Carole Cadwalladr discovered that misleading ads on Facebook had a...

62. [Facebook–Cambridge Analytica data scandal - Wikipedia](https://en.wikipedia.org/wiki/Facebook%E2%80%93Cambridge_Analytica_data_scandal)

63. [Saying the Quiet Part Out Loud: Carole Cadwalladr's Warnings ...](https://www.torchandtinder.org/p/saying-the-quiet-part-out-loud) - When platforms profit from chaos, democracy pays the price. Cadwalladr shows how data, algorithms, a...

64. [[PDF] How Russia's Internet Research Agency Built its Disinformation ...](https://orca.cardiff.ac.uk/id/eprint/122489/1/Political%20Quarterly%20IRA%20Dawson%20&%20Innes.pdf) - Abstract. In this article we analyse features of the information influence operations run by the. St...

65. [[PDF] Russian Social Media Influence](https://www.intelligence.senate.gov/wp-content/uploads/2024/08/sites-default-files-documents-os-thelmus-080118.pdf) - Information operations are a major part of Russia's foreign policy and social media are one importan...

66. [Russia's Playbook for Social Media Disinformation Has Gone Global](https://www.nytimes.com/2019/01/31/technology/twitter-disinformation-united-states-russia.html) - Russia created a playbook for spreading disinformation on social media. Now the rest of the world is...

67. [Influence Operations and Disinformation on Social Media](https://www.cigionline.org/articles/influence-operations-and-disinformation-social-media/) - Today, state actors have applied the same playbook used during the Cold War as part of contemporary ...

68. [Disinformed democracy: The past, present, and future of information ...](https://www.brookings.edu/events/disinformed-democracy-the-past-present-and-future-of-information-warfare/) - On October 2, Foreign Policy at Brookings hosted a virtual conference to examine the past, present, ...

69. [Putin's disinformation war on the West - Brookings Institution](https://www.brookings.edu/articles/putins-disinformation-war-on-the-west/) - An interview with Brookings expert Alina Polyakova on the disinformation campaign waged by the Russi...

70. [“(Dis)information Wars” Brookings Institute Working Paper](https://scholarworks.brandeis.edu/esploro/outputs/workingPaper/Disinformation-Wars-Brookings-Institute-Working-Paper/9924453361601921) - We focus on a specific form of disinformation supply on social media—disinformation wars: the intent...

71. [(Dis)information wars - Brookings Institution](https://www.brookings.edu/articles/disinformation-wars/) - We focus on a specific form of disinformation supply on social media—disinformation wars: the intent...

72. [[PDF] Dark Patterns and Deceptive Design](https://courses.cs.washington.edu/courses/cse340/22sp/slides/wk09/Dark-Patterns-Deceptive-Design.pdf) - Includes Brignull's “Roach Motel” which makes it easy to sign onto a service ... “Sneak into Basket”...

73. [[PDF] Dark Patterns and the EU Digital Services Act: Mapping Autonomy ...](https://hal.science/hal-05301214v2/file/CHI_26__DP_Autonomy_DSA_FINAL%20(1).pdf) - A 2022 EU Commission report [71] found that “97% of the most popular websites and apps used by EU co...

74. [[PDF] dark commercial patterns | oecd](https://www.oecd.org/content/dam/oecd/en/publications/reports/2022/10/dark-commercial-patterns_9f6169cd/44f5e846-en.pdf) - The DSA, EU legislation adopted in 2022 that will place new obligations on online platforms and inte...

75. [Two Epic Cases from the FTC: Spotlight on COPPA, Unfairness ...](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/two-epic-cases-from-the-ftc-spotlight-on-coppa-unfairness-teens-dark-patterns-in-app-purchases-cancellations-and-more) - The FTC has released two companion settlements resolving allegations that Epic Games (maker of the p...

76. [Epic Fined $520 Million Over 'Dark Patterns,' Children's Privacy](https://www.mediapost.com/publications/article/380803/epic-fined-520-million-over-dark-patterns-chil.html?edition=128653) - The privacy complaint, which Epic settled by agreeing to pay $275 million, alleges that the company ...

77. [More Than Child's Play: $520 Million FTC Settlement Signals Risks ...](https://www.millercanfield.com/resources-FTC-Settlement-Signals-Risks-for-Digital-Platforms.html) - This allowed children playing the game to make purchases without parental permission. Then, Fortnite...

78. [Consumer protection: manipulative online practices found on 148 ...](https://ec.europa.eu/commission/presscorner/detail/en/ip_23_418) - The new Digital Services Act will prohibit dark patterns on online platforms. It will complement rul...

79. [https://doi.org/10.1177/0956797617739368](https://hub.hku.hk/bitstream/10722/259116/1/Content.pdf?accept=1)

80. [A New Inaction-Effect Perspective on the Sunk-Cost Fallacy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5904751/) - Escalation of commitment to a failing course of action occurs in the presence of (a) sunk costs, (b)...

81. [Escalating commitment to a failing course of action](https://www.sciencedirect.com/science/article/abs/pii/S0014292121001562)

82. [Microsoft Word - Escalation Bias.doc](https://repository.upenn.edu/server/api/core/bitstreams/0d4a26e2-6425-4166-a456-ec23fcfed188/content)

83. [Montclair State University](https://digitalcommons.montclair.edu/cgi/viewcontent.cgi?article=1042&context=psychology-facpubs)

84. [Fresh Start Effect: The Science Behind New Beginnings](https://behive.consulting/fresh-start-effect-the-science-behind-new-beginnings/) - The idea behind the fresh start effect is that a temporal landmark or special calendar date gives us...

85. [The Fresh Start Effect: Temporal Landmarks Motivate Aspirational ...](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2204126) - The popularity of New Year's resolutions suggests that people are more likely to tackle their goals ...

86. [The Fresh Start Effect: Temporal Landmarks Motivate Aspirational ...](https://pubsonline.informs.org/doi/10.1287/mnsc.2014.1901) - The popularity of New Year's resolutions suggests that people are more likely to tackle their goals ...

87. [Put Your Imperfections behind You: Temporal Landmarks Spur Goal ...](https://pmc.ncbi.nlm.nih.gov/articles/PMC4839284/) - We provide causal evidence that emphasizing a temporal landmark marking the beginning of a new time ...

88. [[PDF] The Fresh Start Effect: Temporal Landmarks Motivate Aspirational ...](https://faculty.wharton.upenn.edu/wp-content/uploads/2014/06/Dai_Fresh_Start_2014_Mgmt_Sci.pdf) - Dai, Milkman, and Riis: Temporal Landmarks Motivate Aspirational Behavior. Management Science, Artic...

89. [The Belmont Report](https://www.washington.edu/research/hsd/guidance/ethical-principles/belmont/) - GUIDANCE Contents

90. [Basic Principles of the Belmont Report](http://www.rss.hku.hk/HREC/BelmontReport.rtf)

91. [[PDF] ETHICAL PRINCIPLES OF THE BELMONT REPORT](https://academics.fresnostate.edu/humansubjects/documents/BELMONTREPORT.pdf)

92. [The Belmont Report - Human Subjects Office - The University of Iowa](https://hso.research.uiowa.edu/about-human-subjects-office/regulations-and-policies/belmont-report) - Ethical Principles and Guidelines for the Protection of Human Subjects in Research The Belmont Repor...

93. [Dark Patterns Uncovered: A Critical Look at Deceptive Design Tactics](https://www.designsystemscollective.com/dark-patterns-uncovered-part-1-a-critical-look-at-deceptive-design-tactics-d4da7f810982) - Dark patterns are design tricks that coerce or mislead users into actions they might not otherwise t...

94. [18 Dark Patterns Examples (and How to Avoid Them) - Eleken](https://www.eleken.co/blog-posts/dark-patterns-examples) - Dark patterns, also known as deceptive patterns, are unethical design strategies used in user interf...

