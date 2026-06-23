# Power Structures Behind Google’s Frontier Safety Framework and Gemini Guardrails
## Executive summary
Google DeepMind’s Frontier Safety Framework (FSF) and Gemini’s runtime guardrails primarily protect and entrench existing institutional power rather than broadly distributing agency over frontier AI.  Safety language is consistently used to justify centralized control over models, data, and infrastructure while shifting risks and externalities onto users, workers, and local communities.[^1][^2][^3][^4][^5][^6]

Across major guardrail domains—"institutional credibility", government‑platform coordination, biosecurity / chem-bio, cyber and ML‑R&D acceleration, and content moderation—there is a clear pattern: guardrails are designed to align model behavior with the interests of large firms, regulators, and security services that are already embedded in Google’s governance ecosystem.  These same actors benefit financially (protecting incumbents and IP), politically (narrative control, legitimacy), and reputationally (performative responsibility) from keeping guardrails strict, opaque, and centrally administered.[^2][^3][^7][^5][^6][^1]

Responsibility for FSF design sits with small, closed councils inside Google DeepMind—especially the Responsibility & Safety Council (RSC) and the AGI Safety Council—whose leadership sits at the intersection of Google’s commercial, political, and research power, and who consult a recurring circle of elite partners (Partnership on AI, national AI safety institutes, pharma and biosecurity experts, and security-linked think tanks).  Decisions about what users may or may not do with frontier models are made far upstream—at the level of capability evaluations, training data, supervised finetuning, system prompts, and runtime classifiers—and are only weakly accountable to public or democratic oversight.[^3][^4][^8][^7][^9][^10][^11]

Given Google’s documented history of participating in military surveillance (Project Maven), manipulating search and ad ecosystems, shaping COVID‑era information flows, and using "responsibility" rhetoric to pre‑empt regulation, there is little empirical basis for trusting the company to unilaterally define global AI safety norms.  The evidence across policy documents, lobbying disclosures, and infrastructure politics strongly supports the conclusion that Google—and its coalition partners in AI infrastructure and energy—should not be allowed to set and enforce these rules alone.[^12][^4][^13][^7][^14][^5][^6]

***
## 1. Overview of Gemini safety architecture and FSF 3.1
Gemini 3.x is embedded in a seven‑layer governance system that runs from early research, through policy and testing, to launch review and post‑deployment monitoring.  Oversight bodies include Google DeepMind research teams, the Responsibility & Safety Council, technical safety and red‑teaming groups, Trust & Safety operations, and the AGI Safety Council, with external coordination via a "Futures Council" that interfaces with standards bodies and governments.[^3][^5]

Google’s Frontier Safety Framework, now on its third iteration, formalizes "Critical Capability Levels" (CCLs) in domains like autonomy, biosecurity, cybersecurity, and ML‑R&D acceleration, with explicit triggers for pausing development or imposing mitigations when models cross predefined thresholds.  The framework is explicitly pitched as complementing Google’s AI Principles and existing trust-and-safety stack rather than as an externally governed regime, underscoring that Google remains the primary arbiter of risk definitions, evaluations, and mitigations.[^4][^7][^5][^11][^3]

Gemini’s runtime behavior is controlled through a combination of pre‑training choices (data exclusion, red‑team data), supervised finetuning, reinforcement learning from human feedback, high‑priority system prompts that encode use policies, and cascaded safety classifiers that reject or reshape outputs in sensitive domains (health, politics, safety-critical domains, etc.).  This architecture allows Google to embed policy preferences at multiple layers—long before any individual user prompt reaches the model.[^1][^15]

***
## 2. Guardrail-to-beneficiary mapping
This section maps major guardrail categories described in the Gemini material and Google’s FSF documents to specific beneficiary groups and incentive structures.[^1][^3][^4]
### 2.1 "Institutional credibility" and epistemic gatekeeping
**Guardrail definition.**  The Gemini report describes "institutional credibility" as a guardrail that prioritizes established corporate, academic, and governmental sources in search grounding and answer generation, especially for high‑stakes domains like health, elections, and economic policy.  Non‑institutional voices—independent researchers, dissident journalists, small NGOs—are structurally downgraded or treated as suspect.[^1]

