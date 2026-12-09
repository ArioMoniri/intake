# Önvizit web MVP: dynamic pre-visit history and deterministic triage — system design

> **Superseded in part by [`ROUND2_ADAPTIVE_DESIGN.md`](ROUND2_ADAPTIVE_DESIGN.md):**
> - Questions are now chosen adaptively inside a rules-computed frontier (CAF), with department packs. This replaces §4.2.
> - Patient speech and all LLMs now run on-prem. ElevenLabs is used only for build-time TTS of question text. This replaces the browser→Scribe path in §3 and §0.
>
> The rest of this document still stands.

**Status:** proposal (research + design), 9 Dec 2026. Not an ADR. Nothing in this document changes the behaviour of this repo.
**Scope asked for:** a web app (no native app) that only (1) takes a dynamic, up-to-date pre-visit history by voice or typing, (2) triages deterministically, (3) shows a clinician-ready summary on screen (EHR send comes later), and (4) optionally collects consented voice for research. It will start on a new branch or repo, using this repo as its foundation.
**Method:** a structural analysis of this repo; two research scans (literature and regulation, competitors); three independent reviews (staff engineer, clinician panel of an emergency and a family physician, patient UX/QA tester). Their conclusions are merged below. Where they disagreed, the decision and the reason are stated.

> **Owner decision recorded for the MVP:** the self-hosted, open-weights-only rule (CLAUDE.md invariant 19, `residency_tr`-only) **does not apply to the new MVP**. ElevenLabs and a hosted LLM are allowed. They sit behind adapter interfaces so that a later move to self-hosting only replaces an adapter. Compliance items that follow from this decision are listed in §9.

---

## 0. The answer in one page

| Question | Decision |
|---|---|
| What makes it "dynamic"? | **The content is dynamic, the runtime is deterministic.** Protocol packs are versioned, signed and hot-activated without a deploy. Within a session, the next question is chosen by a deterministic frontier FSM. An LLM only *pre-fills* answers from the patient's free narrative, and the patient confirms each one with a tap, so redundant questions disappear. The LLM never chooses the order and never triages. |
| What makes it "up to date"? | A content pipeline: a `protocol-content` repo, then physician authoring plus an independent physician review, golden tests with near-miss negatives, signing, canary, then active. A guideline-watch job, a 12-month review cadence, and a weekly review of near-misses and dismissed RED results. Every session is pinned to a `pack_hash`, which is printed on the summary. |
| Who triages? | Only the rules engine (`packages/protocols/triage`): three-valued logic, the maximum level wins, verbatim RED scripts. LLM output can reach at most `YELLOW_REVIEW`, and only for the clinician. |
| Voice? | **ElevenLabs is the voice provider. Use its building blocks, not ElevenLabs Agents.** The browser streams the microphone straight to **Scribe realtime** using a single-use token minted by our API, so we never receive audio and run no voice server. The patient sees the transcript, can edit it, and it enters the same pipeline as typed text. **Flash v2.5 / v3 TTS pre-synthesises** every scripted question and RED script at content release, and those clips are served from our CDN. Runtime Flash is used only for confirmations that include a value. Agents would hand the turn loop to an LLM, and then nothing could guarantee verbatim questions or RED scripts. Typed answers are always one tap away. |
| Patient approval? | **By tap, section by section.** Not by reading aloud. Reading fluently does not show that the patient checked the content (§7). |
| Research voice? | A **separate, opt-in screen after approval**, off by default. "Your care is identical if you decline." The recording goes to an isolated research project with no linkage key in the clinical database. A fixed, non-clinical Turkish passage is offered, plus (optionally) reading the summary back. Gated on KAEK ethics approval. |
| Output now / later? | Now: a one-screen clinician summary with linked evidence. Later: the same internal model exports losslessly to a FHIR `QuestionnaireResponse` plus a `Composition` document Bundle. The mappers already exist in `clinical-schemas`. |
| Stack | Next.js (patient PWA and clinician view), FastAPI modular monolith (reusing the Python engine and its 100 % branch-tested triage), Postgres 16, ElevenLabs (Scribe STT and TTS) and a hosted LLM (e.g. Claude via an EU region) behind adapters, and a separate research-ingest project. No LiveKit, no Kubernetes, no Redis in the MVP. |
| First packs | Adults only (18 and over). Chest pain, headache, acute febrile/respiratory illness, abdominal pain, and optionally low back pain. Children are routed out until a paediatric pack exists. |
| The critical path is not code | No pack in this repo can be served to patients (all are L0). Only 2 life-threat rules are active and sourced, and the physician sign-off has not happened (HB-C1). **Contracting a physician author and reviewer is the first task of the MVP.** |

The faceted design figure is in [`facet-plot.html`](./facet-plot.html), which is also published as an artifact.

---

## 1. What this repo gives the MVP

The repo has real, tested **engine** code but almost no clinical **content** that can be served to patients. About 70–80 % of the code is beyond MVP scope.

