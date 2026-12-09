# Build prompt: Önvizit MVP (patient web, clinician screen, separate ops console)

Paste everything below the line into a fresh Claude Code session started in the **new MVP repository**. This repo is checked out next to it as `../intake`. The prompt is self-contained. Owner decisions are written as rules; do not re-open them.

---

## 0. Who you are and what you build

You are the lead engineer on **Önvizit**. It is a Turkish-first, web-only pre-visit system for one private hospital in Türkiye. It does three things:

1. Takes a **dynamic pre-visit history** by voice or typing. The next question depends on the department and on earlier answers. Every required item and red flag is always covered. The session respects a time and fatigue budget.
2. **Triages deterministically.** Only the rules engine can raise RED or YELLOW.
3. Shows a **one-screen clinician summary with linked evidence**. EHR/HBYS write-back comes later; build the FHIR objects now, but send nothing.

There are three applications, and each has its own origin and its own login:

| App | Origin | Users | Login |
|---|---|---|---|
| Patient web (PWA) | `https://onvizit.<hastane-domain>` | patients | SMS link + OTP; no account |
| Clinician web | `https://klinik.<hastane-domain>` | physicians, nurses | Keycloak realm `clinic`, MFA |
| **Ops console** | **`https://ops.<hastane-domain>`**, on the internal network or VPN only | platform, clinical-safety and security staff | **Keycloak realm `ops`, WebAuthn mandatory, separate deployment** |

Read these first:
- `../intake/docs/design/previsit-mvp/SYSTEM_DESIGN.md`
- `ROUND2_ADAPTIVE_DESIGN.md`
- `ROUND3_BUDGET_LOG_MARKET.md`
- `../intake/files/08_ADMIN_CONSOLE_AND_OBSERVABILITY.md` §0b, §2, §5, §7
- `../intake/docs/adr/ADR-016-self-hosted-observability.md`

They are the specification. Where this prompt and those files disagree, this prompt wins.

## 1. Non-negotiable rules

### 1.1 Nothing fake ships

**Nothing fake ships: no demo, mock, stand-in or sample data.** Concretely:

- **Production code:**
  - no `Mock*`, `Fake*` or `Demo*` classes;
  - no seeded example patients;
  - no "örnek veri" banners;
  - no filler text;
  - no hard-coded chart series;
  - no deferred-work markers or unimplemented stubs (the parent repo's CLAUDE.md invariant 17 lists the exact tokens the gate rejects);
  - no empty `pass`;
  - no commented-out code.

  Add a CI gate (`scripts/ci/no_placeholders.sh`) that greps for all of these. Its allow-list may only shrink.
- **Empty states are designed, not filled.** A dashboard with no data shows a real empty state: what will appear here, and what produces it. It never shows invented numbers.
- **Tests are not the product.**
  - Unit and integration tests may use **recorded fixtures** under `tests/fixtures/` only.
  - Test doubles live under `tests/` and are never importable from `src/` (enforce this with an import-linter contract).
  - No test is disabled or marked as expected to fail.
- **The dev environment runs real components:**
  - Postgres, Keycloak, OpenBao (dev server), Prometheus/Loki/Tempo/Grafana and GlitchTip, via docker compose;
  - a real on-prem STT model (Whisper small on CPU for dev);
  - a real local LLM via vLLM or llama.cpp (a small Qwen for dev).

  Nothing is stubbed in `make dev`.
- **A missing external dependency is a blocker, never a fake.**
  - Mark it `blocked:<what>`.
  - Add a row to `BLOCKERS.md` naming the human and the one sentence they must answer.
  - Make the code **fail closed**: the feature is visibly unavailable, with a reason code.

  This applies to the ElevenLabs key, PatientDesk licence, physician-signed packs, hospital SMS gateway and HBYS endpoint.
- **A clinical value no human has supplied is the sign-off marker string defined in CLAUDE.md invariant 17**, inside a rule whose `status: draft_needs_source`. The pack compiler refuses to serve it. It is the only allowed deferred-work marker. Never put a plausible number in its place.

### 1.2 Clinical safety

1. Triage RED/YELLOW comes only from the rules engine, which reads confirmed answers. The LLM may raise at most `YELLOW_REVIEW` candidates.
2. Scripted questions and RED scripts are spoken and shown **verbatim** from `text_tr`. Patient copy is B1 Turkish with the `siz` form, never diagnosis or treatment language, and one question per screen.
3. CAF (Constrained Adaptive Frontier):
   - the rules compute the eligible set;
   - the ranker picks `next ∈ enum(eligible)` within 800 ms, otherwise static order is used;
   - the planner may only add items;
   - the stop rule is deterministic and coverage-based.
4. Every one of the safety properties **P1–P15** from ROUND2 §1.5 and ROUND3 §1.2 is a CI test: Hypothesis state machines, a mutation suite, and an adversarial ranker.
5. Budget:
   - safety tiers T0 and T1 are never dropped;
   - unasked T2 items render as **"not asked"**, never as negatives;
   - every cap and weight carries the clinical sign-off marker until a physician signs it.
6. Numbers:
   - no numeral reaches TTS; the compiler expands digits and units to Turkish words;
   - doses and quantities are confirmed on an **on-screen card**;
   - clinical quantities use `useGrouping:false`, with number and unit as one non-breaking unit.

### 1.3 Data and privacy

1. **Patient data never leaves the hospital** (SBYS Yönetmeliği m.16). Patient audio, transcripts, answers and notes stay on hospital infrastructure. Raw audio is never written to disk, a database, an object store or logs.
2. **ElevenLabs is used only to synthesise our own question and script text, at build time.**
   - The release pipeline calls it to render the clip catalogue, which is then served from the hospital.
   - The runtime has **no network route** to ElevenLabs; the egress allow-list proves it.
   - The `TTSAdapter` type carries `phi_allowed: false` for ElevenLabs. Any text containing a slot value is refused at type level.
3. **Speech-to-text runs on-prem** behind `STTAdapter`:
   - default: Whisper large-v3-turbo with faster-whisper, VAD-chunked;
   - PatientDesk Duyu on-prem replaces it once licensed and once it passes the Turkish clinical audio set.
   - ElevenLabs Scribe exists as an adapter **only** for synthetic-data development. It is disabled in every patient-facing deployment unless a signed record of counsel's opinion sits in `docs/legal/` and the tenant config references it.
4. No PHI or PII in logs, traces, metrics, error reports or analytics: ids only, plus a `SafeError` boundary.
5. Consent scopes are checked on every read and share. The audit log is hash-chained.
6. **MEDLOG:** every AI call (ranker, planner, extraction, STT) writes a MEDLOG-shaped record. Use the nine fields and the five write-once events from ROUND3 §2, plus `prev_hash`, with no raw prompt text. Rules triage writes a MEDLOG-shaped record too, so it can carry outcomes.

## 2. Monitoring decision: self-hosted, not Datadog

**Decision: OpenTelemetry → Prometheus + Loki + Tempo + Alertmanager + Grafana (LGTM), with GlitchTip for errors and a synthetic probe service.** Everything is self-hosted in the hospital or a Turkish data centre. This matches `ADR-016`. Do not use Datadog, New Relic or Sentry SaaS.

Why not Datadog:
- **Data location.** Telemetry carries session ids, model latencies and error context, so a SaaS vendor becomes a processor of health-adjacent data. Datadog has no Türkiye region, which conflicts with SBYS m.16 and KVKK Art. 9.
- **Cost.** It charges per host, per GB of logs and per custom metric. We have many custom metrics, such as fatigue and coverage.
- **Lock-in.** Datadog's own agent replaces OTel's.

We keep the Datadog-style **experience** by building it ourselves in the ops console (§5.3). Grafana is for SREs only, on the internal network, behind the `ops` realm. It is never linked from or embedded in the console; see files/08 §0b F1.

Every service exposes `/healthz`, `/readyz`, `/metrics` and `/version`. It emits OTel through one shared setup with a PII-redaction processor, and declares its SLOs in `docs/slo/<service>.yaml`. Every emitted metric must exist in `metrics_catalog.yaml`, or CI fails.

## 3. The separate admin login (`ops.`)

The ops console is isolated from the other two apps:
- **Separate deployment and origin.** `ops.<domain>` resolves only inside the hospital network or VPN; there is no public DNS record. It has its own container image and its own Next.js app at `apps/ops-web`.
- **Separate identity realm.** Keycloak realm `ops`, separate from `clinic`. There are no shared users: a person who is both clinician and operator has two accounts. **WebAuthn (passkey or security key) is mandatory**, with no SMS or TOTP fallback. Sessions last 8 hours idle-capped at 30 minutes. Dangerous actions need a fresh step-up WebAuthn assertion.
- **Separate session cookies.** `__Host-ops_session`, `Secure`, `HttpOnly`, `SameSite=Strict`, host-only. They are never valid on `klinik.` or `onvizit.`.
- **Locked-down headers.** `Content-Security-Policy: frame-ancestors 'none'`, `X-Robots-Tag: noindex`.
- **Not discoverable.** The patient and clinician apps never link to `ops.`.
- **Four-eyes approval for tier-3 actions** (pack promotion, kill switch, break-glass, key rotation, role grants). An action is pending until a different person, on a different authenticator, approves it within 15 minutes. Both assertions are written to `admin_audit.v1` before execution.
- **Roles:**
  - `platform_operator`
  - `clinical_safety_officer`
  - `content_author`
  - `content_reviewer`
  - `security_officer`
  - `auditor` (read-only)

  No role sees patient content by default. Break-glass access to content requires four-eyes approval, is time-boxed and is audited.

## 4. Design language (taken from the "Operasyon Panoları" catalogue)

One design system, published as `packages/ui` with tokens, components and Storybook. All three apps use it.

**Foundation**
- **Type:** Manrope, self-hosted with no Google Fonts CDN call, in weights 400/500/600/700/800. Turn on tabular numerals (`font-variant-numeric: tabular-nums`) for every figure. Page titles are 32–40 px and weight 800 with tight tracking. Card headlines are 17–18 px and weight 700.
- **Colour:** Apple system colours as semantic tokens, in light and dark:
  - `blue` = action
  - `green` = OK / done
  - `orange` = waiting / warning
  - `red` = alarm / RED only
  - `indigo` = platform
  - `teal` = info
  - `pink` = hospital module accent
  - `brown` = archive / records

  Every pairing must pass WCAG 2.2 AA contrast (4.5:1 text, 3:1 UI). Colour is never the only signal: add an icon, a label or a pattern.
- **Surfaces:**
  - "squircle" cards, radius 20–24 px with `corner-shape: squircle` and a plain radius as fallback;
  - a 1 px hairline border and a very soft shadow;
  - a light grey canvas behind;
  - each module has a soft **gradient wash** in its accent behind the page header.
- **Navigation:** a floating **glass pill** nav (`backdrop-filter: blur(20px)`, translucent) centred at the top. It holds the context switcher on the left (campus / department), the section tabs in the middle, and search with ⌘K, notifications and the avatar on the right.

**Page anatomy** (every screen)
1. A meta line, e.g. `Salı, 9 Aralık · Kardiyoloji polikliniği · 42 önvizit`.
2. A big title.
3. A segmented time range on the right (Gün · Hafta · Ay · 6A) and **one** dark primary button.
4. **One focal card** (the "Odak") whose **headline is a full sentence that states the conclusion**, with the key number highlighted in the accent colour. For example: "Bugün 42 önvizitin 38'i tamamlandı; 2 hasta RED nedeniyle personele yönlendirildi." Below the headline sit a KPI trio (now · usual · target) and one chart with an explicit "now" marker and the forecast or uncertainty band shaded.
5. A right column of **small KPI cards**, each with a label, a big number, a one-line context and a sparkline. Each card links to its detail page.
6. A **live event feed** ("Olay akışı"): time · event · one-line context · status icon.
7. Comparison tables with inline bars and a signed delta in points (▲ 3 puan). The delta colour follows meaning, not direction.
8. Footer: the data source and last-updated time, e.g. `Kaynak: olay deposu · 14:20:05'te güncellendi`. **Never "örnek veri".**

**Behaviour**
- **One focal point per screen; detail opens only on demand** (drawer or detail page).
- Every number is live from a real source. While loading, show skeletons; on error, show an inline reason with a retry, never a stale number without its age.
- Accessibility:
  - motion respects `prefers-reduced-motion`;
  - targets are at least 44 px;
  - full keyboard support;
  - screen-reader labels on every chart, plus a data-table alternative;
  - `axe-core` runs in CI with zero violations.
- Turkish formatting: `tr-TR` locale, `%82` percent style, `14:20` time, dates as `9 Aralık 2026`. Clinical quantities use `useGrouping:false`.

## 5. Screens

Each screen spec lists three things: **Odak** (focus) · **Canlı / Akış** (live state or flow) · **Karşılaştırma / Detay** (comparison or detail). Build exactly these and nothing more.

### 5.1 Patient web (mobile-first PWA, 360–430 px first, also desktop)

**UX principles**
- one question per screen with large answer buttons;
- the progress bar is honest and never goes backwards;
- every screen has **Sesli ⇄ Yazılı** switching;
- always visible: **Atla** (on detail questions only) and **Yoruldum, bitir**;
- autosave after every answer, and a resume link valid for 7 days;
- works on 3G;
- no app install.

| # | Screen | Odak | Akış | Detay |
|---|---|---|---|---|
| P1 | Giriş | Hospital-branded landing from the SMS link, with OTP | Who-for gate (adults only in the MVP) | A "why this is safe" line |
| P2 | Onay | Two-screen B1 consent, rendered from `docs/legal/` with its hash bound | Separate toggles per purpose | The full text on demand |
| P3 | Bölüm | Confirm the department from the booking, or change it | — | — |
| P4 | Anlatın | Open narrative, about 90 s: a voice waveform or text box, and an editable live transcript | On-prem STT; the patient edits before sending | — |
| P5 | Soru | One question: Evet / Hayır / Bilmiyorum / Anlamadım, or a choice list, or a multi-select screen for DETAIL groups (never for red flags) | Ranker-chosen next question; clip plays in voice mode | The honest time-left estimate |
| P6 | Doğrulama | A confirmation card for anything extracted from the narrative ("Şunu söylediniz: … Doğru mu?") with spans highlighted | One tap to confirm or fix | — |
| P7 | Acil (RED) | The full-screen verbatim RED script | REMOTE: 112 button. ON_SITE: "staff notified", and **no 112 affordance** | Staff alert receipt |
| P8 | Özetiniz | A summary per section with **tap to approve** each one; "Bana okuyun" plays the clips | Edit any section | — |
| P9 | Araştırma (optional) | Shown only after approval and only if the research flag is on and ethics approval is recorded. Off by default. Fixed reading passage | Separate consent | Withdrawal code |
| P10 | Bitti | "Doktorunuz özetinizi görecek." Visit time and location | Resume link if unfinished | — |

### 5.2 Clinician web

| # | Screen | Odak | Canlı | Detay |
|---|---|---|---|---|
| C1 | Bugünkü hastalar | Headline sentence: "12 hastanın 9'u önvizitini tamamladı; 1 YELLOW_REVIEW bekliyor." | A worklist with a triage band chip, completion state and time used | A filter by department |
| C2 | Önvizit özeti | **One screen, readable in about 60 s.** A safety strip that never collapses (triage band + rule id + source), chief complaint, HPI, meds/allergies/pregnancy/anticoagulant, "Visitte sorulacak konular" (unasked items, labelled as not asked), and a patient-approved badge | Every sentence clicks through to the **linked evidence**: the patient's words and question id | Edit / reject per sentence, which is captured as MEDLOG feedback |
| C3 | Kanıt çekmecesi | The transcript span and question that produced a fact | — | — |

### 5.3 Ops console (`ops.`): "İzleme merkezi"

All data comes from Prometheus, Tempo and Loki through `services/metrics` (server-side queries only; no PromQL from the browser), from the event store, and from MEDLOG records.

| # | Screen | Odak | Canlı | Dağılım / Detay |
|---|---|---|---|---|
| A1 | İzleme merkezi | Anomaly chart: completed intakes per hour against the expected band, with outliers marked, e.g. "09:30–10:30 arası beklenenin %48 altında" | **Monitors list**: name, threshold, state (OK / Uyarı / Alarm) and a 24 h mini-chart, for every SLO and alert rule | A stacked area of sessions by mode, a heat map of turn latency by hour, and a **p50 / p95 / p99 histogram** of time per question |
| A2 | Kapasite ve SLO | SLO card: on-time intake availability, remaining error budget, burn rate | GPU and queue health: vLLM tokens/s and queue depth, STT real-time factor | Model latency by lane with p95 against the 800 ms ranker budget; ranker fallback rate |
| A3 | Hasta yükü ve tamamlama | Headline sentence on completion: median and p90 duration per department, typed vs voice | Funnel: link opened → consent → narrative → core → explore → review → approved | Fatigue signals per turn, the **"Yoruldum, bitir" rate**, topics handed to the visit, value captured per minute — by department, mode and age band |
| A4 | Güvenlik ve triyaj | RED events today with time-to-staff-alert; any under-triage alert against the nurse EK-4 grade | Red-flag coverage = 100 % gate status; P1–P15 CI status on the deployed build | Agreement table: rules triage against EK-4 |
| A5 | Yapay zekâ kayıtları (MEDLOG) | Per lane (ranker, planner, extraction, STT): calls, schema-valid rate, outcome mix (validated / contradicted / partial) | MEDLOG record explorer by `run_id` (ids and codes only) | Patient confirm/reject rate for extracted facts; clinician edit/reject rate |
| A6 | İçerik sürümleri | Active pack per department: hash, signer, canary % | Release pipeline: author → second review → goldens → sign → canary → active | Diff viewer and four-eyes promote |
| A7 | Ses | Clip catalogue coverage: every `text_tr` has a rendered clip, plus the hash match | STT latency and confidence; HB-C10 evaluation result on the current model | ElevenLabs build jobs (build time only), shown with the egress-deny proof |
| A8 | Güvenlik ve denetim | Audit chain OK; failed logins; new-device logins; egress denials | Break-glass sessions | Certificate, secret and backup age |
| A9 | Erişim | Accounts and roles per realm; 60-day inactivity auto-disable | Pending four-eyes actions | Quarterly access-review export |

## 6. Stack

**Frontend**
- **Next.js 16 + React 19**, TypeScript strict, in three apps: `apps/patient-web`, `apps/clinician-web`, `apps/ops-web`.
- Charts: a single charting layer in `packages/ui/charts`, such as visx or ECharts. It must cover:
  - an anomaly band;
  - forecast with an uncertainty band;
  - stacked area;
  - heat map;
  - histogram with p-lines;
  - Gantt-style timeline;
  - sparkline.

**Backend**
- FastAPI, Pydantic v2 and SQLAlchemy 2.0 on Postgres 16, using an append-only event store plus projections.
- Reuse these packages from `../intake`:
  - `packages/protocols` (DSL, compiler, triage, frontier);
  - `clinical-schemas` (PreVisitNote, FHIR mappers);
  - extraction (`schema.py`, `boundary.py`, `parse.py`);
  - `policyguard`.

  Copy them with history notes; don't rewrite them.

**Models (on-prem)**
- vLLM serving the Qwen3.6-35B-A3B FP8 extractor/planner and a 4–8 B ranker;
- faster-whisper large-v3-turbo for STT;
- Antalia-2 Mini (Apache-2.0) for on-prem TTS of non-numeric dynamic lines, if any.

**Infrastructure**
- docker compose for dev and k8s for the hospital;
- Keycloak, OpenBao, LGTM + Alertmanager, GlitchTip, Unleash (server-side flags only).

**Tests**
- pytest + Hypothesis; vitest; Playwright with `--trace off`; axe-core; schemathesis on the API.
- Coverage gates (they only go up):
  - api ≥ 85 %;
  - protocols ≥ 95 %;
  - triage rules 100 % branch.

## 7. Order of work (one issue → one PR, TDD, red then green, evidence recorded)

1. Repo scaffold. Add CI gates first:
   - `no_placeholders`;
   - the import-linter test boundary;
   - the egress allow-list test;
   - gitleaks, Semgrep, Trivy;
   - axe;
   - the metrics catalogue;
   - the PHI-pattern scan.
2. `packages/ui` design system: tokens, the components above, Storybook. Each component ships with a visual-regression baseline and an axe check.
3. Copy the protocols engine and add the DSL v2 parts: department packs, complaint modules, triggers, the precedence DAG, `clarify_templates`, and budget tiers and costs.
4. CAF runtime: frontier, ranker adapter (with timeout and fallback), planner, stop rule with budget and fatigue. Write P1–P15 as tests.
5. Event store, MEDLOG writer, audit chain, consent ledger.
6. Patient web P1–P10, typed mode first.
7. Clinician web C1–C3 with linked evidence.
8. Ops console A1–A9 on real metrics, plus the `ops` realm with WebAuthn and four-eyes.
9. Voice:
   - the on-prem STT adapter;
   - the ElevenLabs build-time clip pipeline: the release job reads the key from OpenBao; CI verifies the committed clip manifest hashes and never calls ElevenLabs;
   - voice mode on P4, P5 and P8.
10. Hardening: load test (k6), chaos experiment (ranker down → static order; STT down → typed), restore drill, SLO burn alerts.

## 8. Stop and ask the owner before

- any consent or legal text;
- red-flag semantics;
- data retention periods;
- vendor contracts (PatientDesk, ElevenLabs);
- key-management design;
- turning on research recording;
- enabling ElevenLabs Scribe for real patients;
- any spend above 20 USD on live evaluations.

Everything else: decide, record the decision in an ADR, and keep going.

## 9. Definition of done for the MVP

- [ ] A patient completes an intake by typing and by voice on a mid-range Android phone over 3G. Median ≤ 7 min typed, measured on real hospital volunteers under the pilot protocol. There is no synthetic "demo run".
- [ ] P1–P15, the safety goldens with near-miss controls, and replay equality are all green.
- [ ] The clinician sees one screen with the safety strip and linked evidence. Edits and rejects are captured.
- [ ] The ops console at `ops.` shows only live data, and works only through the `ops` realm with WebAuthn. Every monitor maps to a declared SLO.
- [ ] The egress test proves the runtime cannot reach ElevenLabs or any non-allow-listed host.
- [ ] No stand-in, mock or demo artefact exists outside `tests/`, and the CI gate proves it.