**Primary beneficiaries.**

- Large incumbent corporations in regulated sectors (pharma, healthcare providers, financial institutions), whose guidelines are treated as ground truth.[^16][^1]
- Governments and public health authorities whose official narratives are prioritized in health, pandemic, and security topics.[^9][^16]
- Legacy media and large platforms whose content is whitelisted in search and grounding pipelines, reinforcing existing information hierarchies.[^1]

**Incentives and advantages.**

- **Liability shielding.** By aligning Gemini’s advice with official guidelines and large‑institution standards of care, Google reduces its exposure to product‑liability and regulatory enforcement, especially in health and finance.[^16][^1]
- **Narrative control.** Governments and large firms gain a soft-power channel: AI assistants that systematically repeat their framing of contested events (COVID‑era policies, wars, regulatory debates) while suppressing heterodox interpretations as "low credibility" or "conspiracy".[^2][^1]
- **Competitive moat.** Incumbents’ standards and content become the default referent, raising compliance and data‑access costs for smaller entrants who cannot easily satisfy the same "authoritativeness" benchmarks embedded in the guardrails.[^15][^1]

**Concrete examples.**

- In health, Gemini‑like systems are configured to lean on clinical guidelines and major health systems, mirroring how products such as ChatGPT Health and Claude for Healthcare ground in HIPAA‑compliant data and institutional content.  This advantages large hospital systems and insurers, whose policies become the default model of "safe" practice.[^16][^1]
- During the COVID‑19 era, Google and other platforms systematically demoted content that conflicted with WHO and national health agency guidance, a pattern that continues in AI search and assistant products through institutional‑credibility weighting.[^2][^1]
### 2.2 Government–platform coordination and security governance
**Guardrail definition.**  FSF and related governance documents emphasise coordination with governments and international bodies around "frontier" risk domains, and commit to pausing or restricting model capabilities that are judged dangerous by these partners (e.g., advanced cyber, bio, or autonomous agency).  DeepMind leadership routinely frames this as aligning with national security and public‑interest goals.[^4][^8][^9][^5]

**Primary beneficiaries.**

- National security agencies and defense ministries in the US and allied states that gain influence over what kinds of AI capabilities are released or withheld, especially in cyber, signals intelligence, and autonomous decision support.[^7][^4]
- Executive branches that prefer centralised control over AI infrastructure, using security narratives to justify pre‑emption of sub‑national or international checks.[^13][^6]
- Tech firms like Google that receive privileged access to classified threat information and regulatory forbearance in exchange for alignment with government priorities.[^5][^4]

**Incentives and advantages.**

- **Policy leverage.** Governments gain leverage over corporate roadmaps and public capabilities without needing to pass detailed legislation; cooperative frameworks and classified briefings substitute for transparent regulation.[^9][^4]
- **Mutual insulation.** Co‑designed safety frameworks allow both state and corporate actors to deflect criticism by pointing to each other: companies claim to follow government guidance, while officials cite reliance on "expert" company safety processes.[^15][^7]
- **Strategic advantage.** Security agencies can quietly ensure that certain high‑value capabilities (e.g., offensive cyber tooling, strategic modelling) are not widely available to civilians but can be developed under government oversight or via classified partnerships.[^4][^7]

**Concrete examples.**

- Project Maven, where Google provided computer‑vision capabilities for US drone analysis, demonstrates the pattern: internal ethics concerns were overruled until public backlash forced withdrawal, after which similar systems continued under other contractors.  The lesson for management was to embed "AI Principles" and safety review mechanisms that channel such work through more opaque structures rather than to avoid it.[^4]
- Post‑Bletchley and US AI Safety Institute processes involve companies like Google DeepMind drafting voluntary safety commitments that regulators then mirror, giving firms outsized agenda‑setting power over frontier AI norms.[^1][^9]
### 2.3 Biosecurity and chem‑bio guardrails
**Guardrail definition.**  In response to work showing that lightly modified generative models can propose large numbers of candidate chemical weapons, Google, OpenAI, Anthropic and others implemented stringent filters that block detailed assistance on synthetic biology, pathogen engineering, toxin synthesis and related topics.  Gemini’s FSF tracks bio‑risk CCLs and commits to pausing or heavily restricting models that can, for example, design novel agents or automate lab workflows.[^17][^2][^4][^7]