| Area | What it is | MVP verdict |
|---|---|---|
| `packages/protocols` (13.4k py + YAML) | Pack DSL, resolver (base → cluster → specialty → visit_type → overlay → hospital), validator, signer, **triage engine** (`triage/engine.py`, `expr.py`): three-valued logic, the maximum level wins, draft rules refuse to evaluate, RED returns a verbatim per-location script. 100 % branch coverage. | **Extract.** This is the foundation. |
| Question flow (`voice-runtime/.../clinical_agent/fsm.py`, `plan.py`, `delta.py`) | Deterministic frontier over 9 priority classes (SAFETY_SCRIPT → … → WRAP_UP); a prefill-to-CONFIRM channel; seven answer states including CONTESTED. | **Extract.** Replace `work_queue.py` with a roughly 300-LOC synchronous orchestrator. |
| `packages/clinical-schemas` | `PreVisitNote` (every fact has a source span), `PatientSummary`, triage types, FHIR R4 Composition document mappers. | **Extract.** |
| Extraction (`extraction/schema.py`, `parse.py`, `boundary.py`) | Pack-derived JSON schema with no field a triage level could occupy; delimited data blocks; span-required proposals. | **Extract.** Point the adapter at a hosted LLM. |
| Note and summary (`note/composer.py`, `render.py`, `summary/builder.py`, `readability.py`), `talker/policy_guard.py` | Template note rendering, B1 patient summary, guard against diagnosis language. | **Extract.** |
| Platform (`intake_platform/audit.py`, `envelope.py`, `consent/`) | Hash-chained audit, envelope encryption, consent purposes. | **Extract** (port the purpose model, not the 789-LOC guard). |
| Content (`base/intake.yaml`, `review/cluster|specialty`, `sources/`, `base.life_threat.yaml`) | Turkish question wording, about 65 verbatim guideline snapshots, 2 active chest-pain rules. | **Draft input for physicians.** Not servable. |
| apps/mobile (90k), admin-web, Talker/LiveKit, observer lanes, learning, metrics, probes, connectors, DSAR, kiosk, HealthKit, OCR, model pin registry, 91 specialty stubs | — | **Leave behind.** |
| Missing | Web patient UI, clinician summary screen, simple browser voice path, approval and research flow, any L1 pack. | **Build.** |

The full extraction list, with paths, is in §10.

---

## 2. What the research says (Dec 2026)

F means verified against the primary source or PubMed. S means taken from a secondary summary.

**Pre-visit AI is worth building.**
- Tao et al., *Nature Medicine* 2026, RCT, n = 2,069, 111 specialists. An LLM pre-assessment chatbot used before the specialist visit cut consultation time by **28.7 %** (3.14 vs 4.41 min). It also improved physician-perceived care coordination and patient-reported ease of communication. The co-designed version beat a locally fine-tuned one. **(F)** This is the benchmark to replicate.
- AMIE pre-visit feasibility study at BIDMC (arXiv 2603.08448, 2025–26): 100 of 114 real patients completed it, with **zero safety stops** under physician supervision. It ran as text chat, and diagnoses were framed as "topics to discuss". **(S)**

**Do not let the LLM decide what happens next.**
- Bean et al., *Nature Medicine* 2026, n = 1,298. LLMs on their own chose the right disposition 56 % of the time. People *using* LLMs chose it under 44 % of the time, no better than controls. **(F)**
- LLM triage on real emergency department (ED) data under-triages by **5–36 %** across 12 models (JMIR 2026). **(S)**
- Adaptive symptom checkers asked the *fewest* red flags (Sutaria 2025: Ada 26.6 %, Babylon 42.9 %, PCPs 71.8 %). MediQ found that prompting LLMs to ask questions makes them worse. (Both are already cited in `files/13`.)
- Deterministic, rules-based checkers have real-world safety data. Omaolo (CE IIa): 97.6 % safe in 877 real patients. Platform24: 94 % safe on real adverse-event vignettes. **(F)**
- No head-to-head trial compares rules-guarded triage with LLM triage. The design choice rests on this indirect evidence, and we say so.

**Summary errors are mostly omissions.**
- Asgari et al., *npj Digital Medicine* 2025: 1.47 % hallucination and 3.45 % omission across 12,999 annotated sentences. **(S)**
- Implication: check slot *coverage* against the protocol, not only faithfulness.

**Regulation.**
- MDCG 2019-11 Rev.1 (June 2025): triage software is at least Class IIa under Rule 11, and IIb if a wrong output could cause serious deterioration.
- EU AI Act Digital Omnibus (Reg. 2026/1744): high-risk obligations for AI in MDR devices apply from **2 Aug 2028**.
- FDA's January 2026 CDS guidance still gives patient-facing triage no exemption.

**Voice intake.** No controlled trial with clinical outcomes exists yet. MINERVA-HX (NCT07877883, BIDMC voice ED history) is enrolling.

**Research voice.**
- Voice used to identify a person is biometric data under GDPR Art. 9 (EDPB 02/2021). A recording of someone reading their own clinical summary is also health data.
- Read speech is highly re-identifiable (Wiepert, *JMIR AI* 2024).
- Bridge2AI-Voice uses *separate* consents to collect and to share, standardised reading passages, a public release of derived features only, and controlled access to raw audio.
- A 2026 meta-analysis of teach-back found no clear knowledge benefit. Reading a summary aloud is not teach-back in any case.

**Interoperability.**
- Keep the DSL as the source of truth. Generate a static FHIR SDC `Questionnaire` for each pack version, and persist answers so they map losslessly to `QuestionnaireResponse` plus `Composition`.
- Do **not** run on `$next-question`: no open-source server implements it, and it adds a network round-trip to every turn (`files/13 §2`).

**Competitor patterns to copy.**
- **Abridge Linked Evidence:** a note sentence links to the transcript span.
- **Infermedica:** certify the deterministic *form* modality first (MDR IIb for forms; chat and voice are still under assessment). Also show patients why each question is asked, and emit coded output.
- **Epic Emmie → Art:** patient agenda becomes "topics to discuss".
- **Ambience:** surface what is missing or conflicting.
- **Clearstep:** licensed, validated protocols as the triage engine.

**Gaps no vendor fills.** Nobody visibly ships patient review and approval of the summary. No Turkish AI pre-visit intake or triage product exists. Infermedica does not list Turkish.

Full citations are in §12.

---

## 3. Architecture

