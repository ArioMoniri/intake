# Önvizit MVP, round 3: time and fatigue budget, MEDLOG logging, matching Abridge and drawing others in

**Status:** proposal, 9 Dec 2026. Extends `ROUND2_ADAPTIVE_DESIGN.md`; nothing here weakens its safety properties P1–P10.

**Owner requests, verbatim:**
1. "The questioning should not take so much and have a time limit and a dynamic limit to not also exhaust patient but get as much possible data."
2. "Anoosh Noori new medical logging structure article should be checked." This is **Noori A, et al. "A universal log for medical AI" (MEDLOG), *Nature*, 8 Dec 2026, doi:10.1038/s41586-026-11510-7.** The preprint is arXiv 2510.04033 and the spec is at https://medlogprotocol.ai.
3. "Match as much of [Abridge's strengths] as possible, and also make others interested to move to our market."

**Every number below is a proposed starting value, not a sourced constant.** Caps and weights need clinical sign-off before they compile into a pack (they carry the invariant-17 sign-off marker until then).

---

## 1. Time and burden budget

### 1.1 What the evidence says

| Finding | Source |
|---|---|
| Announcing 10, 20 or 30 minutes leads about 75 %, 65 % or 62 % of people to start. Later items get faster, shorter and more uniform answers. | Galesic & Bosnjak 2009, *POQ* 73:349, doi:10.1093/poq/nfp031 |
| **Answer quality falls before completion does.** People speed up, straight-line (give the same answer to every item) and say "don't know" more. | Krosnick 1991, doi:10.1002/acp.2350050305 |
| The risk of quitting partway is **not** a fixed amount per minute (flat hazard). Smartphone users quit 2.6× more often. | *SRM* 2025; Peytchev 2009 |
| Content matters more than length. | Rolstad 2011, doi:10.1016/j.jval.2011.06.002 |
| Benchmarks: Phreesia at one customer took a mean of 9 min 51 s. K Health takes about 25 questions in about 5 min (vendor figure). AMIE at BIDMC had 87.7 % completion; older patients with long medication lists were slowest. | HealthcareITNews; arXiv 2603.08448 |
| Among patients aged 65+, 26.4 % completed portal questionnaires, and the sickest never did. Once older patients accepted a tablet, 88 % completed. | JMIR Form Res 2024; JMIR 2020 |
| Dictating is about 3× faster than typing (153 vs 52 words per minute). Voice delivery (IVR) raised missing data. | Ruan 2017; Lee 2021 |
| A single check-all-that-apply screen gets fewer "yes" answers than asking yes/no per item. **So red flags are never put on a check-all screen.** | Smyth 2006, doi:10.1093/poq/nfj007 |
| Adaptive tests stop on precision. PROMIS CAT stops when SE < 0.3 (min 4, max 12 items). A rule that stops when precision barely improves used 41–44 % fewer items for a small loss of precision. MediQ's abstention gate beat a fixed question count. | Luijten 2025, doi:10.1007/s11136-025-04079-7; arXiv 2406.00922 |

### 1.2 Design: "as much data as the patient can comfortably give"

**Targets** (starting values to tune):
- **Typed:** median ≤ 7 min, p90 ≤ 12 min. **Voice:** about +30 %.
- At **12 min a soft cap** stops every DETAIL question. **There is no hard stop while a safety item is pending.**
- **DETAIL turn caps on top of the safety set:** internal medicine 14, cardiology 12, gastroenterology 14, neurology 12, orthopaedics 10.

**Question tiers**

| Tier | Covers | Can the budget drop it? |
|---|---|---|
| T0 | Universal core · department red flags · armed probes · RED scripts | **Never** |
| T1 | Required history dimensions (onset, location, duration, character, severity…) | **Never.** The budget stretches if needed. |
| T2 | DETAIL | Yes, by value per second |
| T3 | OPTIONAL | Yes, first |

**Cost and value** are computed deterministically from the signed pack, never by the LLM:
- `cost = est_seconds(mode, kind) × burden_weight`. Sensitive items weigh 1.5 and free-text items weigh 2.
- `value = clinician_weight(slot) × P(slot still unknown and relevant | coded state)`.

**The budget changes with the patient.** `B = B_base(dept, mode) × m`, with `m` kept between 0.6 and 1.3.
- `m` **falls** by 0.1 per fatigue signal in a three-turn window.
- `m` **rises** by 0.05 per engaged turn, as long as high-value items remain.