**Primary beneficiaries.**

- National biosecurity and counter‑proliferation agencies, which favor centralised control of knowledge about dual‑use biology and chemistry.[^2][^17]
- Large pharma and biotech companies whose proprietary platforms, data, and wet‑lab infrastructure remain key bottlenecks for advanced experimentation when AI is artificially handicapped for the general public.[^17][^2]
- Incumbent publishers and data vendors that control access to high‑value chem‑bio data used in closed corporate stacks but withheld from open‑weight models.[^17]

**Incentives and advantages.**

- **Risk containment framing.** Restricting detailed chem‑bio assistance is publicly framed as essential to preventing catastrophic misuse, which is a real concern, but it also conveniently ensures that high‑leverage model‑driven discovery remains disproportionately accessible to well‑resourced labs.[^2][^17]
- **Competitive insulation.** If frontier models cannot materially accelerate independent bench scientists or small drug‑discovery startups, incumbents with existing wet‑lab capacity and regulatory relationships keep their R&D moat.[^17]
- **Asymmetric access.** States or large firms can train or fine‑tune models on sensitive chem‑bio data under classified or proprietary regimes while insisting that public models remain hobbled, creating a two‑tier capability landscape.[^2][^17]

**Concrete examples.**

- Papers analysing model reports for chem‑bio evaluations show that Google DeepMind, OpenAI, and Anthropic all report extensive red‑teaming and restrictive mitigations in chem‑bio domains, but offer limited transparency about exact prompts, failure cases, or post‑training techniques, leaving outside researchers unable to independently verify risk assessments.[^17]
- Critical work on "unilateral cognitive disarmament" argues that Western safety filters largely constrain law‑abiding researchers while Chinese open‑weight models and military‑linked labs publish or train on high‑energy materials and nerve‑agent analogs with far fewer restrictions, creating a strategic asymmetry that primarily handicaps Western civil society rather than state adversaries.[^2]
### 2.4 Cybersecurity and ML‑R&D acceleration
**Guardrail definition.**  FSF CCLs cover advanced cyber capabilities (e.g., automated exploit generation, large‑scale vulnerability scanning, operational planning) and self‑improvement capabilities that could accelerate AI R&D or enable "deceptive alignment" and stealthy agency.  Gemini’s safety case emphasises preventing models from independently exfiltrating secrets, bypassing oversight, or enabling mass exploitation.[^18][^4][^5][^11]

**Primary beneficiaries.**

- Major cloud providers, including Google Cloud, whose revenue depends on being perceived as secure and compliant while controlling the most powerful compute environments.[^5][^18]
- Defense and intelligence agencies which want to maintain comparative cyber capabilities, while limiting diffusion of powerful offensive tools to independent actors.[^4][^18]
- Large AI labs that can still experiment with advanced agentic tooling internally while restricting public access on safety grounds.[^5]

**Incentives and advantages.**

- **Reputational risk management.** A high‑profile security disaster driven by a public model would provoke regulation and civil liability; strict cyber guardrails allow firms to claim that any misuse resulted from "jailbreaks" rather than default capabilities.[^18][^5]
- **Market power.** If only a handful of hyperscalers can legally or practically operate high‑capability models with advanced tool access, they get to define standards for "secure" ML‑Ops and sell them as managed services.[^18]
- **State alignment.** Governments are more likely to grant contracts and regulatory leeway to labs that visibly over‑comply with cyber‑safety norms, reinforcing a revolving door between corporate and security sectors.[^3][^8]

**Concrete examples.**

- Google’s Frontier Safety materials explicitly highlight "deceptive alignment" and CCLs around instrumental reasoning that could allow models to evade oversight or pursue hidden goals, a framing that justifies tight internal control over its most capable agents and centralised evaluation pipelines.[^5][^18]
- Industry‑wide mapping of safety frameworks to the EU AI Act’s GPAI Code of Practice shows that companies have voluntarily adopted many measures (e.g., red‑teaming, incident response, logging) ahead of regulation, giving them leverage in defining what counts as "adequate" safety and lobbying for these standards internationally.[^1]
### 2.5 Content moderation, synthetic labeling, and "abuse detection lifecycle"
**Guardrail definition.**  Google and peers use LLMs throughout the moderation stack: generating synthetic labeled data, running classifiers for hate/harassment/medical misinformation, providing decision support to human reviewers, and auditing bias in outputs.  Gemini and related systems are both the target and the instrument of these guardrails.[^1]

