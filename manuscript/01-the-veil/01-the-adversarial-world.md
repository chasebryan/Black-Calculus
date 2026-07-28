# Chapter 1 — The Adversarial World

*Book I: The Veil*

*Draft status: v0.1 — canonical working draft*

> Ignorance leaves a gap. An adversary tries to shape the answer placed inside it.

## Governing proposition

**[DOCTRINE]** National-security knowledge is formed inside a contest. The object being studied may conceal itself, imitate another object, expose selected truths, manufacture corroboration, or alter its behavior in response to the observer. Evidence must therefore be judged not only by what it appears to show, but by the process that caused it to become observable.

This proposition does not command universal suspicion. It imposes a narrower and more difficult obligation: whenever another actor could benefit from a particular judgment and could plausibly influence the process that generates its evidence, the possibility of influence belongs inside the model by which the judgment is reached. The analyst must ask not only *What does this evidence mean?* but also *Why does this evidence exist in this form, through this channel, at this time, before this observer?*

That second question marks the boundary between ordinary uncertainty and the adversarial world.

## I. The unknown is not neutral

Every intelligence problem contains an absence. If the relevant capability, intention, identity, sequence, and consequence were already known, there would be little left to analyze. Judgment begins where observation ends.

There are two analytically distinct mechanisms—often mixed in practice—by which observation becomes incomplete.

In one, the world is merely difficult. A storm obscures the sea. A component fails intermittently. A population is too large to measure directly. A signal falls below the sensitivity of an instrument. The uncertainty may be severe, and the consequences of error may be grave, but the storm does not study the forecast. The defective component does not discover the diagnostic threshold and fail on the safer side of it. Nature may hide the answer, but it does not usually arrange the hiding around the observer's method of search.

In the other, another will is present.

An adversary can learn what is collected, which indicators receive attention, which signatures trigger escalation, how long verification takes, and what an institution already expects to be true. It can then allocate concealment and disclosure around those habits. It can suppress one emission, amplify another, release a genuine document at a chosen moment, allow a weak channel to be penetrated, or present several reports that appear independent but descend from one planted origin. It can aim not at total invisibility, but at a particular decision.

**[INFERENCE]** The central difference is therefore causal. Under passive uncertainty, error follows an indifferent mechanism. Under adversarial uncertainty, error may follow value: the opponent prefers some of the observer's possible decisions to others and acts upon that preference.

This changes the meaning of evidence. An unexplained movement may be a movement, a decoy, a rehearsal, a provocation, or a real action made conspicuous so that attention is pulled elsewhere. Silence may indicate absence, discipline, technical failure, destruction, or deliberate quiet. Even accurate information may be used deceptively if it is delayed, stripped of context, or selected to support an inference broader than the truth it contains.

The adversarial world is not one in which everything is false. It is one in which some observations exist because a decision-maker is expected to see them.

That condition defeats a comforting picture of intelligence as the accumulation of facts. Facts do not arrive in an empty room. They enter institutions through collection systems, source relationships, technical filters, classification rules, reporting formats, analytic categories, deadlines, and chains of authority. Each stage selects. Each stage can fail. Several can be modeled by an opponent.

Richards J. Heuer, Jr. described intelligence judgment as the movement beyond incomplete, ambiguous, and often contradictory information. He also emphasized that analysts cannot approach evidence without mental models: prior knowledge supplies the categories by which information becomes intelligible at all.[^1] The lesson is sometimes reduced to a warning about bias. **[INFERENCE]** Its deeper consequence is strategic. If a model shapes what an institution notices, then an adversary that understands the model gains a map of what to display.

Expertise remains indispensable. Without accumulated structure, the analyst sees fragments rather than patterns. Yet the same structure that makes recognition possible can make recognition predictable. Heuer compared the experienced analyst with the chess master, then identified the crucial difference: chess preserves its permissible moves and rules, while the political and strategic environment can change underneath the analyst's learned schema.[^2] The comparison can be taken one step further. In intelligence, the opposing player may also study the schema.

The first philosophical error of national security is therefore to confuse an unknown world with a neutral one.

## II. Evidence has a history

An observation is never only an observation. It has a history.

Consider a simplified chain:

\[
\text{state}
\rightarrow
\text{emission}
\rightarrow
\text{collection}
\rightarrow
\text{report}
\rightarrow
\text{analysis}
\rightarrow
\text{decision}.
\]

The world contains some relevant state: a force is prepared or unprepared; a key is controlled or compromised; an organization intends attack or restraint. That state produces emissions—movement, speech, heat, transactions, radio traffic, absences, administrative traces. A collection system samples a small portion of those emissions. A human or machine converts the sample into a report. Analysts join reports to assumptions and prior models. An authority receives the resulting judgment and decides.