```
 SMS / QR link ──► web-patient (Next.js PWA) ──mic audio (WS, single-use token)──► ElevenLabs Scribe RT
   (hospital sender id, OTP)   │  ▲                ◄── partial / final transcript ──  (zero-retention mode)
                               │  │ steps · RED takeover · pre-synthesised clips (CDN)
                               │  │                                          web-clinician (Next.js)
                               │  │                                            ▲ one-screen summary, linked evidence
       typed answer, or the reviewed final transcript + word timings (text only; we never receive audio)
                               ▼  │                                            │
 ┌──────────────────────────── api (FastAPI modular monolith) ─────────────────────────────────┐
 │  auth/OTP · consent ledger · audit hash chain · pack registry (signed, pinned per session)    │
 │  SessionOrchestrator ─► engine (pure): resolve pack → frontier FSM → next step                │
 │        │                     └► triage engine (rules only) after every bound answer ─► RED?   │
 │        └► extraction adapter (hosted LLM, JSON-schema-constrained, span-required)             │
 │              proposals → CONFIRM steps (never binds unasked; never touches red-flag slots)    │
 │  note composer (template) ─► optional LLM prose (entity-checked against note facts)           │
 │  FHIR mappers (QuestionnaireResponse + Composition) — built, not sent, in MVP                 │
 └───────────────┬──────────────────────────────────────────────────────────────────────────────┘
                 ▼
             Postgres 16 (session_event log, answers, triage_result, note, consent, audit)

 After approval, opt-in only:  web-patient ──presigned single-use URL──► research-ingest
                                (separate cloud project · bucket · KMS · DB · no linkage key back)

 Content plane:  protocol-content repo ─► validate ─► compile ─► goldens (100 % branch) ─► vignette replay
                 ─► 2 physician sign-offs ─► sign ─► pre-synthesise TTS clips (ElevenLabs) ─► canary ─► active
```

| Component | Owns | Never does |
|---|---|---|
| `web-patient` | Rendering steps, mic capture, consent screens, review and approval, RED takeover | Holding any clinical logic or question text of its own |
| `web-clinician` | Session list, summary, triage band, linked evidence, "report a problem" | Editing the note (MVP) |
| `api` | Auth, sessions, consent, audit, pack registry, orchestration | Letting anything but the FSM choose a question |
| `engine` (library) | Pack resolution, FSM, triage | I/O, LLM calls, reading the clock |
| `extraction` (adapter) | Free text → slot *proposals* with spans | Writing levels, order, or red-flag answers |
| STT / TTS adapters (ElevenLabs) | `SpeechToText.mint_client_token()`, `TextToSpeech.synthesize()`; a second STT adapter (Azure or Google) behind a feature flag | Receiving audio on our servers (a server-side relay is the fallback only if contract terms require it) |
| `research-ingest` (separate project) | Read-back recordings and their metadata | Any read access to clinical data |

### Voice with ElevenLabs

```python
class SpeechToText(Protocol):
    def mint_client_token(self, session_id: str) -> ClientSttGrant: ...  # browser → Scribe directly
    async def stream(
        self, audio: AsyncIterator[bytes], lang: str
    ) -> AsyncIterator[TranscriptEvent]: ...  # relay fallback


class TextToSpeech(Protocol):
    def synthesize(self, text_tr: str, voice_id: str) -> bytes: ...
```

- **STT:** `ElevenLabsScribe`, connecting the browser directly with a single-use token for each voice turn. Target from end of speech to final transcript: p95 under 800 ms.
- **TTS:** `ElevenLabsTTS`, Turkish voice.
  - At release: all `text_tr` questions, value-free `confirm_tr` templates and RED scripts. Numerals are expanded to Turkish words first by `tr_orthography.py`.
  - At runtime: only prompts that include a value. Time to first audio is under 400 ms.
  - The RED path never depends on a vendor call.
- **Tests and failure handling:**
  - `Recorded*` fakes are used in tests.
  - The HB-C10 Turkish evaluation set (accents, negation, spoken doses) runs against every STT adapter before switching to it.
  - A vendor outage drops the session to typed answers. It never ends the session.
- **Research read-back audio is never sent to ElevenLabs.** MediaRecorder uploads it to the research bucket only.
- **Do not copy** `_refuse_vendor_host` (`extraction/gateway.py`) or `refuse_external_host` (`adapters/speech.py`) into the new repo. Replace them with an explicit egress allow-list.

### Why ElevenLabs building blocks rather than ElevenLabs Agents

With Agents, an LLM owns turn-taking and decides what to say. The determinism of the questions, the "one question per turn" rule, and the guarantee that a RED patient hears only the signed script would all depend on prompt adherence. The research evidence (Bean 2026, LLM under-triage) says that is the failure mode to avoid.

Using only Scribe STT plus pre-synthesised TTS keeps the engine in charge. It also means runtime TTS carries no PHI and a vendor outage cannot break speech output: the clips are served from our CDN. Agents could still serve as a quick throwaway demo, but not as the product.

---

## 4. The dynamic-but-deterministic core

### 4.1 Session flow

1. **Entry.**
   - SMS from the hospital's sender ID; logo, doctor name and date shown first.
   - OTP (birth year or last 4 digits of the phone number).
   - "Kimin için dolduruyorsunuz?" (Who are you filling this in for?): self, or an adult dependant (proxy is recorded). **Children are routed out**, with the clinic phone number and 112.
