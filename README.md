<div align="center">

# PriorProof

### Every change tracked. Every rupee explained.

**Evidence-backed claim integrity & revenue assurance for hospitals**

![Prototype](https://img.shields.io/badge/status-hackathon%20prototype-0f766e)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-22%20LTS-43853D?logo=node.js&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)
![LangGraph](https://img.shields.io/badge/LangGraph-agentic%20AI-176e62)
![Expo](https://img.shields.io/badge/Expo-SDK%2058-20232a?logo=expo)
![Local AI](https://img.shields.io/badge/AI-local%20Ollama%20or%20mock-0f766e)

[Quick start](#quick-start) · [Live demo walkthrough](#claim-integrity-demonstration) · [What we built](#current-deliverables) · [Architecture](#how-it-works) · [Privacy](#privacy-and-security) · [Results](#evaluation-and-testing)

<img src="docs/readme-assets/claim-journey.gif" alt="Animated fictional claim journey: authorization gap, payment discrepancy, verified reconciliation" width="100%" />

*13th PROTOCOL AI Hackathon 2026 · Synthetic-data demonstration*

</div>

> [!IMPORTANT]
> **Use fictional data only.** PriorProof is a working healthcare administration prototype, not a production-approved healthcare system. No real insurer transaction, medical decision, financial transfer or binding coverage determination occurs. Demo credentials and LAN HTTP are unsuitable for real patient records.

## Quick start

**New to the repository? Start here.** The recommended first run uses deterministic mock extraction and a deterministic agent planner. No GPU, cloud API key, paid service, mobile phone or Ollama model is required. Once dependencies are installed, the demo can run offline.

### 1. Install the prerequisites

| Required for the web demo | Version / installation |
|---|---|
| Git | [Download Git](https://git-scm.com/downloads) |
| Node.js and npm | [Node.js 22 LTS](https://nodejs.org/en/download), version 22.13 or newer within 22.x |
| Python | [Python 3.10+](https://www.python.org/downloads/), with `venv` and `pip` |
| OpenSSL | Available through your OS package manager |
| Browser | Modern Chrome, Firefox, Edge or equivalent |
| Tesseract OCR | Optional for text PDFs; required for image and scanned-PDF OCR. Install English language data. |

On Ubuntu/Debian (install Node.js 22 separately using the official instructions):

```bash
sudo apt update
sudo apt install git python3 python3-venv python3-pip openssl tesseract-ocr tesseract-ocr-eng
node --version
npm --version
python3 --version
tesseract --version
```

On macOS, Homebrew users can install `git python@3.12 node@22 openssl tesseract` with `brew install`; ensure Node 22 and Python are on your PATH. On Windows, use WSL2 with Ubuntu for the Bash commands below. Native Windows setup is not independently verified. WSL networking may require separate LAN configuration for the phone demo.

### 2. Clone and install

```bash
git clone https://github.com/Spinachboul/priorproof.git
cd priorproof
npm ci
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cd ..
```

Internet access (or populated package caches) is required for dependency installation.

### 3. Run the backend — Terminal 1

From the repository root:

```bash
cd backend
DATABASE_PATH=./data/phase3-demo.db \
UPLOAD_DIR=./data/phase3-uploads \
DEMO_LOGIN_ENABLED=1 AI_PROVIDER=mock AGENT_PLANNER=disabled \
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Keep this terminal running. Verify [API health](http://127.0.0.1:8000/api/health) in your browser. A JSON response confirms connectivity. Startup creates/migrates the local SQLite database and seeds a fictional case if needed.

### 4. Run the website — Terminal 2

Open a second terminal at the repository root:

```bash
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000 NEXT_TELEMETRY_DISABLED=1 npm run dev:demo
```

Open **[http://127.0.0.1:3000](http://127.0.0.1:3000)**. Automatic demo sign-in is enabled. Use the same `127.0.0.1` hostname in browser and API URLs.

<details>
<summary>Prefer a production-style frontend build?</summary>

```bash
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000 NEXT_TELEMETRY_DISABLED=1 npm run build:demo
NEXT_TELEMETRY_DISABLED=1 npm run start
```

The frontend demo flag and API URL are embedded at build time. Rebuild when changing them. This is a production-style build of the **fictional demo**, not a production-secure hospital deployment.

</details>

### 5. Choose a demo

| Open locally | What you will see |
|---|---|
| [Complete financial journey](http://127.0.0.1:3000/workspace?case=financial) | Flag a ₹45,000 authorization gap, investigate an ₹8,000 payment variance, reconcile it, export reports. |
| [Guided pre-authorization](http://127.0.0.1:3000/workspace?case=guided) | Resolve missing insurance ID and conflicting admission dates, then generate a draft. |
| [Privacy and Trust Centre](http://127.0.0.1:3000/trust) | Privacy screening, audit activity and regulatory readiness. |
| [Evaluation](http://127.0.0.1:3000/evaluation) | Published synthetic benchmarks and sample files. |

## The problem

When a family is worried about a loved one's recovery, it should not have to make sense of unexplained insurance deductions and fragmented paperwork as well.

Hospitals must reconcile medical records, authorizations, revised estimates, bills, contract terms and payments. Information can arrive late, change over time or contradict another source. Staff often have to investigate discrepancies manually. The consequences can include rework, delayed administrative resolution, potential revenue leakage and financial uncertainty for patients.

PriorProof helps staff track and verify the **entire documented financial journey**, not just prepare an insurance form. The insurer remains responsible for coverage and authorization; doctors remain responsible for clinical decisions.

## Market opportunity

India's health insurance ecosystem is large enough that even a small improvement in administrative quality deserves investigation.

| FY 2024–25 | India: general and health insurers |
|---|---:|
| Health insurance premiums (excluding personal accident and travel) | ₹1,17,505 crore |
| Health insurance claims settled | 3.26 crore |
| Claims paid | ₹94,248 crore |
| Cashless-only share of settled claims by count | 57.96% |
| Cashless-only claims settled | 188.95 lakh |
| Cashless-only payments | ₹62,537 crore |

Source: [IRDAI Annual Report 2024–25](https://lifeinscouncil.org/component/IRDAI%20Annual%20Report%202024-25.pdf), §§ I.6.5.1 and I.6.5.5, Tables I.25 and I.28, printed pp. 39 and 42. These are annual premium/claims **flows**, not market capitalization, software TAM, or PriorProof revenue.

**Why now?** [IRDAI's 29 May 2024 health insurance master circular](https://irdai.gov.in/document-detail?documentId=4942918) prescribes one hour for cashless authorization decisions after receipt of a request and three hours for final discharge authorization after receipt. PriorProof targets preparation and verification work, not the insurer's decision clock. A [2025 peer-reviewed study of PM-JAY/MJPJAY in Maharashtra](https://doi.org/10.1186/s12913-025-12450-0) identified documentation-related delays and administrative barriers in public insurance workflows. It does not quantify PriorProof's impact.

### Who benefits and why would they pay?

| Stakeholder | Intended benefit |
|---|---|
| Hospital insurance desk | Less repetitive verification; explicit outstanding tasks |
| Hospital finance / CFO / COO | Traceable payment variances and revenue assurance |
| Patients and families | Clearer explanations of verified responsibility and disputed amounts |
| Insurers and TPAs | Potentially more consistent, evidence-backed submissions |
| Compliance and IT | Local processing options, auditability and privacy controls |

Initial buyer hypothesis: private multispeciality hospitals with an existing insurance desk and billing system. Potential ecosystem participants include Apollo, Fortis, Max, Manipal, Yatharth, Star Health, HDFC ERGO, Niva Bupa and Medi Assist. None is represented as a customer or partner.

**Illustrative economics:** 50 cases/day × 30 days × 10 minutes saved × ₹200/hour / 60 = ₹50,000/month of staff capacity value. At a hypothetical ₹15,000 monthly fee, that is ₹35,000/month before hardware, integration, training and support. These are assumptions, not measured cash savings. Financial recovery must be measured separately; a flagged variance is not necessarily recoverable. The `/business-value` page allows alternative inputs. At ₹1.8 lakh annual contract value, 100 paying hospitals would imply ₹1.8 crore ARR; this is a scenario, not a forecast or validated TAM.

## Novelty and competitive positioning

PriorProof's candidate USP is **a versioned, source-linked financial verification layer that works alongside existing hospital software and separates hospital revenue questions from patient liability.** It combines the following mechanisms:

| Mechanism | Why it matters |
|---|---|
| Claim Digital Twin | Retains authorization and financial event history instead of silently replacing prior values. |
| Authorization Drift Intelligence | Compares recorded authorization with revised treatment estimates and flags differences for review. |
| Financial Evidence Graph | Shows source pages and calculation lineage for amounts and findings. |
| Deterministic financial reasoning | Computes money in integer INR paise; missing or conflicting evidence yields uncertainty. |
| What-if resolution | Simulates administrative changes without modifying actual records. |
| Patient financial transparency | Keeps documented patient responsibility separate from a disputed insurer payment. |
| Human-governed agent | Pauses for new documents or staff confirmation; does not transact or decide coverage. |
| Local-first privacy | Offers local inference and masked text previews; does not require a cloud LLM API. |

Indian competitors such as [Vitraya](https://www.vitraya.com/for-hospitals), [IHX](https://www.ihx.in/), [PreAuth](https://preauth.in/) and [HRCM](https://www.hrcm.in/) already offer overlapping claims, authorization or revenue-cycle capabilities. US vendors such as [Waystar](https://www.waystar.com/our-platform/denial-prevention-recovery/) and [MD Clarity](https://www.mdclarity.com/revfind) demonstrate the importance of denial recovery and contract-based payment verification. The proposed differentiation is the combination above, **not** an exclusive invention, proven superiority or a claim of being first in India. See the public `/market` page and [commercial pilot plan](docs/claim-integrity-commercial-pilot.md).

## Current deliverables

| Service | Working prototype scope |
|---|---|
| Document intake and OCR | PDF, PNG, JPEG; web upload and Expo capture; unreadable-page indicators |
| Insurance preparation | Label-based extraction, checklist, conflict resolution, human-reviewed pre-authorization draft |
| Evidence intelligence | Source document, page, excerpt, reviewed values; financial calculation lineage |
| Claim lifecycle | Versioned estimate/authorization, bill, agreement, settlement and payment events |
| Revenue assurance | Supported financial rules, exact arithmetic, potential variance and outstanding payment findings |
| Administrative simulation | Authorization, estimate and additional payment what-if comparisons |
| Agentic resolution | Persistent preparation and claim integrity modes, task review and resume |
| Payer intelligence | Fictional profile, proposal/approval and explicit version pinning in eligible synthetic cases |
| Outcome intelligence | Case-scoped simulated outcomes and candidate checklist improvements |
| Patient transparency | Minimized financial summary, staff review and PDF export |
| Reporting | Pre-authorization draft, claim integrity report, discrepancy investigation packet, patient summary and JSON privacy summary |
| Privacy | Identifier screening, masked text preview, purpose records, audit, retention, deletion and rights register |
| Mobile | Shared cases, QR navigation, capture, tasks, PDF workflow and compact financial summary |
| Public website | Product, industry research, patient story, solutions, market, business value, trust and evaluation |

**Not delivered:** production hospital/insurer or NHCX integrations, real payer catalog, bulk remittance/CSV ingestion, cross-case finance dashboard, live outcomes training, independent security assessment or production identity management. The public pages work without sign-in; private data endpoints require a valid session.

## Claim Integrity demonstration

Open the [financial journey](http://127.0.0.1:3000/workspace?case=financial). Use **Claim Integrity** and confirm the next fictional document in order. All amounts below are synthetic, not actual recovered revenue.

| Step | Do this | Expected result |
|---|---|---|
| 1 | Confirm admission, initial estimate ₹85,000, authorization ₹70,000 | Initial authorization retained |
| 2 | Confirm revised estimate ₹1,15,000 | ₹45,000 estimate-to-authorization gap |
| 3 | What-if: revised authorization ₹90,000 | Hypothetical ₹25,000 gap; actual authorization stays ₹70,000 |
| 4 | Confirm enhancement request and revised authorization | ₹90,000 recorded; old version retained |
| 5 | Confirm final bill and fictional agreement | Gross ₹1,15,000; adjustment ₹15,000; allowable ₹1,00,000; patient ₹10,000; expected insurer ₹90,000 |
| 6 | Confirm settlement and first receipt ₹82,000 | ₹8,000 potential payment variance; patient responsibility remains ₹10,000 |
| 7 | Open evidence graph; optionally start integrity review | Source pages, calculation inputs and staff tasks |
| 8 | Simulate additional ₹8,000 payment | Actual receipts stay ₹82,000 |
| 9 | Confirm separate fictional receipt and amended advice, then resolution | ₹90,000 total receipts; variance clears under the supplied terms |
| 10 | Record supported synthetic outcomes, review current report and export PDFs | Historical investigation retained; patient amount unchanged |

**Reset:** use **Reset financial journey** to remove only the marked fictional case, subject to retention restrictions. On ordinary cases, first confirm synthetic financial processing in Case privacy, then upload `Financial claim evidence`, select the event type, source page and relevant supersession or original receipt. See the [structured source contract](docs/claim-integrity-architecture.md).

## Guided pre-authorization demonstration

Open the [guided case](http://127.0.0.1:3000/workspace?case=guided).

1. Select **Start preparation** in Agent Activity. The agent pauses for the missing insurance identification.
2. Upload the [fictional membership card](http://127.0.0.1:3000/evaluation/aarav-membership.pdf) under **Insurance identification**, then process documents if prompted.
3. Confirm the update and resume. Inspect the two admission-date source records.
4. Verify **26 November 2026** from the admission note and reject **27 November 2026** from the treatment plan. Confirm and resume.
5. Approve draft preparation when the readiness checks pass; preview and download the PDF. Any submission is a local simulation only.

The prepared case can be reset in Trust Centre by deleting patient ID `DEMO-GUIDED-1024` and reopening the guided demo. Do not delete unrelated cases. See the [extended developer guide](docs/readme-developer-reference.md#three-minute-guided-demo) for the manual alternative.

## How it works

```mermaid
flowchart TD
    W[Next.js web workspace] --> API[FastAPI authenticated API]
    M[Expo mobile capture] --> API
    API --> D[Document intake and local storage]
    D --> OCR[PyMuPDF and Tesseract OCR]
    OCR --> X[Mock extraction or local Ollama]
    X --> E[Source-linked evidence validation]
    E --> R[Readiness and claim integrity rules]
    R --> F[Integer-paise reconciliation]
    R --> A[Bounded LangGraph workflow]
    F --> A
    A --> H{Staff review required?}
    H -->|Yes| U[Upload or verify evidence]
    U --> API
    H -->|No / approved| P[Reviewed drafts and financial reports]
    API --- DB[(SQLite)]
    A --- DB
```

### The agentic AI behind the scenes

<img src="docs/readme-assets/agent-loop.gif" alt="Animated agent workflow: inspect, validate, identify gap, pause, staff verify, resume, prepare review" width="100%" />

One bounded LangGraph workflow supports preparation and integrity review modes. It inspects the case revision, checks prerequisites, invokes existing extraction/evidence or reconciliation tools, creates eligible staff tasks, then pauses. A staff action must explicitly confirm the current revision before the run resumes. Checkpoints and tool-result references persist in SQLite.

| Layer | Responsibility |
|---|---|
| OCR / LLM | Extract readable text; propose structured fields. No payment or submission tools. |
| Evidence validator | Requires supported labelled values and exact source quotes; unsupported proposals are rejected. |
| Deterministic engines | Required documents, conflict checks, readiness, versioned financial state and integer-paise arithmetic. |
| Optional local planner | Prioritizes eligible staff task types using task kinds, option numbers and counts only. Deterministic fallback is labelled in the trace. |
| LangGraph executor | Coordinates bounded actions; durable pause/resume, revision-bound confirmations and trace. |
| Staff | Verify sources, choose resolutions, approve current report and control financial updates. |

Each activation uses a 45-second cooperative execution budget, and each run is bounded to 36 tool steps. Use a single backend worker for the current demo. A missing or invalid planner response falls back to deterministic task selection. The extraction provider (`AI_PROVIDER`) and planner (`AGENT_PLANNER`) are independently configured.

**Important:** evidence attribution establishes a match to supplied source text, not authenticity of the document. The current parser is intentionally narrow and may miss unstructured or deceptive content. A what-if calculation is not formal causal inference, denial prediction or insurance approval. Readiness is administrative, not clinical and not a probability of coverage.

## Technology stack

| Layer | Technologies |
|---|---|
| Web | Next.js 15, React 19, TypeScript, CSS, Lucide, QRCode |
| Mobile | Expo SDK 58, React Native, Expo Router, TanStack Query, SecureStore, Camera, Document Picker |
| API | Python, FastAPI, Uvicorn, Pydantic |
| Document processing | PyMuPDF, Pillow, Tesseract / pytesseract |
| AI inference | Local Ollama (default `qwen3:4b`), deterministic mock provider |
| Orchestration | LangGraph, langgraph-checkpoint-sqlite |
| Persistence | SQLite, local protected document storage |
| PDF generation | ReportLab |
| Evaluation | Python unittest, synthetic fixtures, JSON benchmark results, Node ROI tests |

Versions are resolved by the existing [web manifest](package.json), [mobile manifest](mobile/package.json) and [backend requirements](backend/requirements.txt). No new service is required for the demo.

## Optional: run real local AI

Install [Ollama](https://ollama.com/download), then download a model while online:

```bash
ollama pull qwen3:4b
# If the Ollama server is not already running, in a separate terminal:
ollama serve
```

Stop the mock backend first. From the repository root:

```bash
cd backend
DATABASE_PATH=./data/phase3-demo.db \
UPLOAD_DIR=./data/phase3-uploads DEMO_LOGIN_ENABLED=1 \
AI_PROVIDER=ollama AGENT_PLANNER=disabled \
OLLAMA_BASE_URL=http://127.0.0.1:11434 OLLAMA_MODEL=qwen3:4b \
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Omit `AGENT_PLANNER=disabled` to allow the optional local planner. No paid cloud LLM is needed. Inference can run on CPU; hardware and model size affect latency. For slower runs set `OLLAMA_TIMEOUT_SECONDS=120` (supported range up to 180 seconds). The published Ollama benchmark used `qwen2.5:3b`, not the default `qwen3:4b`.

## Optional: run the mobile app

Install [Expo Go](https://expo.dev/go) compatible with SDK 58 on your phone. Keep the phone and laptop on the same trusted Wi-Fi. Stop the previous web/backend servers first. From the repository root:

```bash
npm ci --prefix mobile
```

Find your laptop's Wi-Fi IPv4 address. Linux example (repeat in each terminal):

```bash
LAN_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") {print $(i+1);exit}}')
printf '%s\n' "$LAN_IP"
ip -4 -br addr
```

If the route points to a VPN or another interface, set `LAN_IP` manually to the Wi-Fi address. On macOS use Network Settings to find it and `export LAN_IP=YOUR_WIFI_IPV4` in each terminal.

**Terminal 1 — API (from repo root):**

```bash
cd backend
DATABASE_PATH=./data/phase3-demo.db UPLOAD_DIR=./data/phase3-uploads \
DEMO_LOGIN_ENABLED=1 AI_PROVIDER=mock AGENT_PLANNER=disabled \
CORS_ORIGINS="http://$LAN_IP:3000" \
.venv/bin/python -m uvicorn app.main:app --host "$LAN_IP" --port 8000
```

**Terminal 2 — Website (from repo root):**

```bash
NEXT_PUBLIC_API_URL="http://$LAN_IP:8000" NEXT_TELEMETRY_DISABLED=1 npm run build:demo
NEXT_TELEMETRY_DISABLED=1 ./node_modules/.bin/next start --hostname "$LAN_IP" --port 3000
```

**Terminal 3 — Expo (from repo root):**

```bash
cd mobile
LAN_IP=$(ip -4 route get 1.1.1.1 | awk '{for(i=1;i<=NF;i++) if($i=="src") {print $(i+1);exit}}')
: "${LAN_IP:?Set LAN_IP to your laptop’s Wi-Fi address}"
EXPO_PUBLIC_API_URL="http://$LAN_IP:8000" npx expo start --go --lan
```

1. On your phone, open `http://YOUR_WIFI_IPV4:8000/api/health` and confirm JSON. Then open the website at `http://YOUR_WIFI_IPV4:3000`.
2. Scan Expo's development QR with Expo Go (or iOS camera), confirm the API address, and tap **Sign in as demo user**.
3. On the web guided case, click **Show case QR**. In Expo, tap **Scan case QR**; the case QR contains only the opaque case ID, not the patient name or a token.
4. Open Agent tasks, upload the fictional membership PDF from the local website (`/evaluation/aarav-membership.pdf`) or take a clear photo, then confirm and resume. Watch the web view update (polling approximately every four seconds).
5. Review the remaining date conflict and approve the draft on the web. Open **Draft packet** on mobile to preview/save/share. For financial cases, Expo can capture financial evidence, show a compact summary and resume tasks after web verification.

The development QR opens the app; the case QR opens a case after authentication. Both clients use the same backend and shared demo identity. Metro uses port 8081 by default; the API uses 8000, not the standalone mobile fallback 8001. LAN HTTP is unencrypted. Keep this mode isolated and use only fictional data. See [cross-device reference](docs/readme-developer-reference.md#cross-device-demo).

## Privacy and security

PriorProof implements prototype safeguards informed by India's Digital Personal Data Protection Act, 2023 and DPDP Rules, 2025. The repository's [regulatory mapping](compliance/regulatory-readiness.md) records relevant references and phased commencement dates. This is **not a legal compliance certificate**, a HIPAA/ISO certification or an independent penetration test.

| Control | Current behaviour | Remaining limitation |
|---|---|---|
| Purpose and authorization | Staff-selected purpose, basis, notice version and timestamp | Staff confirmation is not proof of valid patient consent or lawful basis |
| Data minimization | Eligible labelled input sent to local inference; minimized patient/privacy summaries | Original records contain sensitive information |
| Confidentiality | Authenticated document and report access; masked extracted-text preview | Preview does not securely redact original PDFs; shared demo identity |
| Audit | Pseudonymous actor/session and object IDs, time, outcome; excludes source text and values | Production-grade monitoring, identity attribution and retention review needed |
| Retention/deletion | Case-scoped deletion, review dates and legal holds; cleanup retry | External exports/backups require separate handling |
| Rights and grievances | Request register and resolution metadata | Actual fulfillment and identity verification require hospital processes |
| Upload and AI safety | Signature, file/page/pixel limits; source validation and bounded tools | Not comprehensive malware detection, document authentication or prompt-injection immunity |
| Transport and storage | Local file storage; signed bearer sessions expire after 12 hours or API restart | LAN HTTP unencrypted; production TLS, encryption at rest, individual accounts/RBAC/MFA required |

References: [Privacy notice](compliance/privacy-notice.md) · [Data inventory](compliance/data-inventory.md) · [Retention policy](compliance/retention-policy.md) · [DPDP readiness](compliance/regulatory-readiness.md).

### Try the privacy workflow

In the guided case, open **Case privacy and confidentiality** and inspect the notice/purpose. In Documents choose **Upload fictional privacy record** or download [the sample PDF](http://127.0.0.1:3000/evaluation/aarav-privacy-record.pdf) and upload under **Other supporting documents**. Inspect the masked text, review or flag findings, and compare the protected original. Download the JSON summary, inspect Trust Centre audit events and optionally record a rights request or retention hold. This is a fictional exercise; masking does not alter the original PDF.

## Evaluation and testing

Published repository results (not independently rerun for this README):

| Extraction benchmark (10 synthetic cases each) | Mock rules | Ollama `qwen2.5:3b` (CPU) |
|---|---:|---:|
| Field extraction F1 | 100% | 92.1% |
| Field recall | 100% | 85.3% |
| Accepted evidence correctness | 70/70 | 60/60 |
| Missing-document detections | 3/3 | 3/3 |
| Conflict detections | 2/2 | 1/2 |
| Mean case processing time | 130.24 ms | 31.77 s |

The real-model run missed 10 expected field values and one conflict. Label-aligned fixtures favor the deterministic mock; these results do not establish generalization, clinical correctness or hospital productivity.

| Deterministic financial benchmark | Recorded result |
|---|---:|
| Exact scenarios | 16/16 |
| Exact expected values | 28/28 |
| Correct unknown handling | 11/11 |
| Supporting event reference checks | 98/98 |
| Drift / variance fixture detection | 2/2 each |
| Mean calculation time (not end-to-end) | 0.0108 ms |

Verified inputs are supplied directly to the financial benchmark. No real-world outcome is measured. The [development report](docs/claim-integrity-development-report.md) reports 50 backend tests passed, six ROI tests passed, web/mobile TypeScript and Next.js build passed, 20 Expo Doctor checks and Android/iOS export builds passed. Physical phone/camera/LAN pairing and live Ollama inference were not verified in that development run.

### Reproduce the checks

From the repository root, after installing prerequisites:

```bash
npm run test:roi
./node_modules/.bin/tsc --noEmit --incremental false
NEXT_TELEMETRY_DISABLED=1 npm run build
(cd backend && .venv/bin/python -m unittest discover -s tests -v)
```

```bash
# Reproduce synthetic benchmarks (writes local result files)
backend/.venv/bin/python evaluation/generate.py
backend/.venv/bin/python evaluation/run.py --provider mock
backend/.venv/bin/python evaluation/run_integrity.py --output public/evaluation/results-integrity.json
# Optional, with local Ollama running and the model downloaded:
OLLAMA_BASE_URL=http://127.0.0.1:11434 backend/.venv/bin/python evaluation/run.py --provider ollama --model qwen3:4b
```

Use `--case injection` for a small extraction test. Preserve committed benchmark results if you are comparing runs; the generated outputs can replace local copies. To reproduce the published model choice use `qwen2.5:3b` after pulling it, with hardware/timing differences expected.

```bash
# Mobile checks, after npm ci --prefix mobile
cd mobile
npm run typecheck
npx expo-doctor@latest
npx expo export --platform all
```

`expo-doctor@latest` may require internet access. See [mock JSON](public/evaluation/results-mock.json), [Ollama JSON](public/evaluation/results-ollama.json), [integrity JSON](public/evaluation/results-integrity.json), and [synthetic documents](public/evaluation/synthetic-cases.zip).

## Repository map

```text
priorproof/
├── app/                         # Next.js pages, workspace, agent UI
│   ├── claim-integrity.tsx      # Financial lifecycle / what-if interface
│   ├── workspace/              # Case preparation and review
│   ├── trust/                  # Privacy and regulatory readiness
│   └── evaluation/             # Published benchmark visualization
├── backend/
│   ├── app/
│   │   ├── main.py              # API, authentication, intake, extraction
│   │   ├── agent.py             # Bounded LangGraph workflow
│   │   ├── readiness.py         # Administrative checks
│   │   ├── claim_integrity.py   # Versioned events and case-scoped APIs
│   │   ├── financial_reconciliation.py # Exact money and findings
│   │   ├── payer_profiles.py    # Versioned fictional rules
│   │   ├── outcome_intelligence.py # Synthetic feedback
│   │   ├── integrity_reports.py # Financial PDF reports
│   │   ├── privacy.py           # Identifier screening and rights
│   │   └── audit.py             # Activity metadata
│   ├── tests/                   # Regression and integrity tests
│   └── requirements.txt
├── mobile/                      # Expo native client
├── evaluation/                  # Synthetic fixture generation and runners
├── public/evaluation/           # Published fixtures and results
├── compliance/                  # Draft privacy and regulatory documentation
└── docs/                        # Architecture, pilot plan, development report
```

## API and developer reference

The FastAPI demo protects case endpoints with bearer authentication. The health and login routes are public. Full financial schemas, source contract and API list are in [Claim Integrity architecture](docs/claim-integrity-architecture.md); detailed agent endpoints, environment configuration, original setup and evaluation methodology are in the [extended developer guide](docs/readme-developer-reference.md). Public routes: `/`, `/journey`, `/product`, `/industry`, `/solutions`, `/market`, `/business-value`, `/trust`, `/evaluation`; case data is in the authenticated workspace.

## Troubleshooting

| Symptom | What to check |
|---|---|
| API unavailable | Terminal 1 still running? Open `/api/health`; check address/port and virtual environment. |
| Web asks for a key | Run `npm run dev:demo` or rebuild with `npm run build:demo`; backend must have `DEMO_LOGIN_ENABLED=1`. |
| Port already in use | Stop the previous process; keep API URL and CORS origin consistent if ports change. |
| OCR returns nothing | Install Tesseract and English data; try a clear JPEG/PNG or selectable-text PDF. |
| Ollama processing fails | Check `ollama list`, loopback server, exact model name and timeout; switch to mock for the demo. |
| Mobile cannot connect | Same trusted Wi-Fi, correct LAN IPv4, exact CORS, reachable ports 3000/8000/8081 and no client isolation; check health from phone. |
| Stale revision | Refresh case, inspect latest evidence and re-confirm; do not bypass revision guards. |
| Report blocked | Resolve outstanding checks or review the latest case revision as required by the relevant flow. |
| Demo already completed | Use the appropriate guided reset described above; retention restrictions still apply. |
| Unsupported file | PDF, PNG, JPEG only; max 8 per batch, 15 MB/file by default, 40 PDF pages, 20 megapixels. Convert HEIC to JPEG. |

## Roadmap and commercialization

The next step is not adding another model. It is a hospital-authorized **shadow-mode pilot** comparing PriorProof with the existing workflow. Measure time spent including human review, false alerts, verified discrepancies, confirmed additional payments, accuracy of patient explanations and deployment cost. Do not count estimated variances as recoveries. Validate willingness to pay and security requirements before live records.

Future work: individual staff identities and roles, TLS and encrypted storage, independent VAPT, verified payer terms, hospital/insurer integrations, NHCX onboarding, bulk reconciliation, multi-hospital isolation and governance. See [commercial pilot](docs/claim-integrity-commercial-pilot.md), [architecture](docs/claim-integrity-architecture.md) and [development report](docs/claim-integrity-development-report.md).

---

<div align="center">

**PriorProof** · Less paperwork. More accountability. More patient care.

*Every change tracked. Every rupee explained.*

</div>