At every arrow, information is transformed.

Satellite observation is bounded by sensor characteristics, viewing geometry, coverage, dwell or revisit, and time; even apparently continuous coverage is selective. An intercepted message is evidence of what was transmitted on a channel, not immediate proof that its content is sincere. A human source reports from finite and potentially controlled access, with the account filtered by memory and potentially shaped by motive, fear, or handler expectations. A database search returns what was entered, retained, indexed, and made queryable. An official document proves at minimum that an institution produced an official document. It does not make every assertion inside the document true.

The current U.S. Intelligence Community analytic standards formalize part of this discipline. ICD 203 requires analysts to distinguish underlying intelligence information from their assumptions and judgments; to describe source quality, access, validation, bias, currency, and possible denial or deception; and to explain the basis and consequences of uncertainty.[^3] These are professional rules rather than laws of nature. Compliance cannot guarantee correctness. Their importance lies in the structure they reveal: evidence is inseparable from provenance, method, uncertainty, and inference.

**[DOCTRINE]** A material claim should therefore carry two pedigrees:

1. an **evidentiary pedigree**, describing where the information came from and how it was preserved; and
2. an **inferential pedigree**, describing the assumptions and reasoning by which the information supports the conclusion.

Either pedigree can fail while the other remains intact. A source may be authentic and the inference invalid. An inference may be logically valid and its premise fabricated. Several reports may agree because they are independent observations, or because they copied one another, depended on the same compromised source, or were designed to converge.

**[DOCTRINE]** Corroboration is not a count. Five channels do not provide five units of confidence if all five inherit one origin. Independence is a causal property, not a visual property of the finished reports.

**[DOCTRINE]** The same principle applies to missing evidence. Absence becomes informative only relative to an expectation about what should have been observable. A missing transmission means something different if the transmitter normally operates continuously, if collection coverage was intact, and if the target did not know it was being watched. Without those conditions, the silence may reveal more about the collection system than about the target.

The proper object of analysis is thus larger than the reported content. It includes the mechanism that produced the content, the mechanism that selected it for attention, and the mechanisms by which an adversary might have influenced either.

## III. A formal distinction

The distinction can be stated without assuming that war, politics, or judgment can be reduced to equations. The purpose of the formalism is narrower: to expose where a passive model silently assumes away an opponent.

Let:

- \(\theta \in \Theta\) denote the relevant state of the world;
- \(c\) denote the defender's collection system;
- \(y \in Y\) denote the resulting evidence record, including content, provenance, timing, metadata, and meaningful absences;
- \(d \in D\) denote a consequential decision;
- \(\delta:Y\rightarrow D\) denote the defender's decision rule;
- \(\ell_D(d,\theta)\) denote the loss the defender suffers from decision \(d\) in state \(\theta\); and
- \(a\in A\) denote a feasible adversarial intervention.

Under passive uncertainty, the evidence is generated through a fixed channel:

\[
Y\sim P_0(\,\cdot\mid\theta,c\,).
\]

The channel may be noisy, incomplete, or biased by the design of collection. It may still produce terrible decisions. But its errors are not allocated in response to the decision rule. The defender estimates the state from \(y\) and selects \(d=\delta(y)\).

Under adversarial uncertainty, each feasible intervention induces a different evidence channel:

\[
Y\sim P_a(\,\cdot\mid\theta,c\,).
\]

The adversary selects among those interventions with some model of the defender. Let \(\widehat{\delta}\) be its estimate of how the defender converts evidence into action, and let \(\pi_A\) represent its belief about the state. The estimate need not be exact. Doctrine, repeated behavior, public thresholds, bureaucratic schedules, technical standards, and prior crises may reveal enough of the rule to make exploitation possible.

If the adversary receives utility \(U_A\) from the defender's decision and pays cost \(C(a)\) for the intervention, its problem can be represented as:

\[
a^*(c,\widehat{\delta})
\in
\arg\max_{a\in A}
\mathbb{E}_{\substack{\theta\sim\pi_A\\Y\sim P_a(\cdot\mid\theta,c)}}
\left[
U_A\!\left(\theta,\widehat{\delta}(Y),a\right)-C(a)
\right].
\]

For each actual defender rule \(\delta\), let \(\widehat{\delta}(\delta)\) denote the adversary's estimate of that rule. For every measurable evidence event \(B\subseteq Y\), the resulting strategic channel is

\[
\overline{P}_{\delta}(B\mid\theta,c)
:=
P_{a^*(c,\widehat{\delta}(\delta))}(B\mid\theta,c).
\]

The induced channel is no longer merely a property of the world and the sensor. It contains a strategic response:

\[
\underbrace{P_0(Y\mid\theta,c)}_{\text{passive uncertainty}}
\quad\longrightarrow\quad
\underbrace{\overline{P}_{\delta}(Y\mid\theta,c)}_{\text{adversarial uncertainty}}.
\]

Through the adversary's model of it, the defender's policy can become one of the causes of the evidence that will later be used to justify that policy. This is the **Reflexive Evidence Game**.

The term *reflexive* matters. The target is not merely observed; it can reason about being observed. The observer is not merely interpreting a signal; it may be interpreting a signal selected for that interpretation. Once both parties model each other, evidence becomes an action inside the contest.

### Endogenous evidence

Evidence is **strategically endogenous** when its probability changes because an opponent changes strategy in response to the defender's expected rule. More formally, holding the state and collection system fixed, if there exist two decision rules \(\delta_1\) and \(\delta_2\), a state \(\theta\), and an evidence event \(B\subseteq Y\) such that

\[
\overline{P}_{\delta_1}(B\mid\theta,c)
\neq
\overline{P}_{\delta_2}(B\mid\theta,c),
\]

and that difference is caused by the adversary adapting its intervention, then the evidence is endogenous to the contest.

Endogenous evidence need not be false. A strategically timed truth belongs to the category. So does a genuine document released without the context needed to interpret it, a real military movement made conspicuous to hold attention, or an authentic warning calculated to provoke an overreaction. The decisive property is not falsity. It is causal dependence on the reaction the evidence is expected to produce.

Evidence that anticipates its judge is no longer merely observed; it is played.

### Epistemic attack

An **epistemic attack** is a strategic intervention intended to alter an opponent's evidence-to-decision process so that the resulting distribution of decisions becomes more favorable to the attacker.

This definition contains three requirements:

1. The intervention is designed to change the distribution, availability, provenance, interpretation, or timing of evidence.
2. Its intended effect is mediated substantially through the defender's judgment or decision.
3. It is chosen because that induced decision is expected to benefit the attacker relative to no intervention.

The attack may seek false belief, but it need not. It may seek delay, premature commitment, excessive confidence, wasted collection, internal distrust, or paralysis among too many possibilities. It may cause the defender to perceive a fact correctly and respond to it badly. Proposition-level truth is therefore an incomplete measure of harm. For a fixed state and collection system, the defender's decision regret under intervention \(a\) is

\[
R_D(\delta,a\mid\theta,c)
=
\mathbb{E}_{Y\sim P_a(\cdot\mid\theta,c)}
\left[
\ell_D(\delta(Y),\theta)
-
\min_{d\in D}\ell_D(d,\theta)
\right].
\]

If \(a_{\varnothing}\) denotes no strategic intervention, with \(P_{a_{\varnothing}}=P_0\), attack-induced harm is the increase

\[
\Delta R_D
=
R_D(\delta,a\mid\theta,c)
-
R_D(\delta,a_{\varnothing}\mid\theta,c).
\]

The term *epistemic attack* describes design and mechanism, not guaranteed success. A deception that is detected remains an attack attempt. It causes successful decision harm when \(\Delta R_D>0\); calling the operation successful overall also requires that the realized outcome improve the attacker's position.

### The identifiability boundary

Formalism is most valuable when it proves a limit rather than decorating a claim.

Suppose two feasible scenarios,

\[
s_0=(\theta_0,b_0)
\qquad\text{and}\qquad
s_1=(\theta_1,b_1),
\]

produce exactly the same observable evidence distribution. Suppose further that each state has a unique loss-minimizing decision,

\[
d_0^*
=
\arg\min_{d\in D}\ell_D(d,\theta_0),
\qquad
d_1^*
=
\arg\min_{d\in D}\ell_D(d,\theta_1),
\qquad
d_0^*\neq d_1^*.
\]

If

\[
P(Y\in B\mid s_0)=P(Y\in B\mid s_1)
\]

for every observable event \(B\), then every rule based only on \(Y\) produces the same distribution of decisions in both scenarios. Writing \(D=\delta(Y)\), therefore,

\[
\Pr(D=d_0^*\mid s_0)
+
\Pr(D=d_1^*\mid s_1)
\leq 1.
\]

No observation-only rule can select the correct decision with probability greater than one half in both scenarios, and no such rule can be certainly optimal in both. The proper conclusion is not that the more frightening scenario must be true. It is that the scenarios are **not identifiable through the present channels**.

This boundary is an antidote to both complacency and paranoia. Complacency claims that the favored interpretation has been proved when the channel cannot separate it from an adversarial alternative. Paranoia claims that the adversarial alternative has been proved merely because it cannot be excluded. Both assert more than the evidence distinguishes.

Resolution requires something new: an independent channel, an active test, a verified constraint on adversarial capability, evidence across time, or a decision designed to remain reversible while uncertainty persists.