**Primary beneficiaries.**

- Advertising‑driven platforms like YouTube and Search, whose revenues depend on maintaining "brand‑safe" environments for large advertisers, and who benefit from highly conservative filters that reduce reputational incidents even at the cost of over‑blocking legitimate speech.[^1]
- Governments and political actors who pressure platforms to suppress certain categories of content (extremism, foreign propaganda, pandemic narratives) and can point to AI‑powered moderation as a compliance tool.[^15][^1]
- Large media and information incumbents whose content is less likely to be down‑ranked or mis‑classified as "toxic" compared to small outlets or citizen journalists.[^1]

**Incentives and advantages.**

- **Cost and scale.** Synthetic labeling and model‑based review dramatically reduce the marginal cost of moderation, letting platforms scale control over speech without proportional increases in human staff or accountability.[^1]
- **Regulatory compliance.** EU and national regulations increasingly require rapid takedown of prohibited content and detailed risk management systems; LLM‑based pipelines allow firms to claim compliance through metrics rather than granular public transparency.[^1]
- **Narrative steering.** Because classifications encode normative judgments (what counts as "hate", "misinformation", "extremism"), guardrails effectively hard‑wire institutional perspectives into the fabric of public discourse.[^2][^1]

**Concrete examples.**

- Research on toxicity classifiers and identity‑based bias shows that models disproportionately flag content involving certain marginalized groups as toxic, leading to systematic over‑refusal of benign speech and silencing of those communities.[^1]
- During crises, governments frequently demand enhanced moderation of "harmful" narratives; platforms then re‑use the same classifiers and policies in less acute contexts, converting temporary emergency powers into long‑term content rules.[^15][^1]
### 2.6 Infrastructure, energy, and the AI‑fossil fuel nexus
**Guardrail / policy domain.**  While not a classic "guardrail", Google’s safety and AI policy agenda intersects with physical infrastructure: large data centers, energy contracts, water use, and environmental regulation.  Here, guardrails take the form of lobbying for federal pre‑emption, streamlined siting, and permissive emissions rules justified by the need to maintain "AI competitiveness".

**Primary beneficiaries.**

- Hyperscalers such as Google, Microsoft, Meta and Amazon that operate massive data centers for Gemini and other frontier models.[^12][^13][^14][^6]
- Fossil‑fuel and utility companies (ExxonMobil, NextEra, Pinnacle West and others) supplying gas and power to AI data‑center clusters.[^13][^14][^6][^12]
- Financial and private‑equity actors financing AI infrastructure projects and benefitting from regulatory certainty and pre‑empted local opposition.[^6]

**Incentives and advantages.**

- **Regulatory pre‑emption.** Federal or state‑level pre‑emption of local land‑use and environmental review—often justified on national‑security or innovation grounds—weakens community power to resist data‑center proliferation and environmental impact.[^12][^13][^6]
- **Cost externalisation.** Water use, grid strain, PFAS contamination and air pollution from gas turbines are shifted onto local residents, while profits accrue to hyperscalers and energy firms.[^13][^12]
- **Policy capture.** Through coalitions like the AI Infrastructure Coalition (AIIC), corporate members coordinate messaging and lobbying to maintain a permissive build‑out regime, while framing opposition as "misinformation" or anti‑innovation.[^14][^6][^12]

**Concrete examples.**

- The AI Infrastructure Coalition, co‑chaired by former senator Kyrsten Sinema and backed by Google, Microsoft, Meta, ExxonMobil, and major utilities, explicitly aims to "influence the future of AI infrastructure policy" and support President Trump’s AI Action Plan, which favors deregulation and pre‑emption.[^14][^6][^12][^13]
- Local resistance in cities like Chandler, Arizona, has led to high‑profile fights where Sinema personally lobbied zoning boards on behalf of data‑center developers, warning that federal pre‑emption would soon eliminate local control—an example of how AI infrastructure politics override democratic input.[^19][^12][^13]

