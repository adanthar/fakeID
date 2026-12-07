# fakeID: Design Spec v0.1

Status: draft for discussion · 2026-12-07

## 0. Summary

fakeID screens published papers for **data that cannot be real**. There are two kinds:

- **Class A: impossible results.** Reported numbers that no dataset fitting the described design could produce.
- **Class B: impossible conduct.** A study that could not have been carried out as described. Examples are timelines that contradict themselves and counts that exceed what the described process allows.

An LLM agent reads each paper and proposes candidate findings. The agent never decides whether a finding holds. A small, deterministic, open-source verifier decides, in the same role that the Lean checker plays for Left to Solve. Everything between the agent and the public page exists to remove false positives.

**The publication rule.** A finding goes public only if all of these hold:

1. Every number it relies on is quoted **verbatim** from the version of record.
2. The **deterministic verifier** (not the LLM) shows that the numbers are impossible under **every admissible reading** of the paper.
3. No **single clerical error** explains it. If one does, the finding is classed as a likely error, which v1 does not publish (see §2).
4. A dedicated **defense agent** searched for an innocent explanation and found none.
5. **Two human reviewers** independently re-extracted the numbers and confirmed the reading.
6. The authors were given a **right of reply**.

The site never says *fraud*, *fabrication* or *misconduct*, and it never makes claims about intent. It states arithmetic: "these printed numbers cannot all be correct." That claim can be checked, can be defended, and can be measured for false positives.

## 1. What we take from Left to Solve, and what we don't