**[DOCTRINE]** The first discipline of secret power is not disbelief. It is refusing to claim that the evidence distinguishes worlds it cannot distinguish.

## IV. The surfaces of epistemic attack

The evidence-to-action chain offers more than one place to intervene. Reducing deception to the fabrication of content overlooks most of the terrain.

### 1. The emission surface

The first surface lies before collection. The adversary shapes what the world appears to emit: decoys, staged signatures, conspicuous preparations, controlled leaks, rehearsed statements, or authentic activity arranged for observation. The sensor may operate perfectly while the object presented to it was constructed for the sensor.

This is an essential distinction in technical systems. Integrity of measurement does not imply innocence of the measured scene. A camera can faithfully record a decoy. A receiver can accurately demodulate a deceptive transmission. A laboratory can correctly identify the properties of a sample that was selected to be unrepresentative.

### 2. The acquisition surface

Collection can be blinded, saturated, redirected, delayed, or selectively rewarded. The observer may be shown what is easiest to collect rather than what is most diagnostic. A source with repeated access may dominate assessment because the channel is productive, even when the source's access is narrow or controlled.

Missing evidence belongs on this surface. Silence is not outside the evidentiary record; it is a feature whose meaning depends on coverage, expected emission, and adversarial awareness. A system that records only what it acquired, without recording what it was positioned to acquire, cannot distinguish absence from blindness.

### 3. The provenance surface

Provenance concerns identity, custody, freshness, authority, and independence. It is attacked through forgery, replay, compromise, borrowed legitimacy, source laundering, coercion, and hidden common origin.

Cryptology can sharply constrain parts of this surface. A signature may bind an artifact to a key. A protocol may establish sequence, freshness, and authorization under stated assumptions. These are profound achievements because they convert some questions of trust into verifiable relations.

But a signature authenticates a relation between an artifact and a key. It does not, by itself, authenticate the relation between a claim and the world. A validly signed order may be mistaken, coerced, obsolete, unlawful, or issued from a compromised institution. The cryptographic proof is not weakened by this observation. Its boundary is clarified.

### 4. The semantic surface

Content may remain syntactically intact while its operational meaning changes. Units, labels, translation, categories, baseline assumptions, omitted qualifiers, and surrounding context determine what an artifact means to a decision process. A statement can be quoted exactly and represented falsely.

Semantic attacks are especially powerful when institutions share a compressed vocabulary. A classification such as *imminent*, *confirmed*, *hostile*, or *high confidence* can carry operational consequences far beyond the observations from which it was derived. ICD 203's separation of likelihood from analytic confidence helps prevent one form of this compression: the probability assigned to an event and confidence in the evidentiary basis are distinct judgments.[^4] When institutions collapse them, terminology can project more certainty than the evidence warrants.

### 5. The fusion surface

No national-security decision rests on one datum for long. Evidence is fused across sensors, agencies, disciplines, allies, private systems, and time. This creates strength through diversity, but also opportunities for hidden dependence.

Repetition can masquerade as corroboration. Selection can make a minority pattern appear universal. A report may be laundered through successive summaries until caveats disappear and institutional prestige replaces source quality. Ten products may ultimately rely on one access point. A consensus may measure the common architecture of collection rather than the independent convergence of evidence.

The fusion problem is therefore not solved by multiplying channels. The relevant questions are whether the channels are causally independent, whether their failure modes differ, and whether the adversary can reach a common dependency.

### 6. The reflexive surface

The final surface is the decision rule itself.

Institutions reveal rules through behavior. They establish alert thresholds, inspection requirements, escalation criteria, publication schedules, legal triggers, and verification ceremonies. Many such rules are necessary for consistency and accountability. They also create observable boundaries.

An adversary can concentrate limited effort near those boundaries. Two evidence channels may have the same average error rate while presenting radically different strategic risk. Passive errors may be dispersed. A strategic opponent can place scarce manipulation at the exact point where a small change in evidence changes the decision.

For a simple threshold rule, suppose an intervention moves probability mass \(\varepsilon\) from just below the threshold to just above it. The total-variation distance between the baseline and induced evidence distributions is then \(\varepsilon\). If the decision on the wrong side of that threshold carries excess loss \(M\), the added expected loss can reach \(\varepsilon M\). A statistically small change can therefore be operationally large when the consequences are catastrophic. Aggregate accuracy can look impressive even as the system fails at the threshold that matters most.

**[INFERENCE]** The volume of reporting is not a monotonic measure of analytic security in bounded institutions. Additional reporting can improve accuracy, but hidden dependence, overload, or false confidence can also grow faster than diagnostic value. Heuer's review of expert judgment emphasized that more information and better judgment are not interchangeable—while cautioning that additional information sometimes does improve accuracy—and the U.S. Government's CIA-hosted tradecraft primer stresses source evaluation and the discriminating value of evidence rather than volume alone.[^5]