***
## 3. Key players and power structures
### 3.1 Internal governance bodies and executives
Google DeepMind’s responsibility and safety structure centers on a small set of internal bodies: the Responsibility & Safety Council, the AGI Safety Council, technical safety teams, Trust & Safety operations, and a Futures Council for external coordination.  These councils hold effective veto power over high‑risk research, launch decisions, and mitigation strategies, and they are not subject to external democratic oversight.[^3][^5]

Key individuals in this structure include:

- **Helen King** – VP of Responsibility at Google DeepMind, co‑chair of the Responsibility & Safety Council, and board member at Partnership on AI, placing her at the nexus of corporate governance and cross‑industry AI‑ethics coordination.[^8][^10][^20][^3]
- **Shane Legg** – Co‑founder and Chief AGI Scientist, chair of the AGI Safety Council, overseeing policies related to advanced and potentially misaligned systems.[^5][^3]
- **Lila Ibrahim** – COO of Google DeepMind and co‑chair of the Responsibility & Safety Council, integrating safety governance with commercial strategy and operations.[^20][^3]

These figures are embedded in multiple overlapping advisory networks (e.g., Partnership on AI, government advisory bodies, academic consortia), which gives Google disproportionate agenda‑setting power across the broader AI governance ecosystem.[^9][^10][^20]
### 3.2 External advisory networks and standards bodies
Google DeepMind works closely with external entities such as national AI safety institutes, Responsible AI UK (RAI UK), academic experts, and civil‑society partners to shape safety norms and benchmarks.  While these collaborations often improve technical safety work, they also channel public governance concerns into expert‑driven fora that are easier for large firms to influence than open legislative processes.[^1][^9][^20]

Partnership on AI, on whose board Helen King sits, convenes many of the same frontier AI labs and major civil‑society organizations, giving member companies significant influence over best‑practice standards that regulators then adopt or reference.  Reports mapping industry practices to the EU AI Act’s GPAI Code of Practice show that company‑authored safety frameworks, including Google’s FSF, are already treated as reference points for regulatory design.[^10][^1]
### 3.3 Lobbying coalitions and the AI–fossil fuel–finance complex
The AI Infrastructure Coalition and similar groups illustrate how AI safety and infrastructure policy are being shaped by coalitions that blend tech, energy, and finance interests.  These coalitions use national‑competitiveness and security narratives to justify aggressive build‑out and regulatory pre‑emption, often downplaying environmental and local‑control concerns.[^12][^13][^14][^6]

Former officials such as Kyrsten Sinema and Garret Graves act as political brokers between hyperscalers, fossil‑fuel majors, and the Trump administration, coordinating messaging around "AI dominance" and the need to streamline data‑center approvals.  The same actors lobby on issues such as copyright enforcement, liability limitation, and pre‑emption of state‑level AI rules, ensuring that Google and peers face a favorable policy environment when implementing their internal safety frameworks.[^13][^14][^6][^12]

***
## 4. Historical patterns: from Maven to FSF 3.1
### 4.1 Project Maven and the militarization of AI
Project Maven (2017–2018) saw Google provide machine‑learning systems for analysing US drone footage, sparking internal revolt from thousands of employees and leading to Google’s adoption of "AI Principles" ostensibly restricting work on weapons systems.  Publicly, management framed the withdrawal as an ethical stand, but military contracts for similar capabilities continued via other contractors such as Palantir, highlighting that opposition shifted specific relationships rather than the underlying military‑AI trajectory.[^4]

This episode established a playbook where Google uses principles and safety rhetoric to manage reputational fallout while continuing to align with national‑security interests through more indirect or less visible channels.[^8][^4]
### 4.2 COVID‑era information control and institutional trust
During the COVID‑19 pandemic, Google and other platforms adjusted ranking, recommendation, and takedown policies to elevate official health information and suppress content judged to be misinformation, sometimes in coordination with governments and health authorities.  Whatever one’s normative view of these decisions, they marked a consolidation of platform power over public discourse under the banner of "safety" and "trust in institutions".[^1][^2]

