# Editorial Standard

## BLACK CALCULUS

This standard governs research, drafting, formalism, review, and publication for *Black Calculus*.

## 1. Claim Classification

Every material claim in a working draft must use one of four labels.

| Label | Meaning | Required support |
|---|---|---|
| **FACT** | An externally verifiable claim about events, texts, systems, measurements, or documented positions | A reliable citation, preferably to a primary source |
| **INFERENCE** | A conclusion derived from evidence rather than directly established by it | Cited premises, an intelligible reasoning chain, and calibrated confidence |
| **DOCTRINE** | A rule, policy, legal position, strategic principle, or normative commitment | Its author or issuing institution, scope, date, and jurisdiction where applicable |
| **SPECULATION** | A plausible but insufficiently established possibility | A clear statement of uncertainty and the evidence that would test it |

Recommended draft form:

> **[FACT]** The document was issued on 12 March 1942.

> **[INFERENCE]** The timing suggests that warning, rather than immediate action, was its principal purpose.

> **[DOCTRINE]** Under the author’s proposed rule, authority to collect does not automatically confer authority to act.

> **[SPECULATION]** The signal may have been designed to provoke a measurable counter-response.

A paragraph containing materially different claim types should be divided or labeled at the sentence level.

### Rules of classification

- A sourced quotation proves that a person or institution made a statement; it does not automatically prove that the statement was true.
- Repetition across secondary sources does not transform a contested assertion into fact.
- An official account is evidence with provenance, not an epistemically privileged conclusion.
- A fact may be disputed. The dispute, sources, and degree of confidence must be stated.
- Inferences should use qualitative confidence language unless a numerical probability has a defensible derivation.
- Doctrine must identify whose doctrine it is.
- Speculation must never carry the rhetorical force of a finding.

The four labels must remain visible throughout drafting. Publication design may alter their visual presentation only if the distinctions remain recoverable by the reader.

## 2. Source Standard

### Source hierarchy

Research should prefer sources in this order:

1. Primary documents: statutes, court opinions, treaties, standards, technical specifications, official records, archival material, contemporaneous correspondence, and declassified records.
2. Peer-reviewed research and authoritative technical scholarship.
3. Serious historical and analytical secondary works.
4. Reputable journalism with identifiable reporting.
5. Tertiary sources for orientation and discovery only.

The hierarchy is not automatic proof of reliability. Every source must be evaluated for provenance, purpose, access, bias, omissions, and distance from the event.

### Citation requirements

- Use Chicago Notes and Bibliography style as the manuscript default.
- Working Markdown may use footnotes.
- Cite the specific page, section, paragraph, archival identifier, or stable document location whenever possible.
- Record edition and version information for changing documents.
- Include access dates for unstable web sources.
- Prefer DOI, official archive, standards body, court, university press, or government-hosted links over aggregators.
- Never invent or approximate a citation.
- If a source cannot be recovered and verified, the dependent claim must be removed, qualified, or marked for verification.
- Quotations must be exact, limited to what is necessary, and checked against the cited edition.

Public-source availability does not remove the obligation to handle personal, operational, or security-sensitive details responsibly.

## 3. Intelligence-Evidence Discipline

The manuscript must not collapse these distinct layers:

\[
\text{event}
\neq \text{observation}
\neq \text{source report}
\neq \text{collection product}
\neq \text{analytic judgment}
\neq \text{policy decision}
\]

When relevant, the text should identify:

- Who observed or asserted the information.
- How it was collected or preserved.
- What transformations occurred before it reached the cited record.
- What the source could and could not have known.
- Whether denial, deception, coercion, selection bias, or institutional incentives may have altered it.
- What evidence would falsify the manuscript’s interpretation.

Historical silence is not proof of absence. Declassification is not a random sample of the classified record.

## 4. Formalism Standard

Mathematics must clarify structure, expose assumptions, permit comparison, or support a testable conclusion. It must never serve as decorative evidence of seriousness.