**[INFERENCE]** The attack surface is therefore the whole machinery by which reality becomes action. Defending only the message leaves the emission, acquisition, meaning, fusion, and decision thresholds available for manipulation.

## V. FORTITUDE: constructing the enemy's evidence

Operation FORTITUDE is often remembered through its most visible artifacts: inflatable vehicles, dummy equipment, and the theatrical image of a ghost army waiting across the Channel. Those objects mattered, but they can obscure the operation's deeper achievement. FORTITUDE did not depend upon one persuasive lie. It constructed a rival explanation of the Allied order of battle whose traces agreed across the channels Germany used to understand the world.

FORTITUDE formed part of the larger BODYGUARD deception strategy supporting the Allied invasion of occupied Europe in 1944. FORTITUDE North suggested a possible Allied attack on Norway. FORTITUDE South supported the picture that the decisive cross-Channel attack would come in the Pas-de-Calais rather than Normandy. The design joined double-agent reporting, simulated wireless traffic, physical and administrative signs, geography, operational security, and the conspicuous association of General George S. Patton with the supposed First U.S. Army Group.[^6]

The false picture was plausible before it was fabricated. The Pas-de-Calais offered the shortest crossing. German leaders already considered it a likely point of attack. Patton was prominent enough to appear appropriate for a major command. Southeast England was the geography in which the corresponding force should seem to gather. Deception did not begin by demanding an alien belief. It began by learning the target's existing model and supplying that model with confirmatory structure.[^6]

The First U.S. Army Group, or FUSAG, became the center of this structure. MI5's public history describes the presented force as eleven nonexistent divisions—approximately 150,000 men—apparently concentrated in Kent and Essex under Patton.[^7] The historical reality was more complicated than the phrase *ghost army* suggests. FUSAG had been activated in October 1943 as an actual operational-planning headquarters under Omar Bradley; it was subsequently preserved and elaborated as a deception formation. That complexity strengthened rather than weakened the epistemic design. The false world borrowed institutional residue from the true one.

The human channel was equally elaborate. Juan Pujol, codenamed GARBO, and his MI5 case officer Tomás Harris developed a network of twenty-seven fictitious subagents, each supplied with a full life story and written as a continuing member of the supposed network. MI5 records hundreds of secret-writing letters before radio became the principal channel, and more than five hundred radio messages between January 1944 and D-Day.[^8] This volume was not mere decoration. Continuity created provenance. Mundane detail made later claims appear to come from a world that had existed before the decisive question was asked.

Credibility was accumulated over time through selected truth. Before Operation TORCH in November 1942, a GARBO report described a real convoy leaving the Clyde in Mediterranean camouflage. The letter was postmarked before the landings but timed to arrive too late to provide operational warning. German controllers praised the report; an accurate but militarily unusable disclosure strengthened GARBO's credibility without compromising the landings.[^9]

By 1944, the fictitious network had become an evidence-generating institution in the mind of its consumer. Reports did not announce, all at once, *the invasion will come at Calais*. Across the wider deception, German analysts encountered force locations and movements reported by supposed subagents, false wireless patterns, and the continued apparent presence of formations not committed in Normandy. The target was permitted to perform the inference itself.

This can be strategically stronger than a naked assertion. A conclusion discovered through several apparently independent traces feels owned by the analyst who discovers it. The act of inference can conceal the act of influence.

The 9 June 1944 GARBO message demonstrates the mechanism. Three days after the Normandy landings, the report argued that substantial forces remaining in southeast and eastern England showed that Normandy was a diversion intended to draw German reserves away before a larger attack, probably against the Pas-de-Calais. A facsimile of the version received at the German Armed Forces High Command (OKW) is preserved in the postwar official FORTITUDE history held by The National Archives.[^10] The message did not ask Germany to deny that Normandy had happened. It supplied an explanation in which the true event became evidence for the false one.

MI5 states that German forces remained in the Pas-de-Calais through July and August in anticipation of the further invasion. That outcome should be attributed carefully. GARBO did not single-handedly hold the formations in place, and FORTITUDE does not explain every German delay or command failure. German preconceptions, force commitments, reconnaissance limits, command structure, Allied air and naval superiority, and the independent military logic of defending Calais all mattered. A serious account resists turning successful deception into omnipotence.[^11]

What makes FORTITUDE philosophically instructive is not a romantic claim that one spy fooled an entire state. It is the architecture.

The deception occupied several surfaces at once:

- physical and administrative measures shaped the **emission surface**;
- controlled agents shaped **provenance** and narrative continuity;
- false wireless activity exploited **acquisition** and geolocation;
- the relationship among Patton, geography, and force structure shaped **semantic interpretation**;
- apparently separate traces converged at the **fusion surface**; and
- the story exploited German expectations at the **reflexive surface**.

Signals intelligence closed part of the loop. GCHQ's 2019 account of D-Day states that Bletchley Park's understanding of German collection and processing, including the Abwehr's perceived information gaps, materially supported FORTITUDE. Decrypted German communications also allowed Allied leaders to observe that German authorities believed the fictitious FUSAG existed and remained poised for the Pas-de-Calais.[^12]

Allied planners could therefore do more than transmit a story: intercepted German communications gave them partial feedback on whether central elements of that story had been accepted. **[INFERENCE]** Interpreted through this chapter's model, FORTITUDE exhibits the structure of a Reflexive Evidence Game:

\[
\text{model the observer}
\rightarrow
\text{construct convergent traces}
\rightarrow
\text{observe partial response}
\rightarrow
\text{continue or revise the cover story}.
\]

FORTITUDE did not merely conceal the real invasion. It manufactured a rival reality inside the adversary's own collection system.

## VI. The danger of admiring deception too much

The success of FORTITUDE creates a temptation. Once evidence is understood as terrain, the analyst may begin to see an enemy behind every inconsistency. Missing information becomes proof of concealment. Contradiction becomes proof of sophistication. Failure to find the operation becomes proof that the operation is deep.

This is not adversarial reasoning. It is an unfalsifiable faith.

The strongest objection to the framework of this chapter is that it can supply paranoia with a technical vocabulary. If every datum may be planted, no datum can correct the theory. If every denial is interpreted as confirmation, the adversary hypothesis becomes immune to evidence. Such a worldview can justify unlimited collection, permanent secrecy, political accusation, and the suspension of ordinary standards of proof.

The objection is valid against any unbounded adversarial model.

Not every intelligence failure is a triumph of deception. Institutions misclassify, compartmentalize, imitate their own prior judgments, reward consensus, overvalue productive sources, lose caveats through summarization, and act under deadlines. Analysts possess unavoidable mental models. Policymakers bring incentives and preferences. Technologies fail. Bureaucracies can manufacture false confidence without an opponent designing the result.

The prewar assessment of Iraqi weapons of mass destruction provides a necessary countercase. In its review, the U.S. Senate Select Committee on Intelligence concluded that most major key judgments in the relevant National Intelligence Estimate were overstated or unsupported by the underlying reporting. Its official summary attributed the failure in substantial part to analytic tradecraft and a collective presumption of an active and growing program: ambiguous information was treated as confirmatory, contrary information was minimized, and formal mechanisms for challenging assumptions were not used.[^13]

That finding does not prove that every judgment about Iraq was unreasonable, nor that all analysis was politically coerced. The same committee reported no evidence that administration officials pressured analysts to change the WMD judgments within the scope it reviewed, and it found the Intelligence Community's analysis of Iraq's links to al-Qaida reasonable and objective based on the information then available.[^14] Precision matters because a cautionary case can itself be converted into a simplistic narrative.

**[INFERENCE]** The epistemic lesson is narrower. An institution can build a false world from its own inherited premise. It does not always need an enemy to manufacture convergence. Once a shared assumption governs collection, selection, interpretation, and review, each stage can return evidence shaped by the same premise. The process becomes self-reinforcing—endogenous to institutional assumptions, but not strategically endogenous in the sense defined above.

This yields a vital separation:

\[
\text{evidence is compatible with deception}
\quad\neq\quad
\text{deception is established}.
\]

The first statement concerns possibility. The second is an affirmative inference requiring evidence of capability, access, intent, mechanism, and fit.

**[DOCTRINE]** Disciplined adversarial admissibility requires at least six controls:

1. **Define the adversary hypothesis before using it.** Specify the actor, objective, access, intervention, expected effect, and cost.
2. **Bound capability.** An opponent should not acquire whatever power is needed to rescue the hypothesis after contradictory evidence appears.
3. **Preserve a passive null model.** Accident, noise, organizational failure, ordinary secrecy, and mistaken reporting remain live explanations.
4. **State disconfirming evidence.** Identify what observation would materially reduce belief in the deception hypothesis.
5. **Separate exclusion from proof.** Inability to rule out manipulation is not evidence that manipulation occurred.
6. **Permit non-identifiability.** When the channels cannot distinguish the models, say so.

These controls make adversarial analysis more demanding than ordinary suspicion. The analyst must model not merely an imagined capability, but a feasible causal path from intervention to evidence to decision.