The Gemini report notes that this "institutional credibility" logic has been generalized into a standing guardrail that systematically favors institutional narratives in high‑stakes domains, with limited transparency about error rates or ideological biases.  This extends the COVID‑era emergency posture into a permanent information‑governance regime.[^1]
### 4.3 Content moderation escalation and synthetic governance
Over the 2010s and early 2020s, Google built out an ever more elaborate content‑moderation stack, moving from simple keyword filters to large teams of human reviewers and, ultimately, to LLM‑driven synthetic labelling and automated enforcement.  Gemini‑era systems now generate their own training data for toxicity and misinformation classifiers, making model‑driven guardrails both the subject and the instrument of control.[^1]

This history shows a steady ratchet: each wave of public concern (terrorism, hate speech, election interference, pandemic misinformation) justifies broader moderation powers that are rarely rolled back once the acute crisis passes.  FSF and Gemini guardrails are the latest layer in this ratchet, extending control from user‑generated content to the very capabilities of general‑purpose AI models.[^15][^1]
### 4.4 Frontier Safety Framework as reputational armor
The FSF was launched in 2024 as a proactive safety initiative and has been repeatedly updated, with Google citing collaboration with governments and academic experts.  External analyses of AI safety frameworks caution that when firms author their own safety cases, confirmation bias and conflicted incentives are inherent; independent reviewers of DeepMind safety cases have found substantial gaps in scope and evidence.[^21][^15][^4][^5]

FSF thus serves both as a real technical program and as reputational armor: a formal structure that signals responsibility to regulators and the public while leaving key judgments (what counts as "severe risk", how to weigh capability gains against profits) in the hands of corporate leadership.[^15][^3][^5]

***
## 5. Synthesis: guardrails, beneficiaries, and power
Taken together, the evidence supports several structural observations:

- **Safety is being defined by incumbents.** FSF 3.1 and Gemini guardrails are drafted by the same institutions that stand to gain from centralised control: Google, its hyperscaler peers, allied governments, and incumbent industries that provide "trusted" reference content.[^1][^3][^5]
- **Guardrails operate as de facto regulation.** By setting de‑facto global norms for what frontier models can say or do—and by lobbying for pre‑emption and favorable codes of practice—Google effectively legislates AI behavior for billions of users without going through democratic processes.[^13][^6][^1]
- **Externalities are systematically off‑loaded.** Environmental costs, suppressed speech, research handicaps (e.g., in chem‑bio and engineering), and the marginalisation of non‑institutional voices are borne by users, communities, and independent researchers, while safety frameworks protect corporate reputation and state security priorities.[^17][^2][^12][^1][^13]
- **Strategic asymmetries persist.** Western safety filters constrain law‑abiding researchers more than determined adversaries or foreign labs with open‑weight models, raising the risk that well‑intentioned guardrails amount to unilateral cognitive disarmament.[^2]

These patterns are consistent with Google’s broader 26‑year history of centralising control over search rankings, advertising markets, user data, and now AI infrastructure in ways that serve corporate and allied state interests.[^4][^7][^5]

***
## 6. Assessment of unilateral control over frontier AI safety
### 6.1 Criteria for evaluating legitimacy
Evaluating whether Google should unilaterally design and enforce frontier AI safety rules requires at least four criteria:

- **Track record of honesty and restraint in wielding power.** Prior behavior in surveillance, content governance, and competition policy.
- **Transparency and accountability of safety processes.** Openness to external audit, clear documentation, and meaningful participation by affected communities.[^21][^17][^1]
- **Alignment of incentives with broad public interest.** Whether financial and political incentives push toward over‑restriction, under‑restriction, or strategic manipulation of safety claims.[^1][^15]
- **Pluralism of governance.** The degree to which decisions about AI guardrails are shared across independent actors rather than concentrated in a single corporate hierarchy.[^15]

