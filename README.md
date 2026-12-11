# HireShield AI

A privacy-first Chrome Extension (Manifest V3) built with vanilla ES6+ JavaScript, HTML5, and CSS3 that inspects job postings, career portals, and company websites on demand to help job seekers spot recruitment fraud indicators and evaluate public employer credibility before sharing personal information or paying fees.

---

## 1. What is HireShield AI?

Early-career job seekers, students, and applicants browsing online job boards or unfamiliar company portals regularly face deceptive listings—such as postings asking for refundable security deposits, mandatory training/registration fees, off-platform interviews over WhatsApp or Telegram, sensitive bank/government ID numbers, or applications routed through unverified webmail and shortened links.

HireShield AI runs inside Google Chrome to inspect the webpage you are actively viewing only when you click **Scan Current Page**. Rather than issuing binary "Safe" or "Scam" guarantees or tracking browsing history, it separates every inspection into three distinct pillars backed by visible page evidence:

- **Recruitment Fraud Indicators (`0–100` Risk Score):** Evaluates extracted job text for financial fee demands, unrealistic compensation promises, guaranteed job offers, messaging-only recruiting channels, banking/ID requests, vague role descriptions, and experience mismatches using negation-aware clause checks (so statements like *"no registration fee"* are not flagged).
- **Company Credibility Signals:** Inspects publicly visible metadata for company-to-domain alignment, consumer webmail recruiter addresses (e.g., Gmail/Yahoo), URL shorteners, generic third-party form endpoints (e.g., Google Forms/Typeform), placeholder copy, and non-functional navigation links.
- **Website Authenticity Clues (Non-Fraud Context):** Inspects technical, layout, and content patterns associated with rapid templates or website builders—explicitly separated from recruitment fraud risk so modern frontend stacks or builder templates alone are never misrepresented as proof of a job scam.

---

## 2. How to Use It

### Step 1: Install the Chrome Extension

1. Download or clone this repository to your computer.
2. Open Google Chrome and navigate to `chrome://extensions` in the address bar.
3. Turn on **Developer mode** using the toggle in the top-right corner.
4. Click **Load unpacked** and select the `hireshield-extension` folder inside this repository.
5. Click the **Extensions** puzzle icon in Chrome's toolbar and pin **HireShield AI** for quick access.

> **Note on restricted pages:** Chrome prevents extensions from inspecting internal browser pages (`chrome://`, `about:`, `edge://`) and Chrome Web Store pages. To test against local `.html` files saved on your computer (`file://`), open HireShield AI's **Details** page in `chrome://extensions` and turn on **Allow access to file URLs**.

### Step 2: Open a Supported Job Listing or Employer Site

Navigate to any standard `http://` or `https://` recruitment page, including:

- **LinkedIn** job listings (`linkedin.com`)
- **Internshala** internships and job listings (`internshala.com`)
- **Company career portals & general job pages** (pages using structured `JobPosting` metadata or standard HTML job descriptions)
- **Standalone company websites** to check public contact and website authenticity clues

### Step 3: Trigger an Analysis

1. Click the **HireShield AI** icon in the Chrome toolbar.
2. Confirm the **Target** domain shown in the top bar matches the active webpage.
3. Click **Scan Current Page**.
4. While the extension inspects the page (*"Analyzing webpage signals…"*), keep the tab open; results appear automatically once extraction completes.
5. To re-evaluate an updated page or clear cached tab results:
   - Click **Re-scan** at the bottom of the popup results view, or
   - Click the gear icon (**Settings**) and select **Clear session scan cache**. *(Default **Offline Rules** works locally in your browser without extra setup.)*

### Step 4: Understand the Results and Risk Indicators

#### Toolbar Badge & Risk Levels
After a scan completes, Chrome updates the extension icon badge (`LOW`, `MOD`, `HIGH`, or `CRIT`) and displays a **0–100 score dial** in the popup:

| Risk Badge | Score Range | What It Means for Applicants |
| :--- | :--- | :--- |
| **Low Risk** | `0–24` | Minimal recruitment-text risk cues matched; still verify employer identity before sharing personal data. |
| **Low Text Risk · Verify** | `0–24` *(with caution clues)* | No direct scam phrases matched in job text, but **Employer credibility** surfaced missing company details, consumer webmail, or a third-party application form (such as Google Forms) requiring manual review. |
| **Moderate Risk** | `25–49` | Notable caution indicators or unverified identity/application channels were found; review details carefully before applying. |
| **High Risk** | `50–74` | Multiple recruitment red flags detected; avoid sending identity scans, banking info, or payments. |
| **Critical Risk** | `75–100` | Severe fraud indicators (such as advance-fee requests, deposits, or sensitive credential demands) were matched in the listing. |

#### Reading the Popup & Detailed Dossier
- **Key Recruitment Findings:** The popup highlights up to the top 2 severity-sorted red flags (`CRITICAL`, `HIGH`, `MODERATE`), each showing the **exact quoted text** captured from the page and a short explanation.
- **Employer credibility (`Consistent`, `Partial`, `Unverified`, `Caution`):** Summarizes whether contact emails, domains, and application links visibly match the stated employer. Credibility checks rely only on publicly visible page details and do not verify legal corporate registration.
- **Website clues (non-fraud) (`Standard`, `Mixed Clues`, `Template/AI`, `Inconclusive`):** Reflects template or website-builder patterns only. Treat this solely as contextual background, never as proof of fraud.
- **Full Investigation Dossier:** Click **View Detailed Analysis** to open a dedicated tab containing full extracted job metadata, **Immediate Protective Recommendations**, every matched finding, separated credibility and authenticity sections, an expandable **Technical & Contextual Details** viewer (`Expand Evidence` / `Collapse Evidence`) showing raw extracted Description/Requirements/Responsibilities text, plus **Print / PDF** and **Export JSON** actions.

---

## 3. How It Works

### Manifest V3 Architecture & Communication
HireShield AI is built on Chrome Manifest V3 (`hireshield-extension/manifest.json`) with strict Content Security Policy rules (`script-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'`) and minimal permissions (`activeTab`, `scripting`, and `storage`):

- **Background Service Worker (`scripts/background.js`):** Coordinates scan requests (`HIRESHIELD_RUN_SCAN`), checks URL eligibility, verifies whether the content script is already active via `HIRESHIELD_PING`, and injects the ordered extraction modules (`sanitize.js`, `generic.js`, `linkedin.js`, `internshala.js`, `company.js`, `website-authenticity.js`, `content.js`) strictly on demand via `chrome.scripting.executeScript`. Completed reports are stored ephemerally in `chrome.storage.session` (with an in-memory fallback) under per-tab keys (`hireshield_scan_tab_<tabId>`) and mirrored to the toolbar badge.
- **Message Routing:** `popup.js` and `results.js` communicate with the background service worker using `chrome.runtime.sendMessage` (`HIRESHIELD_RUN_SCAN`, `HIRESHIELD_GET_SCAN_RESULT`, `HIRESHIELD_CLEAR_CACHE`), and `results.js` subscribes to `chrome.storage.onChanged` to stay synchronized when a tab is re-scanned or cleared.

```mermaid
flowchart TD
    Popup["Popup UI (popup.html / popup.js)"] -->|HIRESHIELD_RUN_SCAN| BG["Background Service Worker (scripts/background.js)"]
    BG -->|On-demand chrome.scripting injection| Content["Content Orchestrator (scripts/content.js)"]

    subgraph TabDOM ["Active Webpage Inspection"]
        Content --> ExtractorSelect["Adapter Router (linkedin.js / internshala.js / generic.js)"]
        ExtractorSelect --> Sanitize["Sanitizer & URL Guard (utils/sanitize.js)"]
        Sanitize --> Credibility["Company Credibility Inspector (extractors/company.js)"]
        Sanitize --> Authenticity["Website Authenticity Detector (detectors/website-authenticity.js)"]
    end

    Authenticity -->|Extracted Payload + client_signals| BG
    BG --> Normalizer["Result Normalizer (services/api.js -> normalizeApiResponse)"]
    Normalizer <-->|Local Rules Engine| MockEngine["Negation-Aware Analyzer (services/mock-data.js)"]
    Normalizer -->|Ephemeral Save| Session["chrome.storage.session + Toolbar Badge"]
    Session --> Popup
    Session -->|HIRESHIELD_GET_SCAN_RESULT| Dossier["Detailed Report (results/results.html / results.js)"]
    Pres["Shared Epistemic Framing (utils/presentation.js)"] --> Popup
    Pres --> Dossier
```