[Left to Solve](https://lefttosolve.com) launched in late November 2026. It lists open math problems, people point coding agents at them, and a proof counts only once the Lean checker accepts it. The description here comes from press coverage, not from the site's own documentation. Its main lesson for us is a failure mode. One analysis reported that 734 of 2,616 "solved" proofs proved a **misstated** version of the problem [LTS1, LTS2]. A perfect verifier is worthless when it checks the wrong statement.

| Left to Solve | fakeID |
|---|---|
| Open problem | Published paper (version of record) |
| Agent writes a proof | Agent proposes a candidate finding |
| Lean kernel (trusted, small) | Verifier library: exact arithmetic, versioned, open source, re-runnable in the browser |
| Formal statement | Extracted claim set plus the design assumptions it depends on |
| **Misformalized statement** | **Misextracted number or misread design. This is our dominant false-positive mode** |
| Statement review | Blind human re-extraction by two reviewers |
| "Previously known" | Already corrected or retracted, or already raised on PubPeer |
| "Awaiting review" shown publicly | **Nothing is public until confirmed.** A false accusation does far more harm than an unconfirmed proof |
| "Solved" counter | Counters with explicit definitions. No "fraud" counter |

## 2. Definitions

**Finding.** A finding is a statement of one of these forms:

- "Values V1…Vn, as printed in [DOI, version, locations], cannot all be correct for a study with design D."
- "The study cannot have been conducted as described, because of facts T1…Tn [quoted]."

**False positive (FP).** A published finding whose impossibility claim is wrong. Either the printed values are possible together under some admissible reading of the paper, or the values or design we extracted are not what the paper says. *An FP is not "the authors turned out to be honest."* We never claim intent, so the yardstick is whether the impossibility claim is correct. That is something we can measure.

**Signal.** A pattern that is improbable but possible, such as baseline balance that is too good, variances that are too similar, or digit preferences. Signals are **never published** in v1. They are used only to decide which papers a human looks at first.

**Severity** (assigned per paper):

| Level | Meaning | Public in v1? |
|---|---|---|
| S1: Isolated inconsistency | One impossibility, or several that one transcription error explains. Usually clerical. | No. Authors get a private notice (see §15, decision 2) |
| S2: Multiple independent impossibilities | Two or more impossibilities in independent quantities that **no single error** explains | Yes |
| S3: Impossible conduct | A Class B finding | Yes |

## 3. Scope of v1

**In scope**
- Class A arithmetic checks on reported summary statistics (§7, the checks marked "publish").
- Class B timeline and count checks.
- Papers available as **JATS XML** from the PMC Open Access subset. Tables then arrive already structured, which removes the largest single source of FPs: PDF table parsing.
- Randomized controlled trials, and behavioral studies that use integer-valued scales.

**Out of scope for v1** (see the roadmap, §14)
- Papers available only as PDF.
- Raw-data forensics (supplementary CSV/XLSX files).
- Image duplication.
- Plagiarism and text reuse.
- Publishing any probabilistic signal.

## 4. Pipeline

```
DOI ─► Ingest ─► Extract ×2 ─► Ground ─► Gate ─► Verify ─► Envelope ─► Single-error ─► Defend ─► Known-status ─► Human ─► Author ─► Publish
        │         (LLM)          │         │        │          │            test         (LLM)       check        review    reply
   canonical    claims graph   verbatim  precon-  exact      every admissible          innocent-   errata,      blind     30 days
   source+hash  w/ locations   match     ditions  arithmetic reading must fail         explanation retractions  ×2
```

**The pipeline only filters.** Every stage after `Verify` can drop or downgrade a candidate. None of them can create a finding or raise its severity. The LLM appears in exactly two places, extraction and defense. It never produces a number that the verifier uses.

## 5. Ingestion and provenance

- **Input is a DOI** (v1). Metadata is resolved through Crossref. JATS comes from PMC OA / Europe PMC. We store a SHA-256 hash, the version and the license.
- **No public finding is ever based on a user-uploaded file.** This blocks the attack of uploading a doctored copy of someone else's paper.
- **Updates.** We fetch corrections, errata, expressions of concern and retractions from Crossref, which now includes the Retraction Watch database [CR1]. A correction replaces the original numbers.
- **Registries.** When a trial ID is present, we fetch the record from ClinicalTrials.gov (API v2), ISRCTN or WHO ICTRP, including its version history.
- **Supplements.** We ingest them for context. They often contain the per-item N that explains an apparent inconsistency.
- **Paper text is untrusted input.** It may contain prompt injection or hidden text. We log hidden-text artifacts, such as white or tiny text, and they never change the pipeline's behavior.

## 6. Extraction: the claims graph

The extractor emits a typed graph. Every leaf node carries a **location** and the **verbatim** string found there.

```yaml
arms:
  - id: ctrl
    label: "Placebo"
    n: [{role: randomized, value: 18, src: {loc: "fig1/CONSORT", verbatim: "Allocated (n = 18)"}},
        {role: analyzed,   value: 17, src: {loc: "table2/caption", verbatim: "n = 17"}}]
variables:
  - id: anxiety
    measure: {type: integer_scale, min: 1, max: 7, items: 1,
              src: {loc: "methods/p4", verbatim: "a single item rated from 1 (not at all) to 7 (extremely)"}}
statistics:
  - {kind: mean, var: anxiety, arm: ctrl, analysis_set: analyzed,
     value_str: "3.48", src: {loc: "table2/r3/c2", verbatim: "3.48 (1.12)"}}
  - {kind: sd,   var: anxiety, arm: ctrl, analysis_set: analyzed,
     value_str: "1.12", src: {loc: "table2/r3/c2", verbatim: "3.48 (1.12)"}}
timeline:
  - {event: enrollment_end, value: "2019-06", src: {...}}
  - {event: received,       value: "2019-09-14", src: {...}}
tests: [...]
materials: [...]
```

**Grounding rules** (a violation of any rule makes the item ineligible):

- **G1. Verbatim match.** The quoted string must appear at the cited location, confirmed by exact string match against the JATS node.
- **G2. Code parses numbers.** The LLM supplies the location and the role. Deterministic code parses the value from the verbatim string and keeps the printed precision ("3.50" keeps two decimals).
- **G3. Two independent extractions must agree.** They run with different prompts and different input order, and with a different model if measurements show that makes their errors less correlated. Both must assign the same role: arm, variable, statistic, analysis set and N.
- **G4. Preconditions need their own quote.** Each design attribute a check depends on, such as "single item," "1–7," or "SD, not SE," must be quoted. An attribute with no quote is marked `UNKNOWN`.
- **G5. `UNKNOWN` never defaults to the value that makes a check fire.** For example, an unknown number of items means the check does not run. It is never treated as one item.

## 7. Check catalog

"Publish" means the check can support a public finding once it passes its launch gate (§11). "Signal" means internal prioritization only.

### Class A: impossible results

| ID | Check | Required, quoted | Known FP sources (encoded as gates) | v1 |
|---|---|---|---|---|
| A1 | **GRIM**: the mean is reachable as k/(N·items) [BH17] | Integer data per unit, item count, the N for this analysis, unadjusted mean | Multi-item composites; missing data per item; the wrong N (randomized vs. analyzed); adjusted, estimated-marginal or imputed means; non-integer responses. Can only detect anything when N·items < 10^decimals | Publish |
| A2 | **GRIMMER**: the SD is reachable given mean, N and granularity [A16] | As A1 | As A1, plus n vs. n−1. scrutiny's documentation reports a bug that makes one GRIMMER sub-test flag consistent values, so ≥2 independent implementations must agree | Publish |
| A3 | **DEBIT**: binary mean and SD agree [HB19] | Variable is binary | Mislabelled percentages; weighted estimates | Publish |
| A4 | **Percent ↔ count**: % = k/N for some integer k, and printed k/N matches the printed % | Denominator | % of non-missing ("valid %"), rounding, multiple-response items | Publish |
| A5 | **Bounds**: mean outside the scale; SD above the maximum attainable for a bounded variable given its mean and N; negative SD or count; % > 100; subgroup larger than its total | Scale bounds | Unit or scaling mismatch at extraction (blocked by G2/G4) | Publish |
| A6 | **Internal arithmetic**: parts sum to totals; CONSORT flow arithmetic; events ≤ number at risk | The analysis set of each number | Overlapping categories, different analysis sets | Publish |
| A7 | **Exact feasibility**: does *any* integer dataset on [min, max] with this N match the mean and SD (and median, if reported)? | As A1 | SPRITE [H18] is a stochastic search, so "no sample found" is not proof. We use SPRITE only to find witnesses that prove consistency. Impossibility requires an exact proof (exhaustive enumeration or an ILP/SMT solver) | Publish |
| A8 | **p-value recomputation** from the statistic and df (as statcheck does [N16]) | Tails and corrections, if any | Greenhouse–Geisser and Bonferroni corrections, one-tailed tests, Welch df. Schmidt's reanalysis estimated that only 60.4% of statcheck flags were correct [S17] | Signal (max S1) |
| A9 | **Recompute t or F from descriptives** | Design (paired or independent), N | Paired designs, covariates, Welch | Signal |
| A10 | **df ↔ N** | The N for this exact analysis | Exclusions, missing data, multilevel models | Signal |
| A11 | **Physiological bounds** (e.g., values incompatible with life) | Unit | Unit confusion (mg/dL vs. mmol/L), special populations | Later |

### Class B: impossible conduct

| ID | Check | Known FP sources | v1 |
|---|---|---|---|
| B1 | **Timeline contradiction**, e.g., last follow-up after the manuscript-received date, or enrollment end + minimum stated follow-up > received date | DD/MM vs. MM/DD ambiguity (must fail under both readings); "received" meaning the resubmission date; "up to N months"; interim or extension reports | Publish |
| B2 | **Count vs. process**, e.g., more analyzed than enrolled, or more first events than participants | Different analysis sets, recurrent-event outcomes | Publish |
| B3 | **Registry contradiction**, e.g., the registry says "completed, actual enrollment 40" but the paper reports 400 | Stale registry entries, sub-studies, multiple registrations | Signal (publish later, only for a direct contradiction with no update history explaining it) |
| B4 | **Nucleotide reagent verification**: a sequence claimed to target gene X does not target it [L19] | The original tool's predictions of incorrect use were correct in 31 of 79 cases (39.2%) in two corpora. Every hit needs manual BLAST confirmation | Later |
| B5 | Misidentified cell lines (ICLAC register) | Shows an error, not an impossibility | Signal |
| B6 | Implausible recruitment rates or workloads | Plausible, not impossible | Signal |

### Signals only (never public in v1)

- **Carlisle baseline-balance test** [C17]. FP sources: correlated baseline variables, stratified or minimized randomization, SE mislabelled as SD, misuse on dichotomous variables [T22].
- **Variances too similar across conditions** [Si13].
- **Excess significance / TIVA.**
- **Terminal digits and Benford's law are excluded entirely.** In a controlled comparison, digit analyses performed at chance level [Ha19].

### Open-form findings

The prosecutor agent may propose an impossibility argument that is not in the catalog. It must state each premise as either a quote from the paper or a cited external fact. In v1 these findings **are never published**. Two domain experts review them, and any argument that recurs becomes a candidate for a new deterministic check. Agents find the arguments; the catalog turns them into general checks.

## 8. False-positive control

This is the core of the design. Each layer has a measurable gate (§11).

### 8.1 Roles
The **prosecutor** (LLM) proposes candidates. The **verifier** (code) decides. The **defender** (LLM) can veto. **Humans** confirm. The prosecutor can never override a veto.

### 8.2 Robustness envelope
A candidate survives only if it is impossible under **every combination** of admissible interpretations. An interpretation dimension is widened whenever the paper says nothing about it. It is never narrowed without evidence.

| Dimension | Admissible set |
|---|---|
| Rounding | half-up, half-even, truncation, plus any convention the paper states. The set is calibrated on negative controls (§11) |
| N | Every N attached to that arm or analysis anywhere in the paper or supplement (randomized, analyzed, per protocol, completers, flow diagram) |
| Granularity | The stated item count only. If no count is stated, the check is **inapplicable** |
| SD vs. SE | Both, unless the label is quoted unambiguously |
| Variance denominator | n and n−1 |
| Tests | One- and two-tailed; corrections the paper mentions anywhere; pooled and Welch |
| Dates | DD/MM and MM/DD; "received" may mean first or revised submission |

The full envelope table is published with each finding.

### 8.3 Single-error test
For each candidate set, search for **one** plausible transcription error that makes every check pass:

- one digit changed;
- two adjacent digits transposed;
- a shifted decimal point;
- a value copied from a neighboring cell;
- SD and SE swapped;
- two columns swapped.

If such an error exists, the result is **S1 (likely clerical)**, however many checks failed. S2 requires that no single error explains the failures and that the impossibilities sit in independent quantities, such as different variables or tables.

### 8.4 Defense agent
A separate agent has the opposite objective. It searches the paper, supplements, corrections, protocol, registry history and a catalog of known benign causes for any reason the values could be possible.

- It returns **structured alternative interpretations**. These are added to the envelope and checked again deterministically.
- If it finds a plausible explanation that cannot be formalized (e.g., "Table 2 probably reports adjusted means, though it does not say so"), the candidate becomes *needs-judgment* and is **not published by default**.
- Its recall is measured on seeded benign cases (§11).

### 8.5 Known-status check
Check for errata, corrections, retractions and PubPeer threads. Corrected values replace the originals. Existing public critiques are credited, and the paper is marked "previously reported."

### 8.6 Human review
- **Two reviewers, at least one of them a statistician**, work independently.
- **Blind re-extraction.** The console shows the source table or passage and asks the reviewer to type the values and design attributes **before** it reveals the machine's extraction. This prevents anchoring.
- The reviewers then examine the envelope, the single-error result and the defense output.
- **Any reviewer can veto.** A disagreement means no publication.
- Reviewers declare conflicts of interest for each paper.

### 8.7 Author right of reply
- We send the corresponding author the full certificate, with a **30-day** window to reply (see decision 3).
- If the author shows the values are possible, the finding is dropped. It counts as a **pipeline FP** if our reading was wrong. It is logged as *resolved: reporting error* if the printed numbers were wrong but the data are fine.
- With the author's consent, the reply is published unedited next to the finding.

### 8.8 After publication
- A **public corrections log** lists every withdrawn finding and why it was withdrawn.
- Every FP becomes a permanent regression test.
- **Circuit breaker.** One confirmed FP after publication suspends that check type, across all findings, until it has been reviewed again.

### 8.9 No probability thresholds on public checks
Publishable checks are binary proofs taken over the whole envelope. The only settings that can change are the admissible sets in §8.2, and they can only be widened without evidence.

## 9. Worked example (A1, GRIM)

Table 2 prints mean anxiety = **3.48** for the placebo arm, with N = 17 analyzed (18 randomized). The methods section describes a **single 1–7 item**. Exact rational arithmetic gives:

| N | items | half-up / half-even | truncation | Reachable value |
|---|---|---|---|---|
| 17 | 1 | ✗ ([3.475, 3.485]·17 = [59.08, 59.25]: no integer) | ✗ | 59/17 = 3.4706, 60/17 = 3.5294 |
| 18 | 1 | ✗ ([62.55, 62.73]) | ✗ | 63/18 = 3.5 |
| 18 | 3 | ✓ (188/54 = 3.4815) | ✓ | |
| 17 | 5 | ✓ (296/85 = 3.4824) | ✓ | |

**Reading the table.** The value is impossible for both candidate Ns **only because** the paper says the scale is a single item. If the item count were unquoted, G5 would make the check inapplicable and nothing would be flagged. One impossible mean is also at most **S1**: changing "3.48" to "3.47" (one digit) makes it reachable (59/17 = 3.4706). This is the expected and intended behavior: one inconsistent mean is a typo until proven otherwise.

## 10. Public site

**Pages**
- **Home.** Explains what we check and what we don't. Counters, each with a definition:
  - papers screened;
  - *statistics checked* (grounded values that had an applicable check), i.e., coverage;
  - published findings, by class;
  - **findings withdrawn because we were wrong**, shown as prominently as the rest.
- **Paper page.** Shows:
  - coverage, e.g., "41 of 212 reported statistics could be checked";
  - the outcome and status history;
  - the findings and any author reply.
  - When there are no findings, it says "No impossibilities found among checkable values. This is not an endorsement."
- **Finding page (the certificate).** Shows:
  - the claim in one sentence;
  - each value with its highlighted source cell and the quotes for the design;
  - the check name and version, with the arithmetic step by step;
  - the envelope table, the single-error result and a summary of the defense;
  - the reviewer sign-off and the author reply;
  - a **"Re-run in your browser"** button, which runs the same verifier package via Pyodide, and a download of the certificate JSON.
- **Methods.** One page per check covering preconditions, FP sources, measured precision with its confidence interval, and published and withdrawn counts.
- **Corrections log.**
- **Submit a DOI.** Rate-limited. A batch of requests aimed at one researcher's whole output is held for review.

**Public statuses:** `screened: no findings` · `published` · `resolved: corrected by journal` · `resolved: retracted` · `withdrawn by us` · `previously reported`.
Internal-only statuses: `queued`, `extracted`, `candidate`, `defended`, `in_review`, `author_notified`.

**Deliberately absent in v1**
- Pages or scores per author. Findings attach to papers, not people.
- Leaderboards. Left to Solve's counter controversy shows that volume metrics invite inflation [LTS1]. If external agents are allowed later, rankings must penalize withdrawn and rejected findings heavily.

## 11. Evaluation and launch gates

**Corpora**
- **N1: synthetic negatives.** Real open datasets are summarized and rendered into JATS-like tables using varied *legitimate* conventions: rounding modes, multi-item scales, missing data, adjusted means, clear SE labels. Ground truth is known, so any flag is an FP.
- **N2: real negatives.** Papers with public raw data whose printed summaries we recompute and confirm. Any flag on a summary that matches its raw data is an FP.
- **N3: hard negatives.** Curated legitimate-but-unusual reporting: composite scales, weighted means, multiple imputation, cluster designs, sphericity corrections. Every FP we ever find is added here.
- **P1: positives.** Papers retracted for fabrication (Retraction Watch reason codes via Crossref); documented cases such as the two in [Si13]; errors injected into N1.

**Metrics**
- **Primary: precision per check type**, measured before human review, reported with the exact one-sided 95% upper bound on the FP rate. With 0 FPs in *n* reviewed candidates, that bound is 1 − 0.05^(1/n): about 1.0% at n = 300 and 0.5% at n = 600.
- **Launch gate per check type:** at least 300 consecutive human-reviewed candidates with 0 confirmed FPs. Target 600 for checks with large volume.
- **After human review:** the target is zero known FPs, and one triggers the circuit breaker (§8.8).
- **Secondary:** recall on P1 and injected errors; coverage; agreement between the two extractions; defense veto rate and defense recall on seeded benign cases; reviewer-hours per published finding.
- **Hygiene:** evaluation sets are held out, and prompts are never tuned on them.

## 12. Architecture

**Verifier core (`fakeid-verify`, Python)**
- Pure functions using `fractions.Fraction` / `decimal`. **Floats are forbidden on decision paths**, because binary rounding at .5 boundaries creates spurious GRIM failures.
- **Generator-based negative testing.** Property tests (Hypothesis) generate random integer datasets, summarize them and round them under every admissible mode. The verifier must **never** flag these. This is a cheap test that runs millions of cases.
- Cross-implementation agreement with scrutiny (R) and statcheck on shared test vectors. Every disagreement is resolved as a bug on one side.
- Semantically versioned. Every certificate pins the version it used. The same package runs in the browser under Pyodide.

**LLM layer (extraction, defense)**
- Claude API with `claude-opus-5-5`.
- Structured outputs (`output_config.format`) for the claims graph.
- Message Batches for corpus runs (asynchronous, 50% price). Prompt caching for the fixed system prompt, schema and check catalog.
- Effort is set explicitly; Opus 5.5 defaults to `medium`.
- The API's citations feature cannot be combined with structured outputs, so grounding uses our own verbatim match (G1), which is stricter anyway.

**Data and services**
- Postgres for papers, documents, extractions, candidates, reviews and findings.
- Private object storage for source documents, which are not redistributed.
- **Append-only, hash-chained finding history.**
- Pipeline stages run as idempotent queue workers keyed by (document hash, stage version).
- Server-rendered public site with static certificate pages. A separate reviewer console with SSO and 2FA.
- External sources: Crossref REST (including Retraction Watch data), OpenAlex, Unpaywall, Europe PMC / PMC OA, ClinicalTrials.gov API v2, and PubPeer (access terms to be confirmed).

## 13. Security, abuse, legal, ethics

- **Defamation.** The claim is arithmetic about printed numbers, never intent. US courts have dismissed defamation claims over scientific critique; Gino's claims against Data Colada were dismissed in September 2024 [G24]. UK and EU law differ. Media-law counsel and media-liability insurance are needed **before launch**. (Not legal advice.)
- **Language lint.** The renderer refuses public text containing *fraud, fabricated, fake, falsified, manipulated, misconduct*. This conflicts with the repository name; see decision 6.
- **Targeting and harassment.** Screening is systematic, by corpus, not directed at people. DOI submissions are rate-limited. There are no author rankings.
- **Doctored inputs.** Only canonical sources are used (§5).
- **Prompt injection.** The LLM only outputs locations and roles, and a component without an LLM makes every decision.
- **Copyright.** Source documents are stored privately. Pages quote only the minimum needed to verify a finding.
- **Privacy.** v1 ingests no individual participant data.

## 14. Roadmap

Phases are gated by exit criteria, not dates.

| Phase | Work | Exit criteria |
|---|---|---|
| **0. Verifier core** (no LLM) | A1–A7, B1, B2 with exact arithmetic; property tests; reference cross-checks | 0 flags on at least 10^6 generated datasets; reference disagreements all resolved |
| **1. Extraction on JATS** | Claims-graph schema, dual extraction, G1–G5, applicability gates | 0 flags on N1 after gating; extraction agreement and coverage measured on N1 and N2 |
| **2. FP machinery and private pilot** | Envelope, single-error test, defense agent, reviewer console, reply workflow; screen a few thousand PMC OA papers; review every candidate | Launch gate (§11) met for each check type to go public; legal review complete |
| **3. Public launch** | Read-only site with gated checks only; certificates; corrections log; re-run in the browser | Sustained period with no post-publication withdrawal caused by our error |
| **4. Coverage** | PDF ingestion (two independent parsers plus OCR cross-check must agree); B3 registry checks; raw-data module (impossible values, duplicated row runs in supplementary files); promote A8–A10 if they pass gates | The same gates apply to each new check |
| **5. Other integrity modules** | Text reuse and plagiarism (OA corpora plus tortured-phrase fingerprints [CLM21]); image duplication (~3.8% prevalence in [B16]); B4 nucleotide reagents; external agent submission API (CLI/MCP) with server-side re-verification | Module-specific FP gates |

## 15. Open decisions

1. **Starting corpus.** Recommended: PMC OA RCTs plus behavioral studies on integer scales. Alternatives are psychology only, or all of PMC OA.
2. **Should S1 (isolated, likely clerical) ever be public?** Recommended: no. Send the authors a private notice and publish only aggregate counts.
3. **Reply window and journal notification.** Recommended: 30 days. Notify the journal when the finding is published, not before.
4. **Reviewers.** Paid statisticians or volunteers? Named or pseudonymous on certificates?
5. **External agent submissions and leaderboards.** Recommended: not before Phase 5, and any ranking weighted by precision.
6. **Public name.** "fakeID" contradicts the no-intent language policy. Recommended: a neutral public brand.
7. **Legal entity and jurisdiction** (a nonprofit is likely). Funding and the compute budget per paper.

## 16. References

- [BH17] Brown & Heathers, "The GRIM test," *Soc Psychol Personal Sci* 8(4):363–369 (2017). doi:10.1177/1948550616673876. Preprint: https://peerj.com/preprints/2064
- [A16] Anaya, "The GRIMMER test," *PeerJ Preprints* 4:e2400v1 (2016). https://peerj.com/preprints/2400
- [H18] Heathers, Anaya, van der Zee & Brown, "Recovering data from summary statistics: SPRITE," *PeerJ Preprints* 6:e26968v1 (2018). doi:10.7287/peerj.preprints.26968v1
- [HB19] Heathers & Brown, "DEBIT: A simple consistency test for binary data" (2019). https://osf.io/5vb3u/ ; implementation: https://cran.r-project.org/package=scrutiny
- [N16] Nuijten et al., "The prevalence of statistical reporting errors in psychology (1985–2013)," *Behav Res Methods* 48:1205–1226 (2016). Validity study: https://research.tilburguniversity.edu/en/publications/the-validity-of-the-tool-statcheck-in-discovering-statistical-rep/
- [S17] Schmidt, "Sources of false positives and false negatives in the STATCHECK algorithm." https://arxiv.org/abs/1610.01010
- [C17] Carlisle, "Data fabrication and other reasons for non-random sampling in 5087 randomised, controlled trials…," *Anaesthesia* 72(8):944–952 (2017). https://pubmed.ncbi.nlm.nih.gov/28580651/
- [C21] Carlisle, "False individual patient data and zombie randomised controlled trials submitted to Anaesthesia," *Anaesthesia* 76(4):472–479 (2021). doi:10.1111/anae.15263
- [T22] Tausk, "On the incorrect use of Carlisle's method for dichotomous variables" (2022). https://arxiv.org/abs/2209.00131
- [Si13] Simonsohn, "Just Post It: The lesson from two cases of fabricated data detected by statistics alone," *Psychol Sci* 24(10):1875–1888 (2013). doi:10.1177/0956797613480366
- [Ha19] Hartgerink et al., "The value of statistical tools to detect data fabrication" (PsyArXiv, 2019). https://research-portal.uu.nl/en/publications/the-value-of-statistical-tools-to-detect-data-fabrication/
- [L19] Labbé et al., "Semi-automated fact-checking of nucleotide sequence reagents in biomedical research publications: the Seek & Blastn tool," *PLoS ONE* (2019). https://doaj.org/article/0e048a13b654491baab492ad77ad30ee
- [B16] Bik, Casadevall & Fang, "The prevalence of inappropriate image duplication in biomedical research publications," *mBio* 7(3):e00809-16 (2016). https://pmc.ncbi.nlm.nih.gov/articles/4941872
- [CLM21] Cabanac, Labbé & Magazinov, "Tortured phrases: A dubious writing style emerging in science" (2021). https://arxiv.org/abs/2107.06751
- [IS25] INSPECT-SR, a Cochrane-endorsed tool for assessing RCT trustworthiness. https://www.cochrane.org/about-us/news/new-tool-helps-researchers-spot-problematic-trials-they-distort-evidence
- [CR1] Crossref acquires and opens the Retraction Watch database (2023). https://www.crossref.org/blog/news-crossref-and-retraction-watch/
- [G24] Gino's defamation claims against Harvard and Data Colada dismissed (Sept 2024). https://reason.com/volokh/2024/09/11/prof-francesca-ginos-libel-claims-against-harvard-business-school-and-data-colada-dismissed/
- [BSP] Black Spatula Project (LLM error detection; ~10% false-alarm rate as reported via *Nature*). https://the-black-spatula-project.github.io ; https://heise.de/-10321469
- [LTS1] "Left to Solve: 90% of the 2,616 AI-Solved Open Problems Are OEIS Conjectures." https://i10x.ai/news/left-to-solve-ai-agents-open-math-problems-oeis-what-solved-means
- [LTS2] "Left to Solve: AI agents and Lean on open math problems." https://vibemathlab.com/news/left-to-solve-lean-open-problems-2026-11