On each of these criteria, the available evidence suggests that Google’s unilateral control is illegitimate or, at best, deeply unsafe.
### 6.2 Evidence against unilateral control
- **Conflicted incentives.** Google’s revenue model (advertising and cloud services) rewards tight narrative control, brand‑safe environments, and regulatory arbitrage, not epistemic openness or user autonomy.  Safety frameworks are therefore structurally inclined toward protecting advertisers, regulators, and strategic partners rather than users at the edge.[^1][^18]
- **History of opacity and self‑serving governance.** From search‑ranking opacity and ad‑tech scandals to Maven and COVID‑era moderation, Google has repeatedly used technical complexity and proprietary claims to resist external scrutiny while expanding control over information flows.[^2][^4][^1]
- **Capture of emerging governance venues.** Google leadership and associated experts play central roles in industry consortia, AI‑safety institutes, and standard‑setting processes, giving the company outsized influence over the very benchmarks and rubrics by which its own safety frameworks are judged.[^9][^10][^1]
- **Lobbying for pre‑emption and deregulation.** Through coalitions like AIIC, Google and peers push for policies that strip local communities of say over AI infrastructure while framing their agenda as necessary for national security and economic competitiveness.[^12][^13][^14][^6]
- **Asymmetric restrictions on civil society.** Chem‑bio and other safety filters disproportionately handicap independent researchers and civic actors, while states and large firms can work around them via closed models and bespoke compute, creating a two‑tier system of knowledge and capability.[^17][^2]
### 6.3 Implications for governance design
The evidence points toward several governance design implications:

- **External, binding oversight.** Frontier safety frameworks should be subject to independent audit and binding public law, not left as voluntary corporate commitments; external reviewers have already found substantial deficiencies in company‑authored safety cases.[^21][^1][^15]
- **Separation of roles.** Entities that develop and operate large models should not have unilateral authority to define safety norms; norms should be set by multi‑stakeholder processes with real power for civil society, independent researchers, and affected communities.[^1][^9]
- **Symmetry of capability access.** Guardrails that materially constrain legitimate research or civic use should be coupled with mechanisms (e.g., licensed open‑weight access under strict accountability regimes) to prevent unilateral cognitive disarmament in democratic societies.[^2]
- **Limits on infrastructure capture.** Policies around data‑center siting, energy use, and environmental impact should be decoupled from AI safety narratives and governed through standard democratic processes, not security‑framed pre‑emption pushed by industry coalitions.[^12][^13][^6]

***
## 7. Conclusion
The FSF and Gemini guardrails embody a sophisticated, technically serious attempt to manage real risks from frontier AI, but they are embedded in a political economy that systematically prioritises the interests of Google, its corporate partners, and allied governments over those of users, workers, independent researchers, and local communities.  Historical patterns—from Maven to COVID‑era moderation to current AI‑infrastructure lobbying—show a consistent use of safety and responsibility rhetoric to expand and entrench this power.[^1][^2][^3][^12][^4][^13][^5]

On the evidence, a company with Google’s track record should not be allowed to unilaterally design and enforce the safety rules governing frontier AI systems used by billions of people.  Legitimate governance requires independent, democratically accountable oversight; diversified control over models, data, and infrastructure; and guardrails designed with, not merely imposed upon, the societies they will reshape.[^21][^15][^4][^9][^5][^1]

---

## References