The same discipline protects law and legitimacy. Secret power often acts where public proof cannot be fully presented. That circumstance increases rather than decreases the internal burden of warrant. **[DOCTRINE]** A state that treats untestable suspicions as sufficient authorization becomes programmable by fear, whether or not an external adversary planted the fear. The machinery of security can simulate the effect of hostile control by rewarding every interpretation that expands its own necessity.

An adversarial worldview is useful only when it narrows claims more rigorously than ordinary inference. Otherwise it is suspicion wearing mathematics.

## VII. Doctrine of contested evidence

The foregoing argument supports a doctrine, but not a formula for certainty.

**[DOCTRINE] The Doctrine of Contested Evidence:**  
*When another actor can benefit from a decision and can plausibly influence the process that produces its evidence, analysis must treat the evidence-generating process as part of the object under examination.*

The doctrine imposes five proof obligations.

### First: specify the decision

Evidence is diagnostic only in relation to a question, and risk is strategic only in relation to a decision. The same report may be sufficient to justify additional collection, insufficient to justify public attribution, and radically insufficient to justify irreversible force. Standards of belief must rise with consequence, irreversibility, and the danger of manipulation.

### Second: reconstruct the channel

The analyst should identify the path from state to decision: what emitted the signal, what could observe it, how it was recorded, how it moved between institutions, which transformations occurred, and where independence may have been lost. Unknown links should be marked as unknown rather than filled with institutional confidence.

### Third: model feasible interference

The relevant question is not whether a perfect adversary *could* have produced the record. Given enough imagined power, almost any record can be explained. The question is whether a specific actor, under defensible constraints of access, knowledge, cost, time, and incentive, could have influenced the decisive parts of the channel.

### Fourth: seek discriminating evidence

Evidence that fits every plausible hypothesis adds volume without adding much judgment. Collection should seek observations whose expected forms differ across the leading explanations. Active tests, independent provenance, temporal observations whose predicted patterns differ across hypotheses, and channels with different failure modes can change an unidentifiable problem into an identifiable one.

The U.S. Government's CIA-hosted tradecraft primer and ICD 203 both emphasize alternative hypotheses, explicit assumptions, contrary information, and indicators that would alter a judgment.[^15] Within this doctrine, these practices shift attention from accumulating support for one story toward identifying what actually separates competing stories.

### Fifth: design the decision for residual uncertainty

Analysis will not always resolve the state before action is required. In that case, the decision should expose as little brittle structure as possible. Reversible measures, staged commitment, independent authorization, monitored feedback, and explicit expiration can reduce the cost of being wrong. Where action is irreversible, the burden for independent challenge should rise.

This final obligation prevents epistemology from becoming an excuse for paralysis. The purpose of disciplined doubt is not permanent indecision. It is action whose warrant accurately reflects what is known, what is inferred, what remains vulnerable to manipulation, and what consequences cannot be undone.

## Final judgment

This chapter has established a distinction, not a universal explanation.

Passive uncertainty arises when evidence is incomplete through complexity, noise, limited access, or ordinary failure. Adversarial uncertainty arises when another actor can influence evidence because of the decision that evidence is expected to produce. The difference is not the amount of uncertainty. It is the presence of strategic causation inside the evidence channel.

From that distinction follow four judgments.

First, evidence in national security cannot be evaluated solely by content. Provenance, timing, independence, collection geometry, semantic framing, and the history of the channel are part of what the evidence is.

Second, technical validity occupies a bounded domain. Accurate sensors, authenticated messages, and correct calculations can participate in a false decision when the observed scene, authority, context, or inferential bridge has been manipulated.

Third, the adversarial hypothesis must remain constrained and falsifiable. The possibility of deception does not prove deception. Where competing worlds are observationally equivalent, the honest result is non-identifiability—not certainty disguised as confidence.

Fourth, action remains possible without absolute knowledge. Institutions can seek discriminating evidence, diversify failure modes, expose assumptions, stage commitment, preserve reversibility, and scale independent review to consequence.

What has **not** been established is that every intelligence failure is caused by an enemy, that more secrecy produces better judgment, or that a formal model can determine which political or military action is legitimate. Those questions require further argument. The present result is more basic:

> In an adversarial world, the process that produces evidence is itself evidence.

The first task of *Black Calculus* is therefore not to see through the veil. It is to understand who may be weaving it.

## Notes

