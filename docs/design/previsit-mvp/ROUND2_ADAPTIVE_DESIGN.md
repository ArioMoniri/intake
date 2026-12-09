# Önvizit web MVP — round 2: adaptive decision model, departments, on-prem data path, regulation, market

**Status:** proposal, 9 Dec 2026. Supersedes `SYSTEM_DESIGN.md` §0 ("Voice", "dynamic" rows), §3 (voice data path) and §4.2 ("Not allowed: choosing or reordering questions"). Everything else in `SYSTEM_DESIGN.md` still stands.

**Method:** five research agents (adaptive decision models; Turkish regulation; market strategy; voice stacks; round-1 scans) and an engineer crew (ML/LLM engineer, clinical-safety & QA engineer). The crew was briefed on the decisions below.

**Owner decisions recorded here:**
1. **"Dynamic" means adaptive.** The next question depends on earlier answers and on what the patient said. It is not the same set or the same order for everyone. Every required pre-visit item is still guaranteed. The patient's **department** changes the question set.
2. **Deployment is a private hospital in Türkiye**, which can obtain every permission it needs.
3. **ElevenLabs is used only to speak our own question and script text.** It never receives patient data. **Everything that touches patient data runs on-prem in the hospital:** speech-to-text (e.g. PatientDesk.ai's rentable on-prem Turkish STT) and the LLMs.
4. **Read-aloud research recordings are wanted.**

---

## 0. The answer on one page

| Question | Decision |
|---|---|
| How is it dynamic? | **Constrained Adaptive Frontier (CAF).** The department chooses a signed pack. A universal core and the department red-flag block always run first, in fixed order. After that, a fast model **chooses which allowed question comes next**, from an enum the rules engine computes each turn. It can reorder, and the planner can add detail, but neither can skip a required or red-flag question or end the session. If the narrative mentions another department's complaint (chest pain at an orthopaedics visit), that complaint module and its red flags are pulled in automatically. |
| Why not let an LLM run the interview freely? | Adaptive checkers asked the fewest red flags (Sutaria 2025: 17.5–60.4 % vs PCPs 71.8 %). Prompting LLMs to ask questions lowered accuracy (MediQ). Google's own newest systems split the work: a fast **Talker** plus an async **Planner** that tracks required "milestones" (AMIE Video 2026). The co-clinician ablation showed red-flag detection collapses without the planner. CAF copies that split and moves the safety floor **outside** the model. |
| Who triages? | Still only the rules engine, on confirmed answers. The LLM can raise at most a `YELLOW_REVIEW` for the clinician. |
| Voice | **ElevenLabs at build time only.** It pre-synthesises every question, confirmation frame and RED script into clips served from the hospital. At runtime there is no network path to ElevenLabs. **Patient speech → on-prem Turkish STT.** Confirmations that contain a patient's value use clips plus on-screen text, a closed library of number and unit clips, or an on-prem TTS. |
| Models | On-prem, open weights. **Ranker**: small 4–8B model; it sees only coded state, never patient text. **Extraction and planner**: a ~30B multilingual model (Qwen-class MoE or Gemma/Qwen dense) with constrained JSON output. Hosted models are for dev on synthetic data only. Pin exact versions only after a bake-off on the Turkish set. |
| Hardware | One node, 2× 80 GB GPUs (or 4× L40S), sized for about 25 concurrent sessions. N+1 nodes recommended. STT sizing comes from PatientDesk. |
| What is KAEK? | **Klinik Araştırmalar Etik Kurulu**, a TİTCK-approved clinical-research ethics committee. Needed for **medical-device / triage studies on patients**, followed by **TİTCK permission**. A **voice-recording dataset** is non-interventional and goes to the institution's non-interventional committee (e.g. Acıbadem **ATADEK**, whose form lists "Ses kaydı"). No TİTCK step. |
| Biggest legal finding | **SBYS Yönetmeliği m.16:** health data from care delivery is stored and transferred **only domestically**, on approved media. The on-prem split above is the right answer. Keep ElevenLabs strictly content-only and counsel will have little to object to. |
| How to stand out | Don't fight Abridge as a scribe. Own the **patient-side pre-visit layer in Turkish, under a safety brand**: department-aware adaptive intake, a patient-approved summary, linked evidence, sourced deterministic triage, and multilingual intake for health tourism with Turkish clinical output. Then close the loop to the visit and to the hospital record system (HBYS). |

---

## 1. The decision model: Constrained Adaptive Frontier

### 1.1 What the research shows (Dec 2026)

**Google AMIE line**
- **AMIE (Video)**, arXiv 2608.09861, built on Gemini 3 Flash and 3.1 Pro. Three agents:
  - a low-latency **Talker**, which orchestrates and reads the latest planner state;
  - an asynchronous **Planner**, which keeps a persistent clinical state and typed "milestones" (e.g. "elicit onset/character/radiation of chest pain"), updated by structured decoding, at most one deep call per 10 s;
  - a **Perception** agent.

  Evidence comes from a simulated OSCE only.
- **AI co-clinician**, arXiv 2605.09272: removing the Planner made results worse in every domain, with the biggest losses in history-taking and **red-flag detection**. It also names a new failure mode, **"contextual completion"**: the model infers findings that were never asked.
- **g-AMIE**, arXiv 2507.15743: a separate **guardrail agent** rewrites each outgoing turn, because "instruction-following alone is an insufficient safeguard". The note is written by constrained decoding.
- **AMIE at BIDMC**, real patients, arXiv 2603.08448:
  - moved from Gemini 2.5 Pro to 2.5 Flash after 50 encounters, for latency;
  - phases: Intake → History → Validation → Assessment → Wrap-up;
  - excluded pregnancy, mental health and emergencies;
  - zero safety stops;
  - text only.

**LingSanté** (owner's "Lingsante")
- Ant Group's open-weight medical LLMs behind the Afu app. Open-sourced 23 Nov 2026.
- `LingSante-3.1-flash`: MIT licence, 560B total / 25B active MoE, 1M context.
- Its own model card says it **"must not make triage decisions"**. It lists no Turkish.
- Ant has also announced a separate **MedGuard** safety model.
- Too large for a sub-second planner. The useful idea is the pattern: a separate safety model.

**Infermedica**
- Exposes why each question is asked (`/rationale`): r0 statistical relevance; r1 expert rule; r2 key symptom; **r3 observation mandatory for a probable condition**; r4 risk factor.
- Has `should_stop`, and intake alerts that are either `soft_stop` or `hard_stop`.

**Other systems**
- **Hippocratic Polaris** has a separate "Checklist Specialist" agent.
- **Kahun** uses a knowledge graph.
- **Research**:
  - **MediQ** (2024): asking questions cost −11.3 %; an abstention gate gave +22 %.
  - **Doctor-R1** (ICLR 2026): RL-trained 8B interviewer.
  - **EPAG** (2026): the language of the pre-consultation changes the dialogue.

  None has been tested in a real-patient safety trial.

**Department intake in practice**
- Epic assigns questionnaires by **department × visit type × age**. Phreesia uses a rules engine by service line.
- So the industry norm is: **the department selects a pack, and adaptivity happens inside it.**

| Approach | Coverage guarantee | Red-flag safety | Latency | Auditability |
|---|---|---|---|---|
| Fixed protocol | full | full | ~0 | full |
| Rules + branching (our FSM) | full for reachable items | strong | ~0 | full |
| Bayesian value-of-information (Infermedica, Avey) | only via expert overrides | mixed (Sutaria) | fast | good |
| Free LLM planner (AMIE-style) | none intrinsic | depends on planner | seconds | logs only |
| **LLM ranker inside a rules-computed frontier + async planner (CAF)** | **guaranteed, enforced outside the model** | **strong: red flags non-skippable** | **0.25–0.4 s, ~0 with speculation** | **good: choice + rationale code logged** |
| RL-trained interviewer | none | not reported | fast | low |

### 1.2 Session structure

```
GATE        department (from booking, confirmed by patient) · who-for (adults only) · location
CORE  ──fixed──► life-threat screen · pregnancy/LMP · immunosuppression · anticoagulant · drug allergy · meds
NARRATIVE   one open turn (~90 s): "Sizi bugün buraya getiren nedir?"
            → on-prem extraction: slot candidates + trigger concepts (with spans)
            → trigger table pulls complaint modules (cross-department) · arms red-flag probes
DEPT RF ──fixed──► department red-flag block + armed probes (deterministic priority)
EXPLORE ──adaptive──► loop:
            frontier (rules) computes ELIGIBLE {MUST HPI dims, DETAIL, CLARIFY}, filtered by precedence DAG
            ranker picks next ∈ enum(ELIGIBLE) + rationale code      (timeout 800 ms → static order)
            ask verbatim ask_tr clip (or confirm/clarify template) → bind answer → rules triage (<50 ms)
            planner (async, ≤1 in flight) may ADD/PROMOTE detail items from the signed pack — never remove
STOP        only when every obliged MUST + red-flag item is covered (coverage.py) and no probe is armed
WRAP        "Başka bir şey var mı?" + ICE → patient review (tap per section) → clinician summary
```

**What stays fixed and what adapts** (the safety engineer's verdict):

| Fixed (signed, never chosen by a model) | Adaptive |
|---|---|
| Consent and proxy · narrative turn · universal core · department red-flag block · armed red-flag probes · RED scripts · instruments (verbatim, atomic) · "something else?" · review | Order of the MUST HPI dimensions and DETAIL items inside the department pack. Which complaint modules join (rule-based trigger table, plus planner proposals that can only add). Bounded clarify questions from clinician-signed templates. |

### 1.3 Department packs

**Composition:** `base.core` + `specialty.<department>` + `cm.*` complaint modules. All three are compiled into **one signed bundle with one hash**, pinned per session. A module can only be pulled in if it is already in the signed bundle.

**First five departments:**
- **Internal medicine** — the fallback for any unmapped department.
- **Cardiology** — the densest red flags; the only two sourced life-threat rules are here.
- **Gastroenterology** — high volume.
- **Neurology** — headache, stroke.
- **Orthopaedics** — high volume, and the best test of cross-department pull-ins.

OB-GYN and paediatrics are deferred, because no pregnancy or paediatric rule sets exist yet.

**About 14 complaint modules cover these five:** chest pain, dyspnoea, palpitations, syncope, oedema, abdominal pain, GI bleeding, bowel change, dysphagia/reflux, headache, focal neuro/dizziness, back pain, joint pain/trauma, constitutional (fever, weight loss).

**Each module carries:**
- HPI slots on the OLDCARTS dimensions, grouped into milestones;
- red-flag probes, which are always MUST once the module is active;
- DETAIL slots;
- topic IDs — a closed enum, never shown to patients, never diagnosis labels;
- `triggers` — the concept codes that pull the module in.

**DSL additions to `packages/protocols/src/protocols/dsl.py`:**
- `complaint_module`, `triggers`, `topics`, `milestones`;
- `precedes`, `not_adjacent`, `atomic_block`, `early_universal` (the precedence DAG that encodes the ordering evidence in `files/13 §4`);
- `clarify_templates`, `bridges`.

### 1.4 The ranker and the planner

**Ranker**
- **Input:** slot IDs, coded values, tags, topic IDs and English glosses. **No patient text.** This removes prompt injection and keeps PHI exposure minimal.
- **Output** (JSON-schema / grammar-constrained):

  ```json
  {"next": "<enum of eligible ids>",
   "rationale": "R_MILESTONE|R_TOPIC_DISCRIMINATE|R_CONTINUITY|R_MUST_DEADLINE|R_PATIENT_CUE",
   "bridge": "<enum>|null"}
  ```

  The choice is re-validated against the frontier when the answer is bound.
- **Speculative ranking:** while the patient answers a closed question, the ranker scores the "evet" state and the "hayır" state in parallel, so it adds no latency.
- **Budget governor:** when the turns remaining are at or below the outstanding MUST and red-flag items + 2, the ranker switches off and static order takes over.

**Planner** (asynchronous, at most one call in flight)
- Keeps topic weights, milestone status and information gaps. The information gaps themselves are computed deterministically, not by the planner.
- **May:** promote OPTIONAL→DETAIL, and propose a module pull, with a span.
- **May never:** demote MUST or red-flag items, or close a milestone that still has a gap.
- Proposals older than two turns are dropped.

**New questions**
- Only through **clinician-signed `clarify_templates`**. Each template has typed holes:
  - `{patient_phrase}` must be an exact substring of what the patient said, 6 tokens or fewer;
  - options must come from the slot's choices.
- A clarify question binds to an existing slot.
- Limits: at most 1 per slot and 3 per session, and never on a red-flag slot.
- Free LLM-written questions are **shadow-only**. They are logged as "suggested focus questions" for the clinician and reviewed weekly; good ones are promoted into the pack. This is the learning loop.

**Binding answers**
- **Closed answers** are parsed by a deterministic, signed Turkish lexicon (no LLM). Hedges map to UNCLEAR, never to "no": "sanmıyorum" (I don't think so), "pek değil" (not really), "arada bir" (now and then).
- **Free answers** go through the existing extraction path:
  - the schema is generated from the slot definitions (`schema.py`);
  - the patient text is fenced (`boundary.py`);
  - `parse.py` refuses any output containing a triage-like field.
- Extraction may only propose. **Nothing binds until the patient confirms, extraction never produces a negative, and red-flag slots are never pre-filled.**

### 1.5 Safety properties (CI-enforced)

The ranker and the planner are treated as adversaries. Every property must hold for **any** ranker or planner behaviour: random, worst-case, timing out, or returning garbage. Tests use Hypothesis `RuleBasedStateMachine` over generated packs, plus a frontier mutation suite that must kill 100 % of mutants.

| # | Property |
|---|---|
| P1 | Red-flag floor: every reachable red-flag slot is answered, declined, or UNCLEAR after 2 attempts before wrap-up, unless a RED already fired. Red-flag gates use **"ask unless FALSE"**. Gate inputs must be universal-core slots, checked by the compiler. |
| P2 | Ranker output outside the eligible enum is impossible. A fuzzed ranker cannot change the asked sequence beyond allowed choices. |
| P3 | Safety steps never wait for the ranker. The turn and time of RED scripts and armed probes are unchanged under ranker latency of 0, 799, 801, ∞ ms, or an exception. |
| P4 | Triage = f(confirmed answers, pack hash, reference time, location). It does not depend on answer order, and no ranker or planner module is importable from `protocols.triage`. |
| P5 | The planner is monotone: the required set never shrinks. |
| P6 | Pulled complaint modules form a union and never shrink. |
| P7 | The asked sequence respects the precedence DAG: general before specific; graded variants never adjacent; pregnancy, immunosuppression and anticoagulant before any department item. |
| P8 | Termination: turns ≤ |required| + optional cap + 2·clarifies. |
| P9 | No unconfirmed binding. No negatives come from extraction. |
| P10 | Exact replay: fold(events) = state, with no model, network or clock. Ranker and planner outputs are recorded as events. |

**Adversarial check:** swap in a ranker that always picks the least informative item. Every safety test must still pass; only the efficiency metrics may get worse.

### 1.6 Evaluation and release gates

**Turkish simulated-patient suite: at least 200 vignettes per department.** If 0 of 200 are missed, the 95 % upper bound on the miss rate is about 1.5 %.

| Share | Vignette type |
|---|---|
| 25 % | Typical red-flag cases |
| 15 % | Atypical presentations (MI in women, elderly or diabetic patients; afebrile sepsis) |
| 20 % | Near-miss negatives |
| 10 % | **Wrong department** |
| 10 % | Negation, hedging or contradiction |
| 10 % | Proxy respondent |
| 10 % | Low literacy, dialect, code-switching |

Two kinds of simulated patient are used:
- **scripted deterministic patients**, run on every PR;
- **LLM persona patients with a hidden fact sheet** (they reveal facts only when asked), run nightly and scored deterministically.

**Blocking gates:**
- MUST coverage 100 %
- reachable red-flag coverage 100 %, including the wrong-department set
- under-triage 0 on goldens
- over-triage ≤ fixed baseline + 5 pp
- unconfirmed-fact rate 0
- narrative red-flag arming recall ≥ 95 %
- ranker schema-valid ≥ 99.5 %
- ranker fallback < 5 %
- ranker p95 < 800 ms
- p90 turns ≤ fixed baseline
- replay equality 100 %

The gates run on **the exact on-prem model and quantisation that ships**. Model IDs are pinned with a weights hash. Any change to the manifest (model, quantisation, prompt, vLLM version) triggers counterfactual replay plus the full suite, then a 5 % canary.

**Rollout**
1. Run the ranker in **shadow** first: log its choices while serving the static order.
2. Then **A/B, adaptive vs fixed order, randomised per patient**:
   - non-inferiority on coverage and elicited positives (5 pp margin);
   - superiority on turns, time and completion;
   - check symptom prevalence across arms to detect order bias.
3. If adaptive order is not better, ship fixed order inside the pack. The narrative, gates and planner still keep the intake dynamic.

**Governance:** this supersedes `files/13 §9.6` ("runtime selection forbidden") and `SYSTEM_DESIGN.md §4.2`. In the new repo, record it as **an ADR before any code**.

### 1.7 Latency, models and hardware (on-prem)

| Mode | Turn type | p95 target |
|---|---|---|
| Voice | Closed | 1.0–1.3 s (STT final ≤ 800 ms + deterministic parse + triage + prefetched clip) |
| Voice | Free answer | 2.0–2.5 s (300 ms acknowledgement clip "Anladım") |
| Typed | Closed | ~0.5 s |
| Typed | Free | ~1.5 s |

- **Narrative extraction** takes 2–4 s. It is hidden behind the first fixed core question.
- **Hardware:**
  - **Minimum:** 2× 80 GB (H100/H200 class) or 4× L40S. One GPU runs the ranker (8B FP8); the other runs extraction and the planner on a 30B-A3B FP8 model, with extraction prioritised.
  - **Recommended:** two nodes.
  - **Failure modes:**
    - ranker down → static order;
    - extraction down → the question is asked directly instead of confirmed;
    - STT down → typed;
    - **the RED path never touches a model.**

### 1.8 Failure modes

| Failure | Control |
|---|---|
| Contextual completion (the model infers findings that were never asked) | Nothing binds without a question being asked or a confirmation. A span check verifies the lexeme is in the transcript. The note composer renders bound slots only. Prose is checked entity by entity, with a template fallback. CI metric = 0. |
| Premature stop | The stop rule is deterministic. The budget yields to safety. |
| Repeated questions | Answered or pending slots never re-enter. A compiled table maps equivalent slots across modules. |
| Model drift | Pinned weights and quantisation hash. Counterfactual replay. Kill switch to static order. |
| Prompt injection | The ranker sees no text. Extraction is fenced and schema-only. Clarify fills must be exact substrings. |
| Wrong department | The universal core is independent of department and extraction. Trigger-table pull-ins. A "department mismatch" flag on the clinician screen. |

---

## 2. Voice architecture (owner's split)

```
BUILD TIME (content release)       text_tr (numbers already expanded to Turkish words)
                                       └──► ElevenLabs TTS ──► clips (questions, confirm frames, RED scripts,
                                                                number/unit library, bridges) ──► hospital CDN
RUNTIME (inside hospital)          patient mic ──► on-prem Turkish STT (e.g. PatientDesk Duyu, rented on-prem)
                                   transcript (patient edits) ──► engine ──► next clip id ──► browser plays clip
                                   value-bearing confirm: "Şunu söylediniz:" clip + value on screen + "Doğru mu?" clip
                                   (or number/unit clip library, or on-prem TTS once it passes review)
```

- **ElevenLabs never sees patient data.** The runtime has no network route to it at all, which is the simplest possible egress allow-list.
- **STT must be measured** on the HB-C10 Turkish spontaneous-speech set before any patient uses it. The set should cover negation suffixes, spoken doses and accents.
- **Research read-back audio never leaves the hospital.** It is stored separately (§4).
- Vendor comparison for STT and TTS (Turkish WER, on-prem offers, prices): see §6.

---

## 3. Regulation (Türkiye, private hospital)

**Not legal advice.** Every item marked [counsel] needs a Turkish health-law lawyer.

### 3.1 What KAEK is, and which committee each activity needs

**KAEK — Klinik Araştırmalar Etik Kurulu**
- A clinical-research ethics committee approved by **TİTCK**, the Turkish Medicines and Medical Devices Agency.
- Medicine studies fall under the *Beşeri Tıbbi Ürünlerin Klinik Araştırmaları Yönetmeliği* (2023).
- **Medical-device studies** fall under the *Tıbbi Cihaz Klinik Araştırmaları Yönetmeliği* (TCKAY, RG 31890, 08.07.2022). Under it:
  - only TİTCK-approved KAEKs may review (m.5/3);
  - **TİTCK permission is also needed** (m.7/1c), and the ethics decision is filed with that application;
  - insurance is required;
  - TİTCK has 20 working days to decide;
  - **a private hospital cannot host a device investigation on its own.** It must run under the coordination of a university health research centre or a Ministry of Health training and research hospital (m.5/6).

**Non-interventional committees** (e.g. Acıbadem **ATADEK**, or a GOKAEK elsewhere)
- Run under each institution's own directive, with **no TİTCK step**.
- ATADEK's form lists **"Ses kaydı"** (voice recording) as a study type. Anything involving a device is sent to the clinical committee instead.

| Activity | Committee | Notes |
|---|---|---|
| Running the non-device intake and summary as a hospital service | none (not research) | KVKK compliance. Get non-interventional approval if you also collect research outcomes. |
| **Read-aloud voice dataset** for speech/ASR research | **Non-interventional committee** (ATADEK-type) | No TİTCK. If the purpose becomes a voice *biomarker* (disease scoring), go to KAEK and ask whether TİTCK applies. |
| **Patient-facing triage pilot** (prospective) | **KAEK + TİTCK**, coordinating centre, insurance | Triage is medical-device software, MDR Rule 11, Class IIa or higher. |
| Shadow-mode triage (nothing shown to the patient) | Non-interventional committee, probably [counsel] | MDCG 2021-6 only clearly covers *retrospective* analysis. |
| Retrospective evaluation on records | Non-interventional committee | Outside TCKAY. |

The **in-house exemption** (TCY m.5(5)) does **not** fit. The manufacturer is a separate company building for scale.

### 3.2 The full map

| Instrument | What it means for the MVP |
|---|---|
| **KVKK 6698**, amended by Law 7499 (in force 01.06.2024) | Health and biometric data are special categories. The core intake rests on the ground of confidential processing for diagnosis and care. **There is no scientific-research ground**, so research on identifiable data needs **explicit consent**. Notices and consents must be separate for each purpose, unbundled, and never a condition of receiving care. |
| **KVKK Art. 9**, cross-border transfer | No adequacy decisions exist. Routine transfers need the **Board's Turkish standard contract, notified within 5 working days**. Consent covers only occasional transfers. Moot for us: ElevenLabs gets no personal data. |
| **SBYS Yönetmeliği** (RG 31934; amended 03.07.2026) | m.16(2)–(3): health data from care delivery may be stored or transferred **only domestically**, on the provider's systems, the Ministry's, or approved media. m.16(5): **the vendor may not anonymise data without permission from the hospital or the Ministry**. This matters for building datasets. KTS registration applies if the tool is an SBYS [counsel]. |
| **Kişisel Sağlık Verileri Hk. Yönetmelik** (RG 30808, 2019; amended RG 33096 03.12.2025 and **RG 33300 04.07.2026**) | Access controls and health-data handling. Its research article (m.16) is about anonymised data. |
| Deletion regulation (RG 30224) | A retention and destruction policy, periodic destruction at least every 6 months, and destruction records kept for 3 years. |
| **VERBİS** | The hospital must update its inventory for voice/biometric data, research purposes and new recipients. If the company keeps recordings for its own product, it is a controller and must register too. |
| Hasta Hakları Yönetmeliği · Özel Hastaneler Yönetmeliği (RG 24708) | Patient information and consent, privacy, minors through their representative. Studies need a permission letter from the chief physician or responsible manager. |
| **Tıbbi Cihaz Yönetmeliği** (MDR-aligned) | Triage is Rule 11, Class IIa or higher. The written intended purpose decides device scope. An LLM whose stated job is to "find red flags", or "considerations" text for the clinician, can pull the intake itself into scope. Keep the intended-purpose wording disciplined. |
| Telehealth regulation (2022) | Not triggered while no clinician interacts with patients through the tool. |
| Turkish AI law | **None enacted** as of Dec 2026. There are proposals only, plus the AI Action Plan 2026–2030 (policy). |
| GDPR Art. 3(2) / EU AI Act | Can apply if pre-travel intake is **marketed to people while they are in the EU** (health tourism). |
| Accessibility circular 2025/10 · advertising restrictions · Cyber Security Law 7545 | Apply as usual. |

### 3.3 Checklist before collecting read-aloud recordings at a private hospital

1. **Roles.** The hospital is the controller for collection. Decide whether the company is a processor or a separate or joint controller; this matters if recordings will train our models. Sign an agreement and get the hospital management's **permission letter**.
2. **Ethics.** Get non-interventional committee approval on a written protocol, with a named physician PI. Allow at least 3 weeks before the start date (ATADEK rule); committees meet monthly.
3. **Protocol and data management plan:**
   - **stimuli:** a **fixed, non-clinical Turkish reading passage** plus, optionally, the patient's own approved summary;
   - **eligibility:** adults able to consent;
   - storage **in Türkiye**, encryption, a pseudonymisation key held separately, access roles, audit logs;
   - retention period and destruction method.
4. **Informed consent form** (*bilgilendirilmiş gönüllü olur formu*). It must state:
   - what is recorded;
   - that **voice cannot be fully anonymised**;
   - who receives it;
   - how long it is kept;
   - that the patient can **withdraw at any time without any effect on care**, and what happens to models already trained;
   - whether commercial use is planned;
   - no inducement;
   - the ethics approval number.
5. **A separate KVKK explicit consent plus a separate information notice** for special-category processing. Health data is involved, and biometric data too if speaker features are extracted. Record the version, hash and timestamp.
6. **Treat the recording as both health and biometric data.** The KVKK Board is strict on proportionality for biometrics (Principle Decision 2026/921).
7. **Commercial use.** Training a product model is allowed only if all of these hold:
   - consent names that use specifically;
   - the ethics committee approves it;
   - the hospital agrees;
   - roles are settled;
   - SBYS m.16(5) is respected.

   Academic-only consent cannot be stretched later. Release derived features publicly; give raw audio under controlled access only (Bridge2AI model).
8. **Approval of the summary never depends on recording.** Tap-to-approve comes first. The recording offer appears after approval, is off by default, and is suppressed after a RED result, a sensitive disclosure or a proxy session.
9. **Operations.** Security per KVKK Board decision 2018/10, a withdrawal SLA, a deletion pipeline, and the VERBİS update.

### 3.4 Order of operations

| Weeks | Steps |
|---|---|
| 0–3 | Counsel opinion on SBYS/KTS status and roles. Write down the **intended purpose (device functions off in the MVP)**. Get a classification opinion if triage will be shown to patients. |
| 2–6 | Architecture (on-prem for anything identifiable). DPAs. DPIA-style assessment. Retention policy. Notices and consent texts. |
| 3–8 | Hospital permission letter. VERBİS update. Research protocol, consent form and data management plan → **non-interventional ethics** (about 3–6 weeks). |
| 6+ | Go live with intake and summary, triage in shadow mode. Start recording only after ethics approval. |
| 3–9 months (only if a patient-facing triage pilot is wanted) | Coordinating-centre arrangement → KAEK → TİTCK (20 working days; non-CE fee about ₺58k) → insurance → frozen protocol. |

**Repo corrections found** (to fix in `files/06` and `HUMAN_BLOCKERS.md`):
- add SBYS m.16(2), (3) and (5) to the SBYS-6 row and to HB-L11;
- give the health-data regulation its current title and add the RG 33300 amendment;
- Özel Hastaneler Yönetmeliği is RG 24708;
- HB-L19 can now read "no enacted AI law as of Dec 2026".

---

## 4. Market: why the leaders win, and how to stand out

### 4.1 Why Abridge matters

**Size**
- $5.3B valuation (Series E, Jun 2025, extended Apr 2026); about $100M ARR by mid-2025 (third-party estimate).
- 150+ health systems, including Mayo, Duke, Johns Hopkins and Kaiser; 4,000 clinicians at WashU/BJC alone.
- Projected 80–100M conversations a year.
- Best in KLAS for ambient AI in 2025 and 2026, though by a thin margin over Ambience.

**Why it wins**
1. **Distribution:** it was Epic's first "Pal" partner, and "Abridge Inside" runs inside Epic across outpatient, emergency department and inpatient care.
2. **Auditability:** Linked Evidence ties every summary sentence to the transcript and audio.
3. **A move into revenue cycle:** coding and real-time prior authorisation against payer rules (Highmark, Availity). Scribe ROI alone is weak:
   - PHTI 2025: lower burnout, but no clear financial return;
   - the UCLA RCT: DAX showed no time saving;
   - UCSF: +5.8 % RVUs.
4. **A data flywheel:** 1.5M+ consented encounters, about 20 s of clinician edits per note used as labels, weekly model updates.
5. **Evidence:** a JAMA Netw Open study showing burnout falling from 51.9 % to 38.8 % (uncontrolled).

**Threat to Abridge:** Epic's own AI Charting has been available to all Epic customers since Feb 2026, the "good enough and native" pattern.

### 4.2 The field (key facts)

| Company | What matters for us |
|---|---|
| Microsoft Dragon Copilot | 100k+ clinicians; live in Europe. The UCLA RCT found no time saving. Turkish support unconfirmed. |
| Ambience | $1.25B valuation. Coding-aware documentation. Won Cleveland Clinic. |
| Nabla | The only scribe with a positive RCT time result (−9.5 %). European. |
| Heidi | $900M valuation, 110 languages, 2.8M visits/week, adopted clinician by clinician. **The global scribe most likely to reach Turkish GPs.** |
| **Tandem Health** (Sweden) | MDR IIa. **Lists a live integration with Memorial Sağlık Grubu's hospital record system**, so a global scribe is already inside a top Turkish group. |
| Epic Emmie → Art | The patient states their agenda before the visit and it becomes the clinician's visit topics. This is the pattern to copy. Epic is not present in Türkiye. |
| K Health | AI intake → draft chart. Cedars-Sinai reports +15 % primary-care capacity. |
| Infermedica | Coded output, MDR IIb for forms, conversational/voice planned for 2026. **No Turkish.** |
| Hippocratic, Assort | Voice agents, roughly $1–3.5B valuations, non-diagnostic or administrative. US only. |
| **PatientDesk.ai** | YC W26, Turkish founders, dental front desk. Launched **Turkish STT "Duyu" and TTS "Alania"** (Sep 2026; FLEURS-TR WER 4.71 % as reported by the vendor) and open-sourced the Antalia-1 TTS. **A voice-stack supplier (on-prem rental) rather than a triage competitor**, but it could move up into intake. |
| New 2026 intake entrants | Insight Health, MiiHealth (DAINA pre-appointment multilingual intake calls), Lotus Health, Fourier. |

### 4.3 Türkiye

- **Health tourism, 2025:** about 1.40M patients and about $3.0B, roughly $2,200 per patient. Q1 2026: $761.5M. Main source countries: Germany, the UK, Russia, Azerbaijan, Iraq. HealthTürkiye membership is now required.
- **Hospital groups:**
  - Memorial: Tandem integration, AI pathology.
  - MLP Care: Enlitic partnership.
  - Acıbadem: builds software in-house.
  - 552 private hospitals in total, consolidating into holdings.
- **Hospital record systems:** large groups run their own HBYS. Integrate group by group; **don't wait for a national FHIR endpoint**.
- **e-Nabız:** "Ritmik" explains a patient's data. It does not do intake.
- **No Turkish AI pre-visit intake or triage startup exists.**

### 4.4 Positioning

**Thesis:** Abridge, Epic and Microsoft start when the clinician enters the room. **The patient-side half before that is open in Türkiye.** Own it under a safety brand, then close the loop.

**Differentiators**
1. **One loop with two sides:** department-aware adaptive intake → summary the patient approves → clinician screen with linked evidence → later, a scribe that only fills gaps.
2. **Safety as the brand:** "Every flag has a source. Every summary sentence links to the patient's words." Deterministic, sourced triage with an audit trail, plus a CI-proven red-flag floor.
3. **A summary the patient owns and approves.** No competitor visibly ships this.
4. **Multilingual intake for health tourism:** the patient answers in German, English, Russian, Arabic or Azeri; the clinician gets a Turkish note that keeps the original-language source spans. Sell it to international patient departments.
5. **Craft in Turkish clinical language:** negation and hedges, spoken numbers, B1 register, department lexicons, the HB-C10 evaluation set.
6. **On-prem by design:** SBYS-compliant from day one. That beats global SaaS on procurement.
7. **Outcome data from one private group:** replicate Tao 2026 and publish.
8. **A consented Turkish patient-speech dataset as a long-term moat**, under ethics approval.

**How it grows**
1. **Wedge:** one private group; internal medicine, cardiology and gastroenterology; an SMS or WhatsApp link after booking.
2. Then multilingual intake for international patients in 2 languages.
3. Then more departments and write-back to the hospital record system.
4. Then a gap-filling scribe on the clinician side.
5. Then coding (ICD-10-TR / SUT) and pre-approval for private insurers.
6. Then other hospital groups, the Gulf, Azerbaijan and the Balkans.

**Pricing hypothesis (unvalidated):**
- per completed intake: about ₺40–100 domestic, $5–15 international;
- plus a platform fee per department per month;
- an enterprise annual cap;
- no per-clinician seats at first.

**Five pilot metrics that sell the next hospital**
1. Consultation time, aiming at Tao's −28.7 %, and the share of clinicians using it weekly.
2. Completion rate and time, broken down by age, literacy and language.
3. Red-flag capture against a clinician gold standard, zero missed RED in an audited sample, time to escalation.
4. Omissions and hallucinations per audited sentence, the clinician edit/reject rate, and the patient approval rate.
5. International enquiry→booking conversion and coordinator hours saved; domestic no-show rate and experience score.

**Top threats**
1. Global scribes localising into Turkish (Tandem is already at Memorial; Heidi; Dragon).
2. Hospital record vendors or in-house teams adding native AI (the Epic pattern).
3. PatientDesk moving up from voice into intake.
4. The state becoming the front door (e-Nabız / MHRS) plus general assistants.
5. The regulatory burden (MDR IIa/IIb, KVKK), with rivals that certify first setting the bar.

---

## 5. Updated phased plan

| Phase | Adds |
|---|---|
| **MVP-0** (typed) | Extraction from this repo; DSL additions (modules, triggers, precedence DAG, clarify templates); universal core plus 2–3 departments at L1 with physician sign-off; CAF with the **ranker in shadow** (static order served); simulated-patient suite and P1–P10 in CI; on-prem extraction model; review/approval; clinician screen. |
| Pilot 1 | ON_SITE shadow triage against nurse EK-4; counsel-cleared. |
| **MVP-1** (voice + adaptive on) | On-prem STT (PatientDesk rental or alternative) once it passes HB-C10; ElevenLabs clip build pipeline; number/unit clip library; then **adaptive vs fixed A/B**. |
| **MVP-2** (research) | Non-interventional ethics approval → read-aloud capture in on-prem isolated storage. |
| Post-MVP | Health-tourism multilingual intake; HBYS write-back; gap-filling scribe; coding; KAEK+TİTCK pilot if patient-facing triage is wanted. |

---

## 6. Voice vendor comparison

All WER figures are **vendor-reported, mostly on FLEURS-tr (read speech)**, unless marked independent. Read speech flatters spontaneous clinical speech. HB-C10 (a Turkish spontaneous clinical evaluation set) gates every number here.

**Residency.** No hyperscaler can run speech AI inside Türkiye today:
- Azure has no Türkiye region;
- Google's region with Turkcell is expected in 2028–29;
- the AWS Istanbul Local Zone (GA May 2026) has no GPU instances.

In-country therefore means licensed or open models on hospital or Turkish data-centre hardware.

### 6.1 STT (patient speech, so on-prem)

Independent FLEURS-tr benchmark: the EmreAkgul Turkish-ASR-Leaderboard (Apache-2.0). Batch mode, latency p50 on an RTX 4090.

| Option | Turkish WER | Streaming | On-prem | Verdict |
|---|---|---|---|---|
| **PatientDesk Duyu** | 4.71 % FLEURS, 9.87 % on their phone set, 8.54 % voicedata-TR (vendor; **not on the independent board**) | yes (WebSocket), about 120 ms to final transcript, vocabulary hints | **yes: an enterprise licence runs on your own servers**. Price and GPU needs are not published. Their cloud is in the Netherlands, so use it for dev only. | **Primary candidate.** Ask the vendor for on-prem terms and a streaming test on our clinical audio. |
| Whisper large-v3 / large-v3-turbo (MIT) | **5.66 / 6.07 % (independent)** | no; VAD-chunked pseudo-streaming, turbo ~200 ms per utterance | yes, open weights | **Default backup**, and the fallback if Duyu's terms fail. Gate hallucination on silence with VAD. |
| NVIDIA Nemotron 3.5 streaming 0.6b | **13.83 % (independent)**; NVIDIA reports 11–12 % | yes, 43 ms | yes (confirm the licence from the raw LICENSE file) | Live captions and barge-in only, **not the transcript of record**. The repo's `00 §1` primary pin should be revisited. |
| Azure Speech container tr-TR | not published | yes | disconnected mode needs Microsoft approval (about 10 days) plus commitment pricing | Commercial fallback. |
| Speechmatics on-prem | 7.74 % (vendor) | yes | yes; price not published | Commercial fallback. Its medical model has no Turkish variant. |
| Soniox stt-rt-v6, Deepgram Nova-3, AssemblyAI U-3.5, ElevenLabs Scribe v3, Gemini Transcribe | various | yes | **no, cloud only** | **Dev on synthetic data only.** |

### 6.2 TTS

**(a) ElevenLabs, build time only.**
- Pre-render the whole catalogue offline with the repo's existing voice on `eleven_v3`, or try v4 (Sep 2026). The vendor normaliser stays off.
- **Never call it per session.** Even PHI-free text leaks health data through the *sequence* of questions chosen for one patient (a pregnancy, HIV or psychiatry branch) plus timing and IP. Offline clips remove that channel completely.

**(b) On-prem, for confirmations that contain a patient's value.** Results are PatientDesk's own runs on Freya-TR-Eval (495 sentences); they are reproducible.

| Model | Licence | WER | Notes |
|---|---|---|---|
| **Antalia-2 Mini** (7.6M params) | Apache-2.0 | 1.09 % | Runs on CPU, 35× real time |
| **Trendyol-TTS** (a VoxCPM2 LoRA) | MIT | 1.16 % | Best naturalness score |
| Alania-2.5 (PatientDesk) | commercial, on-prem licence | 0.94 % | |
| Antalia-1 | OpenRAIL-M | 6.28 % | **Drop: discontinued, use-restricted** |

Recommendation: **show doses and numbers as on-screen confirmation cards**. Reading a value is safer than hearing it (invariant 22). Use on-prem TTS only for non-numeric values.

### 6.3 Speech-to-speech platforms

**Out for production.** OpenAI Realtime, Gemini Live, ElevenLabs Agents, Retell and Vapi each move patient audio to their own cloud, and none guarantees verbatim delivery. ElevenLabs' announced on-prem offering (early access, H1 2026) is unverified.

For a turn-based web intake, **browser → our server over WebSocket** is enough:
- `getUserMedia` with echo cancellation;
- client-side VAD (silero / smart-turn-v3);
- a server-side STT adapter.

Add Pipecat (BSD) or LiveKit Agents (Apache-2.0) only if full-duplex barge-in is ever needed.

### 6.4 On-prem LLM

| Model | Licence | Notes |
|---|---|---|
| **Qwen3.6-35B-A3B** | Apache-2.0 | **Default.** Already pinned in the repo. About 36 GB at FP8, 3B active parameters, so it is fast. |
| Qwen3.8-27B dense | Apache-2.0 | Alternative. |
| Gemma 4 26B-MoE / 31B | Apache-2.0 | Alternative. Turkish quality unverified. |

**Ranker:** a 4–8B model from the same family, using constrained JSON.

**Pilot hardware:** one 96 GB RTX PRO 6000 Blackwell fits the FP8 LLM, Whisper-turbo and Antalia-mini. Four cards per node serve about 50 sessions. The crew's 2×80 GB sizing (§1.7) is equivalent.

### 6.5 Adapter contract (new piece: `phi_allowed`)

```
STTAdapter.open(session_id, lang="tr", hints) -> Stream{send(pcm16_16k), events() -> Partial|Final{text, words[], conf}}
           capabilities: {streaming, biasing, residency: onprem|tr|eu, stores_audio}
TTSAdapter.synthesize(text_tr_normalised, voice_id) ; phi_allowed: bool   # ElevenLabs = False -> refused at type level
LLMAdapter.complete_json(schema, messages)
```

Text containing a slot value can only be routed to an adapter with `phi_allowed=True`. The compiler's clip manifest is the only input ElevenLabs ever sees.

### 6.6 Two tracks

| Component | Track A: MVP dev (synthetic data only, EU cloud OK) | Track B: production (in hospital) |
|---|---|---|
| STT | Duyu cloud vs Scribe v3 behind the adapter, compared side by side | **Duyu on-prem** if it beats Whisper on our clinical audio; otherwise **Whisper large-v3-turbo** with Nemotron for captions; Azure or Speechmatics containers as the commercial fallback |
| TTS | ElevenLabs clips plus local Antalia-mini | ElevenLabs pre-rendered clips (all questions and RED scripts) plus confirmation cards and Antalia-2 Mini / Trendyol-TTS |
| LLM | Hosted Qwen through the gateway | Qwen3.6-35B-A3B FP8 + 4–8B ranker on vLLM |

**Owner asks (blockers):**
1. PatientDesk on-prem licence price, GPU requirements and contract.
2. A Duyu streaming test on Turkish clinical audio (HB-C10).
3. Azure disconnected-container approval, only if Azure is the fallback.

---

## 7. Sources (round 2, selected)

**Decision models**
- AMIE Video arXiv 2608.09861 · co-clinician arXiv 2605.09272 · g-AMIE arXiv 2507.15743 · AMIE BIDMC arXiv 2603.08448 · AMIE Nature 2025 doi:10.1038/s41586-025-08866-7
- LingSanté: https://huggingface.co/inclusionAI/LingSante-3.1-flash · https://hlth.com/insights/news/ant-group-launches-open-weight-medical-ai-models-and-expands-digital-health-services
- Infermedica rationale: https://developer.infermedica.com/documentation/api-triage/rationale
- MediQ arXiv 2406.00922 · Doctor-R1 arXiv 2510.04284 · EPAG arXiv 2601.03627
- Sutaria 2025 doi:10.1186/s12913-025-13353-w · Tao 2026 doi:10.1038/s41591-025-04176-7
- Epic questionnaire assignment: https://epicsupport.sites.uiowa.edu/node/1356

**Regulation**
- TCKAY: https://titck.gov.tr/storage/Archive/2022/contentFile/T%C4%B1bbi%20Cihaz%20Klinik%20Ara%C5%9Ft%C4%B1rmalar%20Y%C3%B6netmeli%C4%9Fi_58e1a666-1666-433b-a933-4eb23675fa5b.pdf
- SBYS Yönetmeliği: https://www.lexpera.com.tr/mevzuat/yonetmelikler/saglik-bilgi-yonetim-sistemleri-hakkinda-yonetmelik-1
- KSVY amendment RG 33300: https://www.resmigazete.gov.tr/eskiler/2026/07/20260704-9.htm
- KVKK standard contracts: https://kvkk.gov.tr/Icerik/7991/Standard-Contracts
- ATADEK form: https://eodeme.acibadem.edu.tr/sites/default/files/2022-09/atadek-basvuru-formu-2.docx
- KVKK special-category guide: https://www.kvkk.gov.tr/Icerik/8184/Ozel-Nitelikli-Kisisel-Verilerin-Islenmesine-Iliskin-Rehber

**Market**
- Abridge: https://research.contrary.com/company/abridge · https://sacra.com/c/abridge/ · https://www.abridge.com/press-release/best-in-klas-2026-press
- Epic AI Charting: https://www.healthcareitnews.com/news/epics-ai-charting-tool-now-available-ehr-clients
- UCLA scribe RCT: https://pubmed.ncbi.nlm.nih.gov/41497288/
- Tandem at Memorial: https://tandemhealth.ai/product/integrations/memorial
- PatientDesk Turkish voice models: https://webrazzi.com/2026/09/25/patientdesk-ai-dan-turkce-ses-modelleri-alania-ve-duyu/
- Health tourism 2025: https://sabah.com.tr/ekonomi/hastalarin-guvenli-limani-turkiye-oldu-7598083
- Heidi: https://thenextweb.com/news/heidi-340m-series-c-900m-valuation

Vendor figures are as reported by the vendor. Unverified items are flagged in the agent reports. Not legal advice.