### Job Advertisement Extraction (`scripts/content.js` & `extractors/`)
- **Adapter Selection (`scripts/content.js`):** Checks the active hostname using `getRegistrableDomain()`. Matching domains invoke `linkedin.js` or `internshala.js`; all other supported pages use `generic.js`. Both platform adapters also inherit `generic.js` parsing as fallbacks.
- **Generic & JSON-LD Extraction (`extractors/generic.js`):** Searches for `<script type="application/ld+json">` blocks matching `@type: "JobPosting"` (including `@graph` arrays), falling back to targeted DOM containers (`[itemtype*="JobPosting"]`, `#job-details`, `main article`, etc.) rather than scraping the entire `<body>` indiscriminately. Extracts job title, company name, salary/stipend, employment type, experience level, `mailto:` and text emails, phone numbers, WhatsApp/Telegram handles, application URLs, and hiring organization website links, splits sections (`Requirements` / `Responsibilities`), and classifies `page_type` (`job_posting`, `company_career_page`, `company_website`, or `general_webpage`).
- **Platform-Specific Adapters (`linkedin.js`, `internshala.js`):** Target LinkedIn job-view cards, criteria items, external apply links, and hirer attribution, or Internshala headings (*About the work*, *Skills required*, *Who can apply*), stipend blocks, and skill containers.

### Sanitization & Normalization (`utils/sanitize.js`, `services/api.js`, `utils/presentation.js`)
- **Untrusted Input Handling (`utils/sanitize.js`):** Strips ASCII control characters, collapses repeated whitespace, deduplicates boilerplate navigation lines (`Apply now`, `Sign in`), clamps text lengths, resolves public suffixes (e.g., `.co.in`, `.co.uk`), and rejects dangerous URL schemes (`javascript:`, `data:`, `vbscript:`, `file:`) inside `sanitizeUrl()`.
- **Local Evaluation & Normalization (`services/mock-data.js`, `services/api.js`):** Passes structured payload fields and `client_signals` into `generateMockAnalysis()`, which scans clauses within `100`-character lookback windows bounded by sentence punctuation (`NEGATION_CUE_RE` / `CLAUSE_CONTRAST_RE`) so negated fee disclaimers do not inflate scores. `normalizeApiResponse()` clamps scores to `0–100`, enforces valid risk bands, keeps `model_prediction.confidence` as `null` in offline mode, and attaches page metadata. *(An optional external endpoint URL toggle exists in Settings via `services/api.js`, though the extension operates standalone offline by default.)*
- **Epistemic Presentation (`utils/presentation.js`):** Maps risk states consistently across popup and report views. When `risk_level` is `low` (`0–24`) but `company_credibility` shows `suspicious_signals`, `partially_consistent`, or `moderate`/`high` signals, `getRiskPresentation()` overrides the green indicator with an amber `"Low Text Risk · Verify"` caution state and keeps website builder clues visually neutral when no indicators trigger. Both UI views populate DOM nodes strictly via `.textContent` and `replaceChildren()`.

### Client-Side Credibility & Website Authenticity Detectors
- **Company Credibility (`extractors/company.js`):** Evaluates brand-vs-domain alignment, footer `©` copyright or `og:site_name` mismatches, consumer webmail providers (`FREE_EMAIL_PROVIDERS`) vs. custom domain emails, URL shorteners (`bit.ly`, `tinyurl.com`, `t.co`, etc.), generic form builders (`forms.gle`, `docs.google.com`, `typeform.com`, `tally.so`, etc.), placeholder text patterns (`Lorem ipsum`, `[insert company]`), and dead `#` links.
- **Website Authenticity (`detectors/website-authenticity.js`):** Evaluates weighted clues across three categories—`technical` (`0.45`), `layout` (`0.25`), and `content` (`0.30`)—checking known rapid-builder domains (`lovable.app`, `bolt.new`, `replit.app`, `framer.ai`, `durable.co`, `base44.app`, etc.), `meta[name="generator"]` tags, asset URLs, default starter titles (*"Vite + React"*), dummy anchor ratios, repeated card/section cadence, stock-photo host ratios, and generic placeholder copy. On known job boards (e.g., LinkedIn, Internshala), the detector explicitly avoids evaluating the job portal's own DOM and only inspects an extracted `company_website` domain.