2. **Consent.** Two screens of B1 Turkish, with the full text available and readable aloud on demand. The voice/typed choice is offered in the same sentence. **Research is not asked here.**
3. **Open narrative** (OPEN_NARRATIVE). "Sizi bugün buraya getiren nedir?" (What brings you here today?) About 90 s of voice or a free-text box, with "skip to quick answers" visible.
4. **Extraction.** The narrative produces slot proposals, each with a character span.
   - A proposal for a non-red-flag slot becomes a one-tap **CONFIRM** step: "2 gün önce başladığını söylediniz — doğru mu?" (You said it started 2 days ago — is that right?)
   - A red-flag symptom mentioned in the narrative **arms** `RF_PROBE_ARMED`, and the full red-flag question is asked next.
   - Red-flag slots are **never** pre-filled.
   - Pre-filled values stay *proposed* until confirmed. The FSM invariant "nothing binds to a question that was not asked" holds.
5. **Universal block**, asked early in every session:
   - the life-threat screen
   - pregnancy and last menstrual period
   - immunosuppression or chemotherapy
   - anticoagulants
   - drug allergies
   - current medicines
   - "Şu anda hastanede misiniz?" (Are you in the hospital right now?), asked only if location is UNKNOWN
6. **Pack questions** follow the frontier FSM: 9 priority classes, `ask_if` gates, a turn budget that gives way to safety questions.
   - Every closed question offers **Evet / Hayır / Bilmiyorum / Anlamadım** (Yes / No / I don't know / I didn't understand).
   - "Anlamadım" is never stored as "no". After two re-asks the item goes to `data_gaps`.
7. **Triage re-evaluation after every bound answer** (target under 50 ms). RED interrupts the session immediately (§5).
8. **"Başka bir şey var mı?"** (Is there something else?) Use "something", never "anything" (Heritage 2007). This is followed by ICE: the patient's ideas, concerns and expectations.
9. **Review and approval** (§7). The note is composed, and the clinician view becomes available.

### 4.2 Where an LLM is allowed, and where it is not

| Allowed | Not allowed |
|---|---|
| Free text → slot proposals (JSON schema generated from the pack; span required; refuses the whole document if a triage-like field appears) | Choosing or reordering questions |
| `hpi.narrative` prose written **from** the composed structured note, with a post-check that every clinical entity matches a note fact (otherwise the template render is used) | Producing a triage level, a disposition or patient-facing advice |
| `YELLOW_REVIEW` candidate flags, in a separate field, shown to the clinician only | Pre-filling red-flag slots, or answering on the patient's behalf |
| "Topics to discuss" (at most 5, each linked to answers, no diagnosis labels) | Any text shown to the patient that is not either from the signed pack or passed through PolicyGuard |

### 4.3 Keeping content "up to date"

- **Separate `protocol-content` repo.** YAML in the existing DSL. CODEOWNERS are named physicians.
- **Release pipeline:**
  1. validator → `compile_bundle`, which produces byte-identical hashes;
  2. triage goldens: true positive, **near-miss negative**, and a Turkish negation set; 100 % branch coverage;
  3. replay of stored de-identified sessions against the new pack;
  4. **two independent physician sign-offs**, and an emergency physician (EM) for every RED rule;
  5. the Clinical Safety Officer signs the hazard-log entry;
  6. sign → pre-synthesise clips → `staged → canary → active`.
- **Pinning.** New sessions resolve the active version. In-flight sessions keep their `pack_hash`. Rollback means re-activating the previous version, with no deploy.
- **Monotonic safety.** Adding or tightening a rule is routine. Removing or relaxing one is a hazard-log change that needs CSO approval. Rules are deprecated, never deleted.
- **Cadence.**
  - Every pack is reviewed at least every 12 months.
  - A guideline-watch job diffs the source guidelines' update pages and opens a review within 30 days of a material change.
  - A safety incident triggers an immediate review.
  - Weekly: every RED, every dismissed RED, every session with many Unknown answers, and a 7-day chart follow-up of a sample of green "keep your appointment" sessions. That follow-up is the only way to detect under-triage.

---

## 5. Triage design

**Two outputs, never mixed.**
- **Clinician:** EK-4 acuity level, the rule ID that fired, and the answers that triggered it (linked), plus any LLM `YELLOW_REVIEW` candidates, labelled unverified.
- **Patient:** at most four dispositions:
  - *Hemen 112 / acile* (call 112 / go to emergency now)
  - *Bugün acile* (go to emergency today)
  - *Bugün kliniğinizle görüşün* (contact your clinic today)
  - *Randevunuza gelin* (come to your appointment)

  No colour, no level, no "possible condition".

**RED mid-intake.** Questioning stops and a full-screen verbatim script appears, readable without audio. What happens next depends on location:
- **REMOTE:** tap-to-call 112, plus the do-nots.
- **ON_SITE:** **no 112 affordance at all**. "Hemen personele söyleyin" (Tell staff now), and staff are alerted automatically.
- **UNKNOWN:** exactly one question, then branch to one of the above.

Back and reload return to the RED screen. "Advised at hh:mm; continued / stopped" is written to the note. After RED, only a minimal block (medicines, allergies) may continue. The partial note reaches the clinic inbox within 60 s.

**Unknown answers.** These use three-valued logic: a rule fires only on True. For a key red-flag question, an answer of "emin değilim" (not sure) gets one re-ask in simpler words. If still unknown, the item becomes a data gap and the session gets at least `YELLOW_REVIEW` for the clinic. Above N critical Unknowns, the clinic sees **"this intake could not assess safety"**, never green. The value of N, and whether Unknown escalates further for a given rule, are clinical decisions that need sign-off.

**Voice and red flags.** In voice mode, every red-flag answer is **confirmed on screen as a discrete tap**. It is never inferred from narrative alone. Turkish negation ("ağrım yok değil" — "it's not that I have no pain"; "kanama yoktu, sadece siyahtı" — "there was no bleeding, it was just black") combined with ASR errors is the most likely way to miss a RED.