Every formal model must:

1. Define its variables, domains, operators, and units.
2. State its assumptions and boundary conditions.
3. Explain the real-world interpretation of each important term.
4. Distinguish definition, proposition, theorem, heuristic, and metaphor.
5. Show the reasoning or computation connecting premises to conclusion.
6. State where the model ceases to apply.
7. Avoid claiming more precision than its evidence supports.

A model’s conclusion cannot be stronger than its assumptions.

### Cryptographic formalism

Cryptographic discussion must distinguish:

- Primitive from protocol.
- Protocol from implementation.
- Confidentiality from integrity, authenticity, availability, and non-repudiation.
- Information-theoretic security from computational security.
- A security definition from evidence that a construction satisfies it.
- A proved construction from a proposal, analogy, or intuition.

No novel construction may be described as secure merely because no attack is presently known.

### Probabilistic and strategic models

Probability claims must identify the relevant event, conditioning information, and source of the probability.

Game-theoretic models must state, at minimum:

- Players or decision-makers.
- Available actions.
- Information available to each player.
- Preferences or payoff assumptions.
- Timing and update rules.

An equilibrium is a consequence of a model, not a prophecy about human behavior.

### Computation and simulation

Numerical work must record:

- Data provenance.
- Parameter choices.
- Units and precision.
- Software or method.
- Random seed where applicable.
- Sensitivity to plausible alternative assumptions.

Reproducible supporting material should be preserved with the project when publication rights and security constraints permit.

## 5. Historical and Legal Standard

Historical cases must be used as evidence, not mythology.

The manuscript should distinguish contemporaneous knowledge from retrospective reconstruction. It must avoid assigning actors information they could not have possessed at the time.

Legal claims must identify the relevant jurisdiction, authority, date, and status. Statute, doctrine, executive policy, operational practice, and moral judgment are distinct categories.

The manuscript must not describe an action as lawful, constitutional, necessary, or proportionate without identifying the framework under which that judgment is made.

## 6. Prose Standard

The prose should be:

- Precise without becoming sterile.
- Philosophical without becoming vague.
- Technical without performing expertise.
- Forceful without overstating certainty.
- Accessible without erasing complexity.

Prefer concrete nouns and active verbs. Define specialized terms on first use. Do not use “war,” “weapon,” “proof,” “intelligence,” “signal,” or “security” as loose metaphors when their technical meanings matter.

Avoid:

- Empty declarations of unprecedented importance.
- Anonymous appeals to what “experts know.”
- Manufactured classified or institutional tone.
- Ornamental equations.
- False binaries.
- Unmarked shifts between description and prescription.
- Treating adversaries as irrational merely because their objectives differ from ours.

## 7. Chapter Review

Before a chapter is accepted into the main manuscript, verify:

- The governing question is explicit.
- Important terms are defined.
- Material claims are correctly labeled.
- Facts have recoverable sources.
- Inferences expose their premises.
- Doctrine has an identified author and scope.
- Speculation is unmistakably qualified.
- Counterevidence is represented fairly.
- The strongest objection is answered rather than caricatured.
- Formalism adds analytical value.
- Historical and legal claims are time- and jurisdiction-aware.
- Operational detail remains appropriate for public scholarship.
- The conclusion states both its finding and its limits.
- Citations and quotations have been checked.
- The prose sounds like Chase K rather than an institution being imitated.

## 8. Living-Draft Rule

A draft may be incomplete. It may not conceal what is incomplete.

Use explicit markers for missing citations, unresolved contradictions, uncertain chronology, pending calculations, and sections requiring specialist review. Remove those markers only after the underlying issue has been resolved.

Revision is evidence of discipline, not failure. The standard is not that the manuscript never changes; it is that every published judgment can show why it deserves to be believed.

Copyright © 2026 Chase K. All rights reserved.