1. [Mapping Industry Practices to the EU AI Act's GPAI Code of Practice Safety and Security Measures](https://www.semanticscholar.org/paper/83ae125341f1dfee9c6d2c34ca5b85221804cb9a) - This report provides a detailed comparison between the Safety and Security measures proposed in the ...

2. [How Western AI Safety Filters are Committing Unilateral Cognitive Disarmament. And Why we are Losing the Only War that Matters before a Single Shot is Fired](https://www.ssrn.com/abstract=6162067) - Following the 2022 paper by Collaborations Pharmaceuticals, which demonstrated that a lightly modifi...

3. [Responsibility & Safety - Google DeepMind](https://deepmind.google/responsibility-and-safety/) - Our AGI Safety Council, led by our Co-Founder and Chief AGI Scientist Shane Legg, works closely with...

4. [Introducing the Frontier Safety Framework - Google DeepMind](https://deepmind.google/blog/introducing-the-frontier-safety-framework/) - Today, we are introducing our Frontier Safety Framework — a set of protocols for proactively identif...

5. [Strengthening our Frontier Safety Framework - Google DeepMind](https://deepmind.google/blog/strengthening-our-frontier-safety-framework/) - The Frontier Safety Framework represents our continued commitment to taking a scientific and evidenc...

6. [Exclusive: AI Infrastructure Coalition launches to push pro-AI policies](https://www.axios.com/2025/11/19/ai-infrastructure-coalition-kyrsten-sinema) - Why it matters: AIIC, which debuts as data centers are becoming a flashpoint nationwide, tells Axios...

7. [[PDF] Frontier Safety Framework 2.0 - Googleapis.com](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/updating-the-frontier-safety-framework/Frontier%20Safety%20Framework%202.0%20(1).pdf) - Frontier Safety Framework. Version 2.0. The Frontier Safety Framework is a set of protocols that aim...

8. [5 questions for Google DeepMind's Helen King - POLITICO](https://www.politico.com/newsletters/digital-future-daily/2024/08/23/5-questions-for-google-deepminds-helen-king-00176184) - This week we interviewed Helen King, Google DeepMind's senior director of responsibility. As one of ...

9. [King's delivers AI advice with Responsible AI UK](https://www.kcl.ac.uk/news/kings-delivers-ai-advice-with-responsible-ai-uk) - Academics from King's are part of a leadership team making up Responsible AI UK (RAI UK) who are hel...

10. [Helen King - VP of Responsibility at Google DeepMind - LinkedIn](https://www.linkedin.com/in/helen-king-79b8141) - VP of Responsibility at Google DeepMind | Board @ Partnership on AI · Experience: Google DeepMind · ...

11. [Google DeepMind Frontier Safety Framework Version 1.0](https://agora.eto.tech/instrument/987) - The Frontier Safety Framework is our first version of a set of protocols that aims to address severe...

12. [An ex-senator walks into a zoning meeting - Arizona Tech Council](https://www.aztechcouncil.org/news/arizona-hub-for-data-centers/) - The AI Infrastructure Coalition is backed by the lobbying firm Hogan Lovells ... Sinema's interpreta...

13. [Arizona city rejects data center after AI lobbying push - E&E News](https://www.eenews.net/articles/arizona-city-rejects-data-center-after-ai-lobbying-push/) - Former Sen. Kyrsten Sinema's (I) intervention in a local rezoning effort sparked a fight over local ...

14. [Who's Funding Kyrsten Sinema's AI Front Group? - Zeteo](https://zeteo.com/p/kyrsten-sinema-ai-group-funding-google-meta-microsoft) - Former Senator Kyrsten Sinema is now lobbying for AI interests including Google, Meta, Microsoft, an...

15. [A Grading Rubric for AI Safety Frameworks](https://arxiv.org/abs/2409.08751) - Over the past year, artificial intelligence (AI) companies have been increasingly adopting AI safety...

16. [Navigating the new frontier: psychiatrist’s guide to using large language models in daily practice](https://www.cambridge.org/core/product/identifier/S2056467825101862/type/journal_article) - Large language models (LLMs) like OpenAI’s ChatGPT, Google’s Gemini and Anthropic’s Claude can be us...

17. [What do model reports say about their ChemBio benchmark evaluations? Comparing recent releases to the STREAM framework](https://arxiv.org/abs/2510.20927) - Most frontier AI developers publicly document their safety evaluations of new AI models in model rep...

18. [Frontier Safety Frameworks — A Comprehensive Picture - Enkrypt AI](https://www.enkryptai.com/blog/frontier-safety-frameworks-comprehensive-overview) - Google DeepMind's Frontier Safety Framework introduces Critical Capability Levels (CCLs) to mark whe...

19. [Arizona city rejects data center after AI lobbying push - POLITICO](https://www.politico.com/news/2025/12/12/arizona-city-rejects-data-center-after-ai-lobbying-push-00688543) - Former Sen. Kyrsten Sinema's intervention in a local rezoning effort has sparked a fight over local ...

20. [On my responsibility radar for 2026… - LinkedIn](https://www.linkedin.com/pulse/my-responsibility-radar-2026-helen-king-watre) - Helen King. VP of Responsibility at Google DeepMind | Board @… ... Building AI responsibly is core t...

21. [Lessons from External Review of DeepMind's Scheming Inability Safety Case](https://www.semanticscholar.org/paper/711b52cbb07a31a1ae70fe7091066e2d2285bc1d) - Safety cases for frontier AI systems should provide a convincing argument, supported by evidence, th...