**Fatigue signals** need no biometrics:
- the time to answer is trending up;
- answers are getting shorter;
- more "bilmiyorum" (don't know) or skips;
- the same option picked again and again;
- long idle gaps;
- an explicit "yoruldum" (I'm tired).

These are observer-lane signals only (invariant 11). They never reach slots or triage.

```
loop:
  if T0 ∪ T1 pending: ask next (ranker order inside the eligible set)      # never budget-gated
  elif tired_button or B_left <= 0 or fatigue >= F_max: break
  else:
     λ = λ0 × (1 + used/B) × (1 + fatigue)            # bar rises as time is used and fatigue grows
     c = argmax_{i ∈ eligible T2∪T3} value(i)/cost(i)
     if c is None or value(c)/cost(c) < λ or Σ_last3 Δvalue < ε: break   # "precision stopped improving"
     ask c
wrap:  unasked T2 → clinician screen "Visitte sorulacak konular" (shown as NOT ASKED, never as "no")
       offer "Sonra devam et" resume link, or a one-screen short form
```

**Getting more data in less time**
- The **open narrative turn** fills many slots before questioning starts. This is measured as `steps_retired_by_open_narrative`.
- **Typed mode:** one multi-select screen per complaint module groups its DETAIL items. Red flags stay as explicit Evet / Hayır / Bilmiyorum questions.
- **Voice mode:** a module's items are asked in a row, so the patient doesn't switch topics.
- Clarify questions are capped at 3 per session. The ranker favours high-value items early.

**Patient controls**
- An honest progress bar: the remaining safety-question time plus the expected detail time. It never moves backwards.
- **"Atla" (skip)** on T2 and T3.
- **"Yoruldum, bitir"** (I'm tired, finish). Only the remaining T0 items are still asked, framed as "son 2 güvenlik sorusu" (last 2 safety questions).

**New safety properties** (added to CI with P1–P10)

| # | Property |
|---|---|
| P11 | Budget exhaustion, fatigue or "finish now" never removes a T0 or T1 item. Tested with Hypothesis over any budget and fatigue trace. |
| P12 | No time or turn cap ends a session before the universal core and the department red-flag block are done. |
| P13 | Unasked items render as "not asked", never as negatives. Topics come only from T2 and T3. |
| P14 | Budget and fatigue state is replay-exact: clock readings are recorded as events. |
| P15 | Fatigue scores never write to slots or triage. |

**Metrics and A/B test**
- **Metrics:**
  - median and p90 duration per department and mode;
  - completion rate (gate ≥ 85 %; BIDMC reached 87.7 %);
  - tired-exit rate;
  - fatigue signals per turn;
  - slots and value captured per minute;
  - topics handed to the visit;
  - clinician-rated completeness;
  - red-flag coverage = 100 % (a gate, not an outcome).
- **A/B test:** fixed cap vs dynamic budget, randomised per session and stratified by department, mode and age (65+).
  - **Primary outcome:** completion rate (superiority).
  - **Co-primary outcome:** clinician-rated completeness, non-inferior. The margin needs a clinical owner.
  - **Stop rule:** any difference between arms in safety outcomes halts the test.

---

## 2. MEDLOG: a standard log for every AI call

**What it is.** A syslog-style protocol with one record per model call, nine fields: `header · model · user · target · inputs · artifacts · outputs · outcomes · feedback`.
- **How a record is built:** five write-once events (`inference-start`, `internal-artifact`, `human-output`, `outcome`, `user-feedback`). Multi-step agents link through `run_id` and `parent_event_id`.
- **Mappings:** OpenTelemetry and FHIR AuditEvent.
- **Validation:** four deployments, in the US, Switzerland and Vietnam.
- **Authors:** co-authors include Epic, Google DeepMind and Microsoft Research.
- **Gaps:** no fixed sampling or retention numbers, and **no tamper-evidence**. The spec is v0.0.1. The repo licence says MIT, but the repo was unreachable from here, so the licence is UNVERIFIED.

**How it maps onto our system**

| MEDLOG field | Ranker | Planner | Extraction | STT |
|---|---|---|---|---|
| header | `run_id` = session; parent = turn event; latency | same | parent = narrative turn | parent = turn |
| model | `model_id@revision` + sha256 + quantisation + vLLM version + prompt hash | same | + schema hash | same |
| user / target | `service:<lane>` + pseudonymous patient token (never TC Kimlik) | same | same | same |
| inputs | coded slot ids, eligible-set hash, pack hash: **no patient text** | gap-vector hash | keyed HMAC of fenced text + encrypted on-prem pointer | **no audio pointer** (audio is never stored); duration and VAD stats only |
| artifacts | schema-valid, fallback, speculative-branch flags | stale-dropped flag | span offsets, refusals | confidence, ASR-quality lane |
| outputs | `next` + rationale code | promote/pull proposal | proposed values (pointer) | transcript (encrypted pointer) |
| **outcomes** | bound → validated; overridden by governor → contradicted | accepted / dropped | **patient confirm → validated, reject → contradicted, edit → partial** | patient correction → contradicted |
| **feedback** | clinician "wrong order" | none | **clinician edit or reject of the summary** | none |

Rules triage is not a model call, but we log it as a MEDLOG-shaped record (model = pack hash) so it can carry outcomes:
- **agreement with the nurse's EK-4 level → validated;**
- **nurse higher → contradicted**, plus an under-triage alert;
- **a later diagnosis from the hospital record system** is a delayed outcome, recorded with how strongly it links.

**What we adopt and what we change**
- **Adopt as published:** the nine field names, the enums, the five write-once events, `run_id` / `parent_event_id`, `medlog_version`. They fit our append-only event store and P10 replay.
- **Change:**
  - no raw prompts — a template id plus a keyed HMAC per tenant plus an on-prem pointer (a plain hash of coded values can be guessed by trying every value);
  - all ids are tokens;
  - free-text fields are codes only (invariant 6);
  - **we add `prev_hash`**, binding each record to our hash-chained audit (invariant 4);
  - **100 % capture**, because replay needs every model output; tiers apply only to heavy artifacts;
  - **retention periods are a human/KVKK decision (awaiting-human)**;
  - every field carries the data-inventory annotation (invariant 18).

**Why it matters commercially**
- Hospital AI committees get a published, Nature-backed schema to audit against.
- The same records become post-market surveillance evidence for TİTCK, MDR or the AI Act, and they stay on-prem.
- Hospital IT can ingest them through the OpenTelemetry and FHIR AuditEvent mappings with tools they already run.
- Confirm rates, edit rates and EK-4 agreement become **measurements** in `docs/evidence/` (invariant 20: never product claims).
- Positioning line: "every AI step is logged to the MEDLOG standard, inside your hospital".

---

## 3. Matching Abridge's strengths in Türkiye

| Abridge strength | Our equivalent | When |
|---|---|---|
| **Inside Epic** | There is no Epic in Türkiye, so we integrate group by group. Acıbadem runs its own system (Cerebral Plus). Memorial already has **Tandem** live. **Sarus (Teknoritma)** runs city hospitals and has an "AI Gateway" marketplace, plus its own scribe (Exnera), so it is both a channel and a threat. Probel mostly wins public contracts. There is no public market-share data. | MVP: show the note on screen and export it. Pilot: write back to one hospital system. Year 1: listed on Sarus AI Gateway. |
| **Linked Evidence** | Every fact carries a source span, **plus something Abridge lacks: the patient approves the summary.** | MVP |
| **Revenue cycle** | **SGK:** payment cuts mostly come from a missing indication or document in the file; a structured history plus indication text attacks this. **Private insurers:** pre-approval (provizyon) by AXA already uses Opinion AI guideline checks (Nov 2025), so insurers will want structured indications. **Extra fees (fark ücreti):** a signed consent is needed before charging up to 200 % of the SUT fee; intake can collect coverage and extra-fee consent before the visit (admin only). About 5.2M people have complementary insurance and 2.7M have private insurance. | Year 1: ICD-10-TR suggestions (clinician confirms). Year 2: indication packet for insurers. |
| **e-Nabız** | We feed the visit-record fields ("Muayene Bilgisi Kayıt") to the hospital system, which sends them. We never send directly. | Year 1 |
| **Data flywheel** | Clinician edits plus patient corrections become labelled Turkish data, stored in-country. They tune wording and extraction only, **never triage** (invariant 12). | Pilot: capture. Year 1: use. |
| **Evidence / KLAS** | There is no KLAS here. Instead: HIMSS (partnered with the Ministry of Health in 2025), a peer-reviewed replication of Tao 2026, Ministry case studies, and MEDLOG-based audits. | Pilot: protocol. Year 1: publish. |
| **Security posture** | On-prem, SBYS-compliant, ISO 27001, KVKK file, MEDLOG audit trail. | Pilot to year 1 |
| **Specialties / languages** | Department packs: 3, then about 10. **Deep Turkish plus 4–5 languages** rather than 28 shallow ones. | Pilot / year 1 |
| **Patient summaries** | The approved pre-visit summary now; a post-visit summary later. | MVP / year 2 |
| **Nursing / inpatient** | Nursing intake at admission. | Year 2 |
| **Pricing / speed** | Per-intake pricing, not per-seat (Abridge is about $2,500 per clinician per year, a third-party estimate). A web link with no app; on-prem rollout in weeks. | MVP |

---

## 4. Drawing others into our market

**Partners**

| Who | Their motive | What we offer | Evidence | Risk and control |
|---|---|---|---|---|
| **Global scribes** (Tandem, Heidi, Nabla, Dragon, Abridge) | They start when the clinician enters the room and have no Turkish patient-side intake. | **A Turkish pre-visit intake API whose output feeds their note**, or a white label. | Tandem is live at Memorial. Heidi claims 110+ languages (its Turkish depth is unverified). | They copy it. Non-exclusive licences; the moat is the sourced triage packs and patient approval. |
| **Hospital record vendors** (Sarus, Probel …) | Their customers ask for AI. | An intake module for their marketplace. | Sarus AI Gateway | Margin squeeze; Sarus has its own scribe. |
| **Private insurers** (AXA, Allianz, Anadolu) | Faster, better-justified pre-approval. | A structured, sourced indication packet, **only with separate patient consent and never including triage output.** | AXA + Opinion AI | Patients may fear denial. Strict consent. |
| **HealthTürkiye / USHAŞ, facilitators** | HealthTürkiye membership is now mandatory for health tourism, and USHAŞ is building a portal for exporting medical software. | Multilingual intake before travel. | Ekonomim | GDPR Art. 3(2) may apply. |
| **Turkish groups abroad** (Acıbadem's sites in Skopje, Sofia, Amsterdam and Rotterdam) | The same need. | The same product, inside the group. | IHH / Acıbadem | Each country has its own regulator. |
| **German and Dutch hospitals (Turkish diaspora)** | About 2.6–3.0M people of Turkish origin live in Germany. Language barriers lead to incomplete histories. Germany funded HYKIST, an AI voice project for first history-taking. Hospitals face KHZG funding penalties without a digital admission portal. | **Patient speaks Turkish → clinician reads a German note with Turkish source spans.** Sold through portal vendors (Dedalus, Doctolib/Idana). | BMG HYKIST report; GKV; Ärzteblatt | **EU MDR certification first** — the largest cost in this plan. Data stays in the EU, on a separate stack. Idana already offers translated forms, so our edge is conversational voice plus sourced triage. |
| **Telehealth platforms** | Shorter video consults. | An embeddable intake. | none | Low |
| **Developers** | Building on Turkish intake. | An open spec: FHIR Questionnaire / QuestionnaireResponse, the red-flag source format, MEDLOG logging. | none | Clones are fine; the moat is content and data. |
| Pharma / medtech | Real-world data. | **Defer.** SBYS m.16(5) and ethics come first. | none | High |

**Why they come to us:**
- **Data:** consented Turkish speech plus clinician and patient edits, kept in-country.
- **Language:** Turkish clinical negation, spoken numbers, B1 register, Turkish–German code-switching.
- **Regulation:** on-prem SBYS/KVKK compliance, sourced and audited triage, MEDLOG logs, an MDR file under way.
- **Distribution:** hospital-system marketplaces, HealthTürkiye, Turkish groups' hospitals abroad.

**24-month sequence (from Jan 2027)**

| Months | Milestone |
|---|---|
| 0–3 | MVP at the pilot hospital: 3 departments, time/fatigue budget, approved summary, linked evidence, MEDLOG logs, edit capture. |
| 3–6 | Ethics-approved pilot study. Write-back to one hospital system. Approach Sarus and Probel. |
| 6–9 | e-Nabız visit-record fields. ICD-10-TR suggestions. Intake API v0 for one scribe partner (Tandem via Memorial). |
| 9–12 | Intake in English, German, Arabic and Russian for international patients. Present to HealthTürkiye. Publish outcomes. |
| 12–15 | Insurer pilot (AXA first). Second hospital group. Start the MDR technical file. |
| 15–18 | Pilot at an Acıbadem site in the Netherlands or Bulgaria. German note output (research use until MDR). |
| 18–24 | German hospital pilot through a portal vendor after MDR. Nursing intake at admission. Open spec v1. |

---

## 5. Sources

**Budget**
- Galesic & Bosnjak 2009, doi:10.1093/poq/nfp031
- Peytchev 2009, https://ojs.ub.uni-konstanz.de/srm/article/view/8348/7667
- Rolstad 2011, doi:10.1016/j.jval.2011.06.002
- Krosnick 1991, doi:10.1002/acp.2350050305
- Smyth 2006, doi:10.1093/poq/nfj007
- Luijten 2025, doi:10.1007/s11136-025-04079-7
- MyChart Bedside, https://jmir.org/2023/1/e48236
- JMIR 2020, https://www.jmir.org/2020/9/e19358
- JMIR Form Res 2024, https://formative.jmir.org/2024/1/e56332
- Phreesia at Health First, https://www.healthcareitnews.com/news/health-first-preregistration-tech-streamlines-processes-and-boosts-collections
- Ruan 2017, arXiv 1608.07323
- MediQ, arXiv 2406.00922
- Infermedica, https://developer.infermedica.com/docs/v3/diagnosis

**MEDLOG**
- doi:10.1038/s41586-026-11510-7
- arXiv 2510.04033
- https://medlogprotocol.ai
- https://medlogprotocol.ai/interoperability/telemetry.md
- https://github.com/mims-harvard/medlog (unreachable from here)

**Market**
- Acıbadem Teknoloji, https://www.acibadem.com.tr/kurumsal-bilgiler/acibadem-teknoloji/
- Sarus, https://sarushealth.com/
- Tandem at Memorial, https://tandemhealth.ai/product/integrations/memorial
- SGK payment cuts, https://dergipark.org.tr/en/download/article-file/2239932
- AXA + Opinion AI, https://www.dha.com.tr/kurumsal/axa-sigortadan-yapay-zeka-temelli-klinik-karar-destek-sistemi-2765828
- Extra-fee sanctions, https://www.alomaliye.com/2024/08/26/ozel-hastanelerde-fazla-ilave-ucret-alinmasiyla-ilgili-sgknin-yaptirimlari/
- Insurance figures, https://www.ekonomim.com/saglik/saglik-sigortaciligi-2025e-de-damga-vuruyor-sektor-yeni-bir-doneme-giriyor-haberi-833606
- e-Nabız guide, https://enabiz.gov.tr/document/KILAVUZ_.pdf
- HIMSS, https://www.himss.org/news-center/himss-and-ministry-health-turkiye-partner-advance-digital-health-transformation
- HealthTürkiye membership, https://www.ekonomim.com/ekonomi/healthturkiye-uyeligi-sarti-geldi-basvurmayan-saglik-turizminden-faydalanamayacak-haberi-828574
- USHAŞ portal, https://www.ekonomim.com/sirketler/ushas-tibbi-yazilim-cihaz-ve-sarf-malzemeleri-ihracati-icin-e-ticaret-portali-kuruyor-haberi-828545
- IHH, https://www.ihhhealthcare.com/our-reach/turkiye-europe
- HYKIST report, https://www.bundesgesundheitsministerium.de/fileadmin/Dateien/5_Publikationen/Gesundheit/Berichte/Schlussbericht_HYKIST.pdf
- KHZG, https://gkv-spitzenverband.de/media/dokumente/krankenversicherung_1/krankenhaeuser/abrechnung/zu___abschlaege/digitalisierung/DigitalisierungsabschlagsVb_mit_Anhaengen_1-4_20.08.2024.pdf
- Ärzteblatt, https://www.aerzteblatt.de/archiv/228398/Sprachbarriere-in-der-Notaufnahme-A-r-n-var-m
- Idana, https://idana.com/wp-content/uploads/2023/04/02082023_Pressemappe_Idana.pdf
- Abridge pricing estimate, https://sacra.com/research/abridge

Vendor figures are as reported by the vendor. Not legal advice.