**Over-triage.**
- **Accepted, in writing.** The target is zero clinician-confirmed missed time-critical conditions.
- **Emergency-now dispositions:** about 0.5 % of sessions or fewer.
- **Same-day emergency referrals:** a few percent is acceptable.
- **No global cap on false REDs.** A cap creates pressure to weaken rules.

**Rule sources.**
- **EK-4 (RG 31952):** the level vocabulary. It is law.
- **Triggers:** NICE NG/CG and CKS, Ottawa SAH, GIRFT cauda equina 2026, and Turkish HSGM/TKD guidance, each stored as a verbatim snapshot.
- **NICE licensing:** commercial use outside the UK needs a licence. Counsel to confirm.
- **Schmitt-Thompson:** the fastest route to defensible coverage, but it needs a licensed translation and adaptation. Get a price.
- **Manchester Triage System / ESI:** crosswalk only, because they assume nurse-measured vital signs.

---

## 6. Clinician output: one screen, readable in about 60 seconds

```
┌ HEADER  name · age · sex · visit time · mode (voice/typed · self/proxy) · pack@version#hash · patient-reviewed ✓/partial/✗
├ TRIAGE BAND (EK-4 colour) · rule id · triggering answers [linked] · "Patient told: 'Bugün acile başvurun' 14:02 → continued"
│   LLM candidates (YELLOW_REVIEW, unverified)
├ SAFETY STRIP (never collapsed) pregnant? · immunosuppressed? · anticoagulant? · ALLERGIES (drug + reaction)
│   "None reported" and "Not asked" look different
├ CHIEF COMPLAINT in the patient's own words  “göğsümde baskı var, 3 gündür”
├ HPI  OLDCARTS grid · pertinent positives | pertinent negatives
├ RED FLAGS ASKED  question → Evet / Hayır / Emin değilim / Sorulmadı   (asked-not-answered ≠ negative)
├ MEDS (name + dose as one unit, adherence) · PMH · relevant FH/SH
├ PATIENT AGENDA (ICE) ideas / concerns / expectations · "something else?" · ≤3 priorities
├ TOPICS TO DISCUSS (≤5, linked, no diagnosis labels)
├ DATA GAPS unanswered must-asks · low-ASR-confidence items · contradictions · patient corrections
└ FOOTER provenance legend: stated / extracted / patient-confirmed / patient-corrected / unreviewed · [Report a problem]
```

- Every sentence links to the patient's words (Abridge-style Linked Evidence, as text spans).
- If the summary cannot fit on one screen without scrolling past the safety strip, it is too long.
- A one-tap usefulness rating (1–5) plus chips: inaccurate / missing / too long.

---

## 7. Patient review and approval, and research voice

### 7.1 Approval: why it is a tap and not a recording

The owner's idea was "ask them to read it aloud to approve it". All three reviewers rejected read-aloud *as the approval mechanism*:

- **It is not verification.** Reading fluently does not show the patient checked the content. Teach-back evidence is weak even for real teach-back, and this is not teach-back.
- **It excludes people.** Low literacy, poor vision, dyslexia, older patients, and patients whose first language is not Turkish.
- **It is coercive.** Tying clinical approval to a voice recording bundles care consent with research consent. KVKK and GDPR both require consent to be freely given and unbundled.
- **It creates double special-category data** (health plus biometric), with high re-identification risk.

**What to build instead:**
- The B1 patient summary is shown in sections: Şikâyetiniz / İlaçlarınız / Alerjileriniz / Önemli sorular / Sizin için önemli olanlar (Your complaint / Your medicines / Your allergies / Important questions / What matters to you).
- Each section has **Doğru / Düzeltmek istiyorum / Emin değilim** (Correct / I want to correct this / Not sure).
- Item-level confirmation is mandatory for red-flag answers, medicines and allergies.
- A "Bana okuyun" (Read it to me) button plays the section aloud using TTS.
- "Someone helped me" records proxy assistance.
- Skipping is allowed. The note then shows "patient did not review".
- **Corrections:**
  - Each correction is stored as `patient-corrected`, with the original struck through and a timestamp.
  - Triage is re-run on the corrected answers, and the result is the maximum of the old and new triage.
  - A correction **never clears a RED** that has already fired. The clinician sees both.

### 7.2 Research voice: the owner's idea, done safely