[^1]: Richards J. Heuer, Jr., *Psychology of Intelligence Analysis* (Washington, DC: Center for the Study of Intelligence, Central Intelligence Agency, 1999), 7–12, 31–32, [CIA PDF](https://www.cia.gov/resources/csi/static/Pyschology-of-Intelligence-Analysis.pdf). The published volume states that the views expressed are the author's and do not represent official CIA positions.

[^2]: Heuer, *Psychology of Intelligence Analysis*, 29–31. Heuer's comparison emphasizes that intelligence schemas must adapt to a changing environment; the additional claim that an opponent may model those schemas is the inference developed in this chapter.

[^3]: Office of the Director of National Intelligence, *Intelligence Community Directive 203: Analytic Standards*, originally signed January 2, 2015, as amended, secs. D.6.e(1)–(4), 3–5, [ODNI PDF](https://www.dni.gov/files/documents/ICD/ICD-203.pdf).

[^4]: ODNI, *ICD 203*, sec. D.6.e(2), 4. The directive distinguishes estimated likelihood from confidence in the logic and evidentiary basis of a judgment.

[^5]: Heuer, *Psychology of Intelligence Analysis*, 51–54; U.S. Government, *A Tradecraft Primer: Structured Analytic Techniques for Improving Intelligence Analysis* (March 2009), 10–18, [CIA-hosted PDF](https://www.cia.gov/resources/csi/static/Tradecraft-Primer-apr09.pdf).

[^6]: Gill Bennett, “What’s the Context? D-Day, 6 June 1944,” *History of Government* (blog), June 6, 2014, [GOV.UK](https://history.blog.gov.uk/2014/06/06/whats-the-context-d-day-6-june-1944/); Jason Carminati, “Assault on Fortress Europe: Military Deception and Operation Fortitude South,” *Military Review*, September 2020, [Army University Press](https://www.armyupress.army.mil/Journals/Military-Review/Online-Exclusive/2020-OLE/Carminati-Assault-Fortress-Europe/).

[^7]: MI5, “Agent GARBO,” section “How the deception plan worked,” accessed July 28, 2026, [Security Service history](https://www.mi5.gov.uk/history/world-war-ii/agent-garbo); Gordon A. Harrison, *Cross-Channel Attack* (Washington, DC: Office of the Chief of Military History, Department of the Army, 1951; repr., Washington, DC: Center of Military History, 1993), 124, [U.S. Army Center of Military History PDF](https://history.army.mil/portals/143/Images/Publications/catalog/7-4.pdf). FUSAG's status and composition changed over time; “ghost army” is used here for the false order of battle presented to German intelligence, not as a claim that every organizational element was invented from nothing.

[^8]: MI5, “Agent GARBO,” sections “The rare partnership of GARBO and Harris” and “Operation FORTITUDE.”

[^9]: MI5, “Agent GARBO,” section “Military deception.”

[^10]: The National Archives (UK), “Garbo’s message of 9 June 1944, as received at OKW,” facsimile, pp. 1–2, WO 208/4374, June 9, 1944, [page 1](https://images.nationalarchives.gov.uk/asset/30794/) and [page 2](https://images.nationalarchives.gov.uk/asset/30793/).

[^11]: MI5, “Agent GARBO,” section “How the deception plan worked.” MI5 attributes the continued retention of two armored and nineteen infantry divisions in the Pas-de-Calais during July and August to German acceptance of the continuing threat. For competing explanations involving German overextension, command arrangements, limited reconnaissance, prior expectations concerning Calais, and Allied air and naval superiority, see Carminati, “Assault on Fortress Europe,” sections “Nazi Susceptibility to Deception” and “Why Success Was No Accident.” The text above deliberately avoids treating the result as a single-cause counterfactual.

[^12]: GCHQ, “D-Day, 75 years on,” June 5, 2019, [GCHQ](https://www.gchq.gov.uk/information/d-day-75-years-on).

[^13]: U.S. Congress, Senate, Select Committee on Intelligence, *Committee Activities*, 109th Cong., 2nd sess., S. Rep. 109-360 (Washington, DC: U.S. Government Printing Office, 2006), 7, [Senate Intelligence Committee PDF](https://www.intelligence.senate.gov/wp-content/uploads/2024/08/sites-default-filesations-109360.pdf). See also U.S. Congress, Senate, Select Committee on Intelligence, *Report on the U.S. Intelligence Community’s Prewar Intelligence Assessments on Iraq*, 108th Cong., 2nd sess., S. Rep. 108-301 (Washington, DC: U.S. Government Printing Office, July 9, 2004), [GovInfo PDF](https://www.govinfo.gov/content/pkg/CRPT-108srpt301/pdf/CRPT-108srpt301.pdf).

[^14]: Senate Select Committee on Intelligence, *Committee Activities*, 7. The committee's conclusions were scoped and differentiated; they should not be converted into a claim that all prewar intelligence judgments shared the same defects or cause.

[^15]: ODNI, *ICD 203*, secs. D.6.a and D.6.e(3)–(7), 3–5; U.S. Government, *A Tradecraft Primer*, 10–18.