### Popup & Detailed Report Interfaces (`popup/`, `results/`, `styles/tokens.css`)
- **Shared Visual System (`styles/tokens.css`):** Implements translucent glass surfaces (`--color-surface`, `--color-surface-secondary`) with `@supports not` opaque fallbacks, Sentinel Olive/Deep Moss actions (`#68734F`, `#454D35`), WCAG AA semantic badges, `:focus-visible` keyboard rings, and `prefers-reduced-motion` accommodations over `assets/bg-liquid-glass.jpg`.
- **Extension Popup (`popup/popup.html`, `popup.css`, `popup.js`):** Fixed `420px` width supporting Ready, Scanning, Unsupported Page, Error, and Results states plus a keyboard-accessible `role="radiogroup"` settings drawer (with `Escape`-to-close focus restoration).
- **Detailed Investigation Dossier (`results/results.html`, `results.css`, `results.js`):** Full-page dossier rendering Target Identity, Overall Assessment & Protective Recommendations, Red Flags, Company Credibility, separated Website Authenticity Clues, collapsible `<details>` extracted raw text, Score Rubric, Print/PDF stylesheet support, and client-side JSON file export.

---

## 4. Project Structure

```text
.
├── PRODUCT.md                                 # Product scope, target users, privacy and truthfulness rules
├── DESIGN.md                                  # Visual tokens, typography, spacing, and Liquid Glass specification
├── tests/
│   └── extension.test.mjs                     # Automated Node unit, DOM-shim, contrast, ARIA, and regression tests
└── hireshield-extension/
    ├── manifest.json                          # Manifest V3 config (activeTab, scripting, storage, CSP)
    ├── README.md                              # Extension developer load & debugging notes
    ├── assets/
    │   ├── bg-liquid-glass.jpg                # Layered translucent popup and report backdrop image
    │   └── icons/                             # Toolbar and extension icons (16, 32, 48, 128 px)
    ├── styles/
    │   └── tokens.css                         # Shared color, glass, badge, focus, and typography design tokens
    ├── utils/
    │   ├── sanitize.js                        # Control-char cleanup, URL validation, email/phone/messaging parsers
    │   └── presentation.js                    # Shared risk formatting, credibility caution logic, and badge helpers
    ├── extractors/
    │   ├── generic.js                         # JSON-LD JobPosting & fallback DOM job/page extractor
    │   ├── linkedin.js                        # LinkedIn job-view selector adapter
    │   ├── internshala.js                     # Internshala listing & internship section adapter
    │   └── company.js                         # Public employer identity, webmail, shortener & placeholder inspector
    ├── detectors/
    │   └── website-authenticity.js            # Technical, layout & content clues detector (separated from fraud risk)
    ├── services/
    │   ├── api.js                             # Mode router & response normalization (normalizeApiResponse)
    │   └── mock-data.js                       # Client-side negation-aware heuristic risk analyzer & recommendations
    ├── scripts/
    │   ├── content.js                         # On-demand tab orchestrator handling HIRESHIELD_INSPECT_PAGE
    │   └── background.js                      # MV3 service worker managing injection, session cache & tab badges
    ├── popup/
    │   ├── popup.html                         # 420px toolbar popup layout & engine settings drawer
    │   ├── popup.css                          # Popup layout, risk dial, compact findings & reduced-motion styles
    │   └── popup.js                           # Popup state machine, keyboard navigation & safe textContent renderer
    └── results/
        ├── results.html                       # Dedicated full dossier report structure
        ├── results.css                        # Responsive dossier layout, Stone Glass authenticity sheet & print styles
        └── results.js                         # Dossier renderer, live session sync, Print/PDF & JSON export handler
```