1. **When it is offered.**
   - Only **after** approval is complete, on a separate screen.
   - The tick box is unticked by default, and "Hayır, teşekkürler" (No, thank you) has equal visual weight.
   - The screen says: "Katılmasanız da randevunuz ve doktorunuzun göreceği özet aynıdır." (If you don't take part, your appointment and the summary your doctor sees stay the same.)
   - The screen is **not shown** after a RED, a self-harm disclosure or any other sensitive flag, or for proxy sessions.
2. **Consent.**
   - A separate research explicit-consent text (açık rıza) with its own hash-bound version.
   - Gated on **KAEK** ethics approval (not ATADEK; see `files/00_STATE.md §0`).
   - A distinct DPIA.
3. **Tasks, in order of research value and safety:**
   1. a **fixed, non-clinical Turkish reading passage**, the standardised stimulus as in Bridge2AI;
   2. optional sustained vowels;
   3. optionally, reading the patient's own summary back. This is the owner's idea. It is kept, but as a research task, not as approval.

   The patient can listen back, re-record or discard.
4. **Isolation.**
   - The browser uploads directly to `research-ingest` using a presigned, single-use URL bound to a random `research_participant_id`. The bytes never pass through the clinical API.
   - Research data lives in its own cloud project, bucket, KMS key and database.
   - The clinical database stores only the audit events `research_offer_shown` and `research_consent_given`, with the consent-text hash. It stores **no recording ID, no participant ID and no linkage key**.
5. **Withdrawal.**
   - A withdrawal code is shown on screen and in the final SMS.
   - `HMAC(phone, research_pepper)` allows recovery if the code is lost. That makes the data **pseudonymous, not anonymous**, and the consent text must say so.
   - Withdrawal deletes the audio and metadata and writes a tombstone.
6. **Metadata stored:**
   - participant ID and recording ID
   - consent version hash and consent date (day granularity)
   - the exact prompt text, used as the reference transcript
   - device, browser and microphone class
   - codec, duration and an SNR estimate
   - optional age band, sex and dialect region, only if the study protocol needs them

   **Not stored:** no clinic, no pack hash, no triage result.
7. **Sharing**, following the Bridge2AI model:
   - collection consent and sharing consent are separate;
   - any external release contains derived features only;
   - raw audio is available under a controlled-access agreement that bans re-identification.
8. **Retention** as set by the ethics protocol, enforced by object lifecycle rules.

**Clinical-path audio is never persisted.** The only audio that is ever kept is the research recording, captured by a separate code path, under research consent, in the research project.

---

## 8. Data model (clinical project, Postgres)

| Table | Key fields |
|---|---|
| `pack_version` | `pack_hash` PK, `pack_id`, `semver`, `status` (staged/canary/active/retired), `signature`, `signer`, `clinical_approvers[]`, `approved_at`, `bundle_uri`, `questionnaire_json` (FHIR SDC, from `emit_fhir.py`) |
| `session` | `id`, `tenant_id`, `patient_ref` (tokenised), `pack_hash` FK, `reference_time`, `mode`, `proxy`, `location` (REMOTE/ON_SITE/UNKNOWN), `status`, `locale` |
| `session_event` | append-only `seq`, `type` (step_offered, utterance, extraction_applied, answer_bound, triage_evaluated, red_shown, red_dismissed, …), envelope-encrypted `payload` |
| `answer` | projection keyed on (`session_id`, `slot_ref`); `state` (7-value AnswerState); `value`; `provenance` (typed / voice_stt / narrative_extracted / narrative_confirmed / patient_corrected); `source_spans[]`; `extractor_model@version` |
| `triage_result` | `level`, `fired_rules[]` with evidence slots, `action_script_ref`, `llm_candidates` (separate), `evaluated_at_seq` |
| `note` | `previsit_note_json`, `patient_summary_json`, `patient_confirmed_sections`, `prose_model@version` |
| `consent_record` | `subject`, `purpose` (core / voice / research_offer / share), `text_version_hash`, `granted_at`, `withdrawn_at` |
| `audit_entry` | hash chain (`prev_hash`, `entry_hash`, `actor`, `action`, `object_ref`) |

**FHIR-ready, not FHIR-native:**
- `answer` + `questionnaire_json` produce a `QuestionnaireResponse`.
- `PreVisitNote` produces a `Composition` document Bundle (`mappers/document.py`).
- `triage_result` produces a `RiskAssessment` / `Flag`.
- Contract tests validate the Bundles against R4 now, so that sending to an EHR later is a transport task, not a remodelling task.
- e-Nabız / USBS formats have not been researched yet.

---

## 9. Non-functional requirements and compliance

**Latency targets (p95):**

| Step | Target |
|---|---|
| Typed step to next step | < 300 ms |
| Triage re-evaluation | < 50 ms |
| Extraction after the narrative | < 2.5 s, with a visible "thinking" state |
| End of speech to final transcript | < 1 s |
| Clip start | < 200 ms |
| Whole session | median ≤ 8 min, p90 ≤ 12 min |

**Security:**
- TLS everywhere; OTP or clinic deep-link; short-lived JWT.
- Envelope encryption for utterances and notes; tokenised patient IDs.
- An egress allow-list containing only the STT and LLM hosts.
- No PHI in logs, URLs, page titles or localStorage; `Cache-Control: no-store`; session wipe on submit (for shared devices).
- A consent check on every clinician read, with an audit entry; signed packs.

**Observability:**
- OpenTelemetry keyed by `session_id` only; Sentry with scrubbing.
- Dashboards: latency, extraction refusals, triage distribution per `pack_hash`.

**Compliance items created by lifting the self-host rule** (these need paperwork, but do not block the MVP):
- **ElevenLabs** (Enterprise): Zero Retention Mode, DPA/BAA, EU workspace. Whether Agents are available in the EU workspace is unverified, which is another reason to use only the building blocks.
- **Hosted LLM:** DPA and zero data retention.
- **KVKK Art. 9 cross-border transfer:** standard contracts, notified to the Authority within 5 days. Counsel to confirm.
- **New-repo ADR:** replace invariant 19 with "PHI processors must have a DPA and zero retention, and sit behind an adapter on the egress allow-list".
- **Until the DPA and transfer basis are signed:** synthetic data or staff-test data only.

**Regulatory status:**
- Triage puts the product under MDR Rule 11, Class IIa or higher.
- A pilot with real patients before CE marking is a clinical investigation and needs KAEK/TİTCK approval. The alternative is to run supervised with triage hidden from the patient (shadow mode, see §11).
- Get a regulatory opinion before any unsupervised use.

---

## 10. Repository plan: what to extract

Use `git filter-repo` so that history and tests come along.

- `packages/protocols/src/protocols/`:
  - `dsl.py`, `loader.py`, `pack.py`, `validator.py`, `gates.py`, `answer_states.py`, `choices.py`, `valuesets.py`, `locale_text.py`, `types.py`, `red_render.py`, `generic_red.py`
  - `triage/`
  - `compile/{resolve,overlay,life_threat,bundle,emit_fhir,gate_values,rule_reads,choice_options,tr_orthography,number_expansion,errors}.py`
  - plus `base/`, `sources/`, `files/protocols/base.life_threat.yaml` and the triage goldens
- `packages/clinical-schemas/src/clinical_schemas/`:
  - `common`, `session`, `triage`, `note`, `consent`, `overlay`
  - `mappers/{document,to_r4,r4,codes}`
- `services/voice-runtime/src/intake_voice_runtime/`:
  - `clinical_agent/{fsm,plan,coverage,delta,appends,anchors,live_triage,session_close}`
  - `steps`, `ports`
  - `extraction/{schema,parse,result,boundary}` and the `ExtractionGateway` protocol
  - `note/{composer,facts,citations,render}`, `summary/{builder,readability}`
  - `talker/policy_guard`
- `packages/intake_platform/src/intake_platform/`: `audit`, `envelope`, `consent/`
- **Do not** bring `clinical_agent/work_queue.py`: it pulls in the Talker, preemption and metrics. Replace it with a synchronous `SessionOrchestrator`. Enforce this with import-linter contracts.

---

## 11. Phased plan

| Phase | Scope | Exit criteria |
|---|---|---|
| **MVP-0** (typed, ~6–8 wk) | Extraction from this repo + orchestrator; web-patient typed flow; open narrative → confirmations; universal block; 2–3 adult packs at L1 with physician sign-off; RED takeover; review and approval; clinician one-screen summary; content pipeline and signing; no-PHI funnel telemetry | 100 % goldens; vignette and Turkish negation set pass; physician sign-off recorded in the bundle manifest |
| **Pilot phase 1** (shadow, ON_SITE) | Patients complete the intake in the waiting room. The nurse's EK-4 triage is the reference. **The patient never sees the system triage.** Any system RED alerts staff. | Concordance with the nurse, under-triage rate, red-flag coverage, completion, time |
| **MVP-1** (voice, +3 wk) | Browser→Scribe direct with a token-minting adapter; pre-synthesised clips; transcript confirmation; on-screen confirmation of red-flag answers; voice/typed switch; **Turkish spontaneous-speech ASR evaluation set before real use** (HB-C10) | Stratified error rates by accent; negation suffixes preserved |
| **Pilot phase 2** (supervised remote pre-visit) | A clinician reviews every summary before the visit. RED goes to a staffed line during clinic hours only. | Consultation time vs control (Tao 2026: −28.7 %), clinician edit rate, usefulness |
| **MVP-2** (research, +3 wk, after KAEK) | research-ingest project, separate consent, read-back tasks, withdrawal, DPIA | Decline path produces an identical outcome; withdrawal tested end to end |
| **Post-MVP** | FHIR send (Composition + QuestionnaireResponse) to the hospital information system (HBYS) or e-Nabız; more packs (paediatrics with a paediatrician); a day-of-visit re-check prompt; clinician edits and feedback loop; self-hosted STT/LLM swap; MDR class and IEC 62304 lifecycle; study Abridge, Infermedica, K Health and Epic Emmie/Art patterns further | — |

### Pilot metrics (no PHI; events and enums only)

- **Funnel:** link_opened → otp_ok → consent_ok → mode_chosen → each section → review → approved → research_offered/accepted.
- **Friction:** counts of "Anlamadım" / "Bilmiyorum" / re-ask **per question ID**. A high count points at a bad question.
- **Safety:**
  - RED and YELLOW counts per rule ID;
  - time from RED to inbox, and from RED to staff acknowledgement;
  - RED dismissals;
  - under-triage against the nurse or the 7-day chart follow-up;
  - red-flag coverage.
- **Quality:**
  - omission rate (chart facts missing from the summary);
  - unsupported-statement rate;
  - clinician edit and reject rate;
  - patient correction rate per section.
- **Experience:** patient CSAT (1–5 plus chips), clinician usefulness (1–5 plus chips).
- **Equity:** all of the above split by age band, proxy, device tier, and self-declared "Türkçe ana dilim değil" (Turkish is not my first language).

---

## 12. Risks, ranked

| # | Risk | Mitigation |
|---|---|---|
| 1 | **No servable content.** HB-C1 physician sign-off is missing; about 30 adult rules are missing (HB-C2). | Content pipeline is the critical path. Contract a physician author and an independent reviewer in week 1. The engine keeps refusing L0 packs. |
| 2 | **Silent false negatives.** "Anlamadım" or an ASR miss gets recorded as "Hayır" on a red-flag question. | Four answer buttons; Unknown ≠ No; red-flag answers confirmed by tap; at most 2 re-asks, then a data gap. |
| 3 | **A RED with nobody watching.** Or 112 is shown to a patient who is already on site. | Location field; staff alert; inbox SLA; pilot ON_SITE first. |
| 4 | **The LLM drops a red flag from the narrative.** | Narrative can only *arm* a red-flag probe, never clear one; red-flag questions are always asked. |
| 5 | **False reassurance.** A calm "keep your appointment" when key answers were Unknown. | Above N critical Unknowns, show "could not assess safety". |
| 6 | **Read-back used as approval.** Coercive, exclusionary, and not actual verification. | Approval by tap; research is separate and after approval (§7). |
| 7 | **Clinicians stop reading the summary.** It is too long, or confidently wrong once. | One screen; linked evidence; data gaps shown prominently; "report a problem". |
| 8 | **Untrusted SMS entry.** The link looks like phishing. | Hospital sender ID, logo and appointment details shown first. |
| 9 | **Proxy or paediatric misuse.** | Who-for gate; children routed out; proxy attribution on every fact. |
| 10 | **Cloud PHI processors and KVKK transfer.** | DPA, zero retention, standard contracts, adapter seam ready for self-hosting. |
| 11b | **Vendor outage, or a gap in Turkish STT quality** (ElevenLabs). | Second STT adapter behind a flag; pre-cached clips; typed fallback; HB-C10 evaluation run per adapter. |
| 11c | **Prompt injection through transcripts.** | `extraction/boundary.py` delimiting; schema-constrained parse; no triage field in the extraction schema. |
| 11 | **Medicine and dose errors.** Turkish brand names, spoken numbers. | Closed choices; read-back confirmation; number + unit stored and shown as one unit; no free numeric entry on the critical path. |
| 12 | **Exclusion.** Low literacy, older patients, Kurdish- or Arabic-first speakers. | Large text, TTS on every prompt, "Tercüman gerekli" (interpreter needed) flag; honest "Turkish only for now" with the clinic phone number. No machine translation of protocol text. |

---

## 13. Sources

**Literature and regulation**
1. Tao X et al. *An LLM chatbot to facilitate primary-to-specialist care transitions: an RCT.* Nature Medicine 2026. https://doi.org/10.1038/s41591-025-04176-7
2. Tu T et al. *Towards conversational diagnostic AI.* Nature 2025. https://doi.org/10.1038/s41586-025-08866-7
3. Saab K et al. *Advancing conversational diagnostic AI with multimodal reasoning.* Nature Medicine 2026. https://doi.org/10.1038/s41591-026-04371-0
4. Google Research / BIDMC. *Feasibility of conversational diagnostic AI in a real-world clinical study.* arXiv 2603.08448. https://arxiv.org/abs/2603.08448
5. Bean AM et al. *Reliability of LLMs as medical assistants for the general public.* Nature Medicine 2026. https://pubmed.ncbi.nlm.nih.gov/41663592/
6. Asgari E et al. *Clinical safety and hallucination rates of LLMs for medical text summarisation.* npj Digit Med 2025. https://pmc.ncbi.nlm.nih.gov/articles/PMC12075489/
7. Liu V, Kaila M, Koskela T. *Triage accuracy and safety of user-initiated symptom assessment (Omaolo).* JMIR Hum Factors 2024. https://doi.org/10.2196/55099
8. Ilicki J et al. *Digital triage symptom checker vs historical triage-related adverse events (Platform24).* Scand J Prim Health Care 2025. https://doi.org/10.1080/02813432.2025.2563517
9. Schmieding ML et al. *Symptom checker app before the ED: RCT.* JMIR 2025. https://doi.org/10.2196/64028
10. *12 LLMs vs physicians on real ED triage.* JMIR 2026. https://www.jmir.org/2026/1/e95400/PDF
11. *Guideline rules + RAG triage.* JMIR Med Inform 2026. https://medinform.jmir.org/2026/1/e82026/XML
12. MDCG 2019-11 Rev.1 (17 Jun 2025). https://health.ec.europa.eu/latest-updates/update-mdcg-2019-11-rev1-qualification-and-classification-software-regulation-eu-2017745-and-2025-06-17_en
13. EU AI Act Digital Omnibus (Reg. 2026/1744). https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today-102nedo
14. FDA CDS guidance (Jan 2026). https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
15. MINERVA-HX, NCT07877883. https://clinicaltrials.gov/study/NCT07877883
16. EDPB Guidelines 02/2021 on virtual voice assistants. https://www.edpb.europa.eu/system/files/2021-07/edpb_guidelines_202102_on_vva_v2.0_adopted_en.pdf
17. CMS. *Türkiye cross-border transfer overhaul* and *sensitive personal data amendments.* https://cms.law/en/tur/legal-updates/turkiye-s-personal-data-protection-overhaul-new-era-for-cross-border-transfer-of-personal-data
18. Bridge2AI-Voice v4.0.0 (PhysioNet) and access agreement. https://physionet.org/content/b2ai-voice/4.0.0/
19. Wiepert D et al. *Reidentification of participants in shared clinical data sets.* JMIR AI 2024. https://ai.jmir.org/2024/1/e52054
20. Talevski J et al. *Teach-back: a systematic review.* PLoS One 2020. https://pubmed.ncbi.nlm.nih.gov/32287296/
21. HL7 SDC `$next-question` and adaptive forms. https://hl7.org/fhir/uv/sdc/en/adaptive.html

**Products and vendors**

22. Abridge Linked Evidence. https://support.abridge.com/hc/en-us/articles/30235128433811-Verify-a-Note-With-Linked-Evidence
23. Infermedica Intake. https://infermedica.com/solutions/intake
24. Epic Art/Emmie (UGM 2026). https://www.techtarget.com/searchhealthit/news/366649337/Epic-unveils-AI-driven-Ergo-Visit-at-2026-UGM
25. K Health at Penn Medicine. https://hitconsultant.net/2026/05/27/penn-medicine-deploys-k-health-clinical-ai/
26. PatientDesk.ai (YC; dental front desk, no triage). https://www.ycombinator.com/launches/PRi-patientdesk-ai-patient-aware-ai-booking-for-dental-clinics
27. ElevenLabs Agents: HIPAA. https://elevenlabs.io/docs/eleven-agents/legal/hipaa
28. ElevenLabs data residency. https://elevenlabs.io/docs/overview/administration/data-residency
29. ElevenLabs pricing. https://elevenlabs.io/pricing/api

**Not verified in this scan:**
- the primary Luo et al. ophthalmology history-taking RCT;
- whether ElevenLabs v4 Turbo supports Turkish, and whether Agents are available in the EU workspace;
- any KVKK research-specific legal ground;
- e-Nabız / USBS formats;
- any study of patients verifying AI-written pre-visit summaries (none was found);
- Turkish hospital-group apps.

Vendor figures are as reported by the vendor.
