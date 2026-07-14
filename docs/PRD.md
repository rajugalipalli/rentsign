# Product Requirements Document (PRD)

## RentSign — Digitally Signed Rental Agreements for India

| Field | Value |
| --- | --- |
| Document | Product Requirements Document v1.0 |
| Product | RentSign (mobile app) |
| Target markets | India (phased, state-by-state legal rollout) |
| Platforms | Android (primary), iOS (secondary) |
| Primary user groups | (1) Landlords / Owners, (2) Tenants |
| Reference product | Avail (USA) — adapted for Indian legal & consumer context |
| Status | Draft for review |
| Author | Product — RentSign |
| Last updated | 14 July 2026 |

---

## 1. Executive Summary

RentSign is a consumer-friendly mobile app that lets individual Indian landlords and tenants **create, stamp, e-sign, store, and renew residential rental (leave & licence / tenancy) agreements end-to-end from a phone**, without visiting a lawyer, a stamp vendor, or a sub-registrar's office (where state law allows).

The product is modelled on the US app **Avail** (digital lease creation, free e-signing, document dashboard, rent reminders), but is rebuilt ground-up for the Indian legal stack:

- **Aadhaar-based eSign** under Section 3A of the Information Technology Act, 2000 and the IT (Electronic Signature) Rules, 2015 — legally equivalent to a wet signature and admissible under Section 65B of the Evidence Act / Section 63 of the Bharatiya Sakshya Adhiniyam, 2023.
- **Digital stamp duty (e-stamp)** through state-authorised platforms (SHCIL, Kaveri Karnataka, IGR Maharashtra, etc.), which became mandatory for new rental agreements effective 1 July 2025.
- **State-aware registration guidance**, because the 11-month "leave & licence" structure is exempt from compulsory registration in most states under Section 17(1)(d) of the Registration Act, 1908, **except Maharashtra** where all L&L agreements must be registered regardless of tenure (MRC Act, 1999, Section 55).
- **DPDP Act, 2023 compliance** for the personal data (Aadhaar, PAN, KYC, bank, property) of Indian residents.
- **UPI Autopay / e-mandate** for recurring rent and **TDS assistance** under Section 194-IB (now Section 393(1) of the Income-tax Act, 2025; Form 141 Schedule A from 1 April 2026) for tenants paying rent above ₹50,000/month.

Scope is deliberately limited to **two user groups**: landlord/owners and tenants. Brokers/agents, society managers, and commercial leasing are explicitly out of scope for v1.

The headline outcome: a landlord and tenant can go from "agreed on terms" to a **legally stamped, Aadhaar-e-signed, audit-trailed rental agreement stored in a shared digital vault — within 15 minutes, from anywhere in India, for under ₹500 in government fees** (typical 11-month residential case).

---

## 2. Problem Statement

India's rental market is large, informal, and painful:

1. **Paper-heavy, broker-dependent workflows.** Most rental agreements are still drafted by brokers or lawyers, printed on stamp paper, signed in wet ink, and physically exchanged. The cycle takes 2–7 days and costs ₹1,500–₹5,000 in informal fees.
2. **Widespread legal invalidity.** A large fraction of "online" rental agreements are technically defective — wrong stamp duty, no stamp at all, name/phone mismatches, or no registration where required (e.g., Maharashtra). Such agreements can be inadmissible as evidence under Section 49 of the Registration Act, 1908.
3. **No consumer-friendly DIY tool for the landlord.** Existing Indian players (eSahayak, RentDraft, SignYu, Leegality, ProRently) are mostly web-based "drafting + eSign" services aimed at volume or enterprise. There is no Avail-style mobile-first, two-sided, landlord-and-tenant consumer app with KYC, stamping, eSign, rent collection, deposit management, and a document vault in one place.
4. **Recurring rent pain.** Rent is paid by cash, bank transfer, or one-off UPI with no reminders, no receipt, and no audit trail. Security deposit refunds are disputed. Tenants above the ₹50,000/month threshold are largely unaware of their TDS obligation.
5. **Trust deficit.** Landlords worry about tenant verification and eviction; tenants worry about unfair deposit deductions and unilateral term changes. A neutral, audit-trailed, legally-valid agreement is the foundation for resolving both.

---

## 3. Market Context & Competitive Landscape

### 3.1 Reference: Avail (USA)

Avail (acquired by Realtor.com, 2020) is a DIY landlord + tenant platform offering: rental listings syndication, online rental applications, TransUnion credit/background screening, state-specific lawyer-reviewed lease templates, free electronic signing (via Dropbox Sign), ACH / card rent collection with autopay, in-app messaging, maintenance tracking, and a digital document dashboard. Avail's two-sided, free-eSign, consumer-friendly positioning is the design north star.

### 3.2 India-specific differences that drive product decisions

| Avail (US) | RentSign (India) |
| --- | --- |
| State-specific lease templates | **State-specific** leave & licence / tenancy templates aligned to that state's Rent Control Act, stamp duty formula, and registration rule |
| E-sign via Dropbox Sign (ESIGN/UETA) | **Aadhaar eSign** via CCA-empanelled ESP (eMudhra / CDAC / Protean / Capricorn / Sify); DSC support for landlords/companies |
| No stamp duty concept | **Mandatory e-stamp** via SHCIL / state portals; integrated in-app payment |
| No registration step | **Registration orchestration** where mandatory (Maharashtra always; >11 months elsewhere) — including e-registration via IGR Maharashtra |
| ACH rent, PayPal/Venmo | **UPI Autopay / e-mandate** (NPCI), UPI one-time, NEFT/RTGS fallback |
| TransUnion screening | **Lightweight tenant verification**: Aadhaar name-match, optional PAN, optional credit bureau (CIBIL) pull, employer/self-declaration, prior-landlord reference |
| US federal/state housing law | **IT Act 2000, DPDP Act 2023, Registration Act 1908, Indian Stamp Act 1899 + state amendments, state Rent Control Acts, Model Tenancy Act 2021 (where adopted), Income-tax Act 2025 (TDS u/s 393)** |
| USD pricing | INR pricing + per-transaction government fees passed through |

### 3.3 India competitive set (indirect)

- **Drafting/eSign services:** eSahayak, RentDraft, SignYu, Leegality, Digio, SignDesk, ProRently — mostly web, mostly one-sided (landlord-initiated), often no rent collection or deposit management.
- **Rental listing platforms:** NoBroker, MagicBricks, 99acres, Housing.com — listing + broker matching; weak agreement execution.
- **Rent payment apps:** Paytm, PhonePe, CRED rent pay — payment only; no agreement, no stamping, no legal workflow.

RentSign's wedge: **the only consumer mobile app that owns the full legal lifecycle (draft → stamp → eSign → register → pay → renew/terminate) for the landlord-tenant pair, India-compliant by default.**

---

## 4. Target Users & Personas

The app supports exactly two user groups in v1. A single user may hold **both** roles (e.g., a person who is a tenant in one city and a landlord of an inherited flat in another). Role switching is a first-class UX concept.

### 4.1 Persona A — Landlord / Owner ("Sunita", 47, Pune)

- Owns 1–3 residential flats; lives in a different city than one of the properties.
- Comfortable with UPI and WhatsApp; not comfortable with legal jargon or e-stamp portals.
- Wants: a valid, registered (she's in Maharashtra) leave & licence agreement without chasing a broker; reliable monthly rent hitting her account; deposit protected; tenant verified; reminders before expiry.
- Fears: tenant refusing to vacate, deposit disputes, "did I pay the right stamp duty?", getting the property re-let quickly.

### 4.2 Persona B — Tenant ("Rahul", 28, Bengaluru)

- IT professional relocating for work; rents once every 1–3 years.
- Wants: a fair, plain-language agreement signed in minutes; rent on UPI Autopay so he never forgets; digital receipt + TDS certificate if he crosses ₹50,000/month; deposit refunded on time.
- Fears: hidden clauses, deposit stuck for months, landlord raising rent arbitrarily, no proof of payment.

### 4.3 Edge / shared scenarios

- **Joint owners / co-owners** of a property (e.g., spouses) — both must eSign.
- **Guarantor** for a tenant (common for students / first-job renters) — optional third signer.
- **NRI landlord** with Aadhaar but overseas — OTP on international number; eSign works; rent credit to NRO/NRE account.
- **Senior-citizen landlord** — large fonts, guided wizard, WhatsApp delivery of signed copy.

### 4.4 Explicitly out of scope (v1)

- Real-estate brokers / agents / channel partners.
- Society / RWA management.
- Commercial leasing (shops, offices, warehouses).
- PG / co-living operators.
- Sub-letting marketplaces.

---

## 5. Goals & Non-Goals

### 5.1 Goals

1. **End-to-end legal validity.** Every agreement produced by the app is, by construction, properly stamped for the chosen state and tenure, e-signed via a CCA-empanelled ESP, and accompanied by clear registration guidance (or executed registration where the state offers e-registration).
2. **Consumer-grade usability.** A non-technical landlord or tenant can complete a full agreement in ≤15 minutes for a typical 11-month residential case, with ≤3 screens of legal jargon.
3. **Two-sided trust.** Both parties see the same document, the same status, the same audit trail; neither can unilaterally alter a signed agreement.
4. **Recurring rental lifecycle.** Beyond signing, the app supports rent collection (UPI Autopay), rent receipts, deposit handling, TDS assistance, renewals, and termination notices.
5. **India-by-default.** All 28 states + 8 UTs covered for stamp duty calculation; top 8 states (Maharashtra, Karnataka, Tamil Nadu, Telangana, Delhi, UP, Gujarat, West Bengal) fully templated at GA.
6. **Compliance-grade data handling.** DPDP Act 2023 compliant from day one; Aadhaar data handled per UIDAI/CCA ESP rules (no Aadhaar number stored by RentSign; only masked reference + eSign audit).

### 5.2 Non-Goals (v1)

- Rent discovery / listings marketplace (we may add in v2; v1 lets parties who already found each other execute the agreement).
- Tenant credit scoring as a productised feature (only optional, opt-in bureau pull).
- Acting as a sub-registrar or legal advisor; the app provides guidance and orchestration, not legal counsel.
- Insurance, loans, or financial products cross-sell (v1).
- Web app (v1 is mobile-first; a lightweight read-only web view for signed documents only).

---

## 6. Legal & Regulatory Framework (Authoritative Basis)

This section is the compliance spine of the product. Every feature in Section 8 maps back to one or more items here.

### 6.1 Electronic signatures

- **Information Technology Act, 2000** — Section 3A recognises electronic signatures; Section 5 gives e-records the same legal standing as paper; Section 10A validates contracts formed electronically.
- **IT (Electronic Signature) Rules, 2015** (Gazette GSR 61(E)) — Aadhaar-based eSign and DSC are the two recognised e-signature techniques.
- **Aadhaar eSign** operated by CCA-empanelled eSign Service Providers (ESPs): eMudhra, C-DAC, Protean (NSDL), (n)Code, Capricorn, Sify. Workflow platforms wrapping these ESPs: Digio, SignDesk, Leegality.
- **Evidentiary admissibility:** Section 65B of the Indian Evidence Act, 1872 (now Section 63, Bharatiya Sakshya Adhiniyam, 2023) — RentSign produces a 65B certificate with every signed agreement.

### 6.2 Stamp duty

- **Indian Stamp Act, 1899** + each state's amendments.
- **E-stamping** via SHCIL (central) and state portals (e.g., Kaveri Karnataka, IGR Maharashtra, IGRSUP UP). E-stamping is mandatory for new rental agreements effective **1 July 2025**; non-compliance attracts penalty (commonly ₹5,000).
- Rates vary widely (illustrative, residential 11-month): Maharashtra 0.25% × (rent + non-refundable deposit + 10% p.a. × refundable deposit), min ₹100; Karnataka ₹100–₹500; Delhi ₹100 standard / 2% for >12 months; Tamil Nadu ₹1 per ₹100 annual rent + 1% for 1–3 yrs; UP ₹500 flat ≤5 yrs; Telangana 0.4% (min ₹100); Gujarat 0.2%. The app maintains a **state-wise rules engine** maintained by the compliance team and updated quarterly.

### 6.3 Registration

- **Registration Act, 1908** — Section 17(1)(d): leases for a term exceeding one year (or year-to-year) must be compulsorily registered; Section 49: unregistered documents required to be registered are inadmissible as evidence. Section 18 exempts ≤1 year leases.
- **Maharashtra exception:** Section 55, Maharashtra Rent Control Act, 1999 — **all** leave & licence agreements must be registered regardless of tenure; landlord is responsible; non-registration attracts fine up to ₹5,000 and/or imprisonment up to 3 months. E-registration available via IGR Maharashtra.
- **Karnataka:** mandatory registration only for >12 months; 11-month agreements exempt but voluntary registration recommended.
- **Tamil Nadu:** TN Landlords and Tenants Act, 2017 — registration mandatory.
- **UP:** MTA-aligned reforms (2021); registration of all tenancies with Rent Authority within 60 days encouraged; ≤12 months still optional under Registration Act.

### 6.4 Model Tenancy Act, 2021 (MTA)

- Central model legislation (Union Cabinet approval June 2021); **not automatically binding** — states must enact. Adopted/in-process in Andhra Pradesh, Tamil Nadu, Uttar Pradesh, Assam, among others.
- Key provisions to honour where the user's state has enacted MTA-aligned law: **mandatory written agreement**, **security deposit cap of 2 months' rent (residential)**, **Rent Authority** for disputes, **deposit refund within 1 month of vacating**, written notice periods.

### 6.5 Data protection

- **Digital Personal Data Protection Act, 2023 (DPDP)** + **DPDP Rules, 2025** (G.S.R. 846(E), notified 13 Nov 2025).
- Phased enforcement: Consent Manager regime from ~14 Nov 2026; full substantive obligations (notice, consent, security, breach reporting, rights, retention, cross-border) from ~14 May 2027. RentSign builds to the full-obligation bar from launch to avoid re-platforming.
- RentSign is the **Data Fiduciary**; ESPs/e-stamp/UPI bureau are **Data Processors**. Granular, per-purpose, withdrawable consent with audit-ready records. Standalone notice. Easy consent withdrawal and rights (access, correction, erasure, grievance, nomination) in-app. Breach notification to the Data Protection Board and affected users within prescribed timelines.

### 6.6 Tax (TDS on rent)

- **Section 194-IB** (Income-tax Act, 1961) — restructured as **Section 393(1), Table Sl. No. 2(i)** under the **Income-tax Act, 2025**, effective **1 April 2026**.
- **Who:** individual / HUF tenants **not liable to tax audit**. **Trigger:** rent > ₹50,000/month (or part of a month). **Rate:** 2% (20% if landlord PAN not available, capped at last month's rent). **No TAN required**; filed via PAN. **Form:** Form 26QC → now **Form 141 Schedule A** (challan-cum-statement); certificate to landlord is **Form 132**. **When:** deducted once annually at the time of payment/credit for the last month of the FY or last month of tenancy (if vacated mid-year); deposited within 30 days from end of that month.
- Audited tenants / businesses deduct TDS u/s 194I (now Section 393(1) Sl. 2(ii).D): 10% on building rent; via Form 26Q (TAN required). The app supports both paths.

### 6.7 Payments

- **UPI Autopay / e-mandate** (NPCI) for recurring rent — mandate registration with ₹1 auth, ₹15,000 recurring cap (higher via biometric / bank approval), valid up to ₹1 lakh and beyond for specific categories per NPCI updates.
- UPI one-time, NEFT/RTGS, and net-banking fallback.

### 6.8 Consumer protection & accessibility

- **Guidelines for Advertisements, 2022 (ASCI)** for any in-app promotion.
- **Accessibility** — Rights of Persons with Disabilities Act, 2016; target WCAG 2.1 AA-equivalent on mobile.
- **Languages** — English + Hindi at MVP; expand to Marathi, Kannada, Tamil, Telugu, Bengali, Gujarati by GA (in line with state-specific legal templates).

---

## 7. User Journeys (End-to-End)

### 7.1 Landlord journey — "create and execute an agreement"

1. Sign up (mobile OTP) → choose role **Landlord/Owner** → KYC (Aadhaar eKYC via ESP, PAN, address).
2. Add a **Property** (address, type, configuration, photos optional).
3. Create **Agreement**: pick state (auto-detected from property pincode), tenure, rent, deposit, terms (guided wizard with plain-language defaults + optional custom clauses).
4. App computes **stamp duty** for the chosen state/tenure and shows the breakdown.
5. Invite **Tenant** by mobile number / link; tenant installs app (or signs via web guest flow if not yet a user) and completes their KYC.
6. Both parties **review** the rendered agreement page-by-page; place signature/initial/date fields.
7. Landlord pays **stamp duty** (e-stamp) in-app; receipt stored.
8. **eSign** flow — each party is redirected to the ESP, authenticates with Aadhaar OTP / biometric, and the document hash is signed; ESP returns signed XML + signature certificate to RentSign.
9. Where registration is mandatory, app **orchestrates e-registration** (e.g., IGR Maharashtra) or schedules a sub-registrar visit with a checklist; status tracked.
10. **Final signed PDF + e-stamp certificate + eSign audit trail + Section 65B certificate** are placed in both parties' **Document Vault**; copies delivered over WhatsApp / email.

### 7.2 Tenant journey — "sign and pay rent"

1. Receive invite link → install → choose role **Tenant** → KYC.
2. Review invitation + draft agreement; flag clauses for clarification via in-app chat with landlord.
3. eSign via Aadhaar OTP.
4. On agreement execution, optionally enable **UPI Autopay** for monthly rent.
5. Receive monthly rent reminders; pay or auto-debit; get digital receipt.
6. If rent > ₹50,000/month, app proactively prompts **TDS deduction** and pre-fills **Form 141 Schedule A**; generates **Form 132** certificate to share with landlord.
7. At end of tenancy: guided **vacate & deposit refund** flow; deposit settlement with itemised deductions; review & rating.

### 7.3 Renewal journey

- 60 / 30 / 7 days before expiry, both parties get a renewal prompt. One-tap "renew with same terms / revised terms"; re-stamp (if applicable) and re-eSign. State rules engine decides whether renewal needs fresh registration.

### 7.4 Termination / notice journey

- Either party can issue a **notice of vacating / termination** through the app; the app renders a notice on the right notice period (per agreement / state Rent Act / MTA), eSigns it, and timestamps delivery to the counterparty.

---

## 8. Functional Requirements

Requirements are grouped by module. Each item has an ID (FR-x.y), priority (P0 = MVP, P1 = GA, P2 = post-GA), and primary owner role (L = landlord, T = tenant, B = both).

### 8.1 Onboarding, Identity & KYC

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-1.1 | Mobile-number OTP signup; one number = one account. | P0 | B |
| FR-1.2 | Role selection (Landlord/Owner or Tenant) with ability to enable both roles. | P0 | B |
| FR-1.3 | Aadhaar eKYC via ESP for identity verification — Aadhaar number never stored; only masked reference + eKYC response metadata per UIDAI rules. | P0 | B |
| FR-1.4 | PAN capture + format validation + name-match against Aadhaar. | P0 | B |
| FR-1.5 | Address capture (with India Post pincode auto-complete). | P0 | B |
| FR-1.6 | Profile photo (optional), alternate contact, email. | P1 | B |
| FR-1.7 | DPDP-compliant consent capture at signup: granular per-purpose consents (identity, agreement execution, payments, notifications, analytics), each withdrawable. | P0 | B |
| FR-1.8 | NRI mode: international OTP, Indian address fallback, NRO/NRE rent account. | P1 | L |
| FR-1.9 | Senior-citizen mode: larger fonts, guided wizard, assisted WhatsApp delivery. | P1 | B |
| FR-1.10 | Account deletion + data erasure workflow (DPDP right to erasure). | P0 | B |

### 8.2 Property Management

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-2.1 | Add property: pincode-driven state/UT detection, address, type (flat/house/room), BHK, furnished status, built-up area, photos (optional). | P0 | L |
| FR-2.2 | Multi-property support for landlords. | P0 | L |
| FR-2.3 | Co-owner addition (joint ownership) with per-owner share %. | P1 | L |
| FR-2.4 | Property "status" lifecycle: vacant / under negotiation / tenanted / notice-period. | P1 | L |
| FR-2.5 | Edit property (allowed only when no active agreement references the field). | P1 | L |

### 8.3 Agreement Drafting & State-Aware Rules Engine

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-3.1 | State-specific leave & licence / tenancy templates maintained per state (top 8 at GA, all 36 by v1.1). | P0 | L |
| FR-3.2 | Guided term wizard: tenure, monthly rent, security deposit (with MTA 2-month cap warning where state adopted MTA), notice period, lock-in, pets, maintenance responsibility, electricity/water meter readings, parking, furnishing list. | P0 | L |
| FR-3.3 | Plain-language clause library with explanations; optional custom clauses drafted by the user (with a legal-validity lint). | P1 | L |
| FR-3.4 | **State stamp duty calculator** — computes the exact duty for the selected state + tenure + rent + deposit, sourced from a maintained rules engine. | P0 | L |
| FR-3.5 | **Registration rule advisor** — given state + tenure, tells the user whether registration is mandatory, optional, or e-registration available. | P0 | L |
| FR-3.6 | Bilingual rendering: English + selected regional language for the agreement body where the state accepts it. | P1 | L |
| FR-3.7 | Save drafts; template cloning for repeat landlords. | P1 | L |
| FR-3.8 | Guarantor / additional signer slots. | P1 | B |
| FR-3.9 | Addenda: pet, parking, furnishing inventory, society rules. | P1 | L |
| FR-3.10 | Per-page field placement (signature, initials, date) auto-suggested, user-editable. | P0 | B |

### 8.4 Invitation, Counterparty & Verification

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-4.1 | Invite counterparty by mobile number / WhatsApp link / QR. | P0 | B |
| FR-4.2 | Guest signing flow (web) for counterparties who don't want to install the app — must still do Aadhaar eKYC + eSign. | P1 | B |
| FR-4.3 | Optional tenant verification pack: Aadhaar name-match (mandatory), PAN (mandatory), employer/self-declaration, prior-landlord reference, opt-in CIBIL bureau pull (with separate consent + fee pass-through). | P1 | L |
| FR-4.4 | Landlord verification badge: KYC + PAN + ownership self-declaration (with optional property tax receipt / electricity bill upload). | P1 | L |
| FR-4.5 | In-app chat between the two parties (with the draft agreement as shared context). | P1 | B |

### 8.5 e-Stamping

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-5.1 | Integrate with **SHCIL** and state e-stamp portals (Kaveri, IGR Maharashtra, IGRSUP, etc.) to purchase e-stamp certificates in-app. | P0 | L |
| FR-5.2 | Show itemised stamp duty + service fee + government portal fee before payment. | P0 | L |
| FR-5.3 | Payment via UPI / net-banking; receipt (e-stamp certificate ID) stored against the agreement. | P0 | L |
| FR-5.4 | Audit trail: who paid, when, which portal, certificate number, amount. | P0 | L |
| FR-5.5 | Reconciliation: validate e-stamp certificate against issuing portal before eSign. | P1 | L |
| FR-5.6 | Refund/cancellation flow per portal rules (mostly non-refundable; surface this clearly). | P1 | L |

### 8.6 e-Signing (Aadhaar eSign + DSC)

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-6.1 | Integrate with at least **two CCA-empanelled ESPs** (e.g., eMudhra + Capricorn) for redundancy; CCA ASP onboarding completed for RentSign. | P0 | B |
| FR-6.2 | Per-signer eSign via Aadhaar OTP (default) or biometric (where supported by ESP); DSC for landlord/companies. | P0 | B |
| FR-6.3 | Sequential or parallel signing configurable; default sequential (landlord first, tenant second). | P0 | B |
| FR-6.4 | Real-time signing progress per signer; reminders to non-signers at 24h / 72h. | P0 | B |
| FR-6.5 | Generate **Section 65B / BSA Section 63 certificate**, eSign audit trail (timestamps, IP, device, ESP, certificate IDs), and embed in final PDF. | P0 | B |
| FR-6.6 | Tamper-evident sealed PDF (PAdES / PKCS#7) with embedded eSign response XML. | P0 | B |
| FR-6.7 | Failure / cancellation handling with clear re-try; no partial-signature persisted in user-visible state. | P0 | B |
| FR-6.8 | Per-signature cost (e.g., ~₹15) passed through with transparent line item. | P0 | B |

### 8.7 Registration Orchestration

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-7.1 | For **Maharashtra**: end-to-end **e-registration** via IGR Maharashtra (SARITA / e-registration) — biometric of licensor/licensee via Aadhaar, online payment of registration fee, downloadable registered agreement. | P1 | L |
| FR-7.2 | For states where physical sub-registrar visit is mandatory (>12 months): in-app **appointment scheduler** (where state exposes API) + document checklist + locator of nearest sub-registrar. | P1 | L |
| FR-7.3 | For 11-month exempt states: voluntary registration option with cost/benefit explanation. | P2 | L |
| FR-7.4 | Status tracker (draft → stamped → signed → submitted → registered). | P0 | L |

### 8.8 Rent Collection & Payments

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-8.1 | **UPI Autopay / e-mandate** registration (₹1 auth) for monthly rent auto-debit. | P0 | T |
| FR-8.2 | One-time UPI / NEFT / RTGS / net-banking payment option. | P0 | T |
| FR-8.3 | Rent schedule auto-generated from agreement; reminders T-3, T-1, due-day, D+1, D+5. | P0 | B |
| FR-8.4 | Digital rent receipt (PDF, signed by RentSign on behalf of landlord with landlord's standing authorisation) for every payment; stored in vault. | P0 | B |
| FR-8.5 | Late-fee computation per agreement terms; landlord can waive. | P1 | L |
| FR-8.6 | Partial payment + reconciliation; landlord marks "received" if paid outside app. | P1 | B |
| FR-8.7 | Annual rent statement (FY-wise) exportable for ITR. | P1 | B |
| FR-8.8 | Settlement / escrow mode: tenant pays into RentSign-held nodal account; released to landlord on confirmation (opt-in; charged). | P2 | B |

### 8.9 Security Deposit Management

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-9.1 | Deposit amount + due date from agreement; MTA 2-month cap warning where applicable. | P0 | B |
| FR-9.2 | Deposit payment tracking (paid in full / part / pending). | P0 | B |
| FR-9.3 | At vacate: guided **deposit settlement** with itemised deductions (cleaning, damages, unpaid bills) + photographic evidence upload; net refund computed. | P0 | B |
| FR-9.4 | Refund tracker; target refund within 1 month of vacating (MTA-aligned where applicable). | P1 | B |
| FR-9.5 | Dispute escalation: either party can flag a deposit dispute for in-app mediation (P1) → independent panel (P2). | P1 | B |

### 8.10 TDS Compliance (Tenant-Side)

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-10.1 | Auto-detect rent > ₹50,000/month → prompt tenant about TDS u/s 194-IB / Section 393(1). | P0 | T |
| FR-10.2 | Pre-fill **Form 141 Schedule A** (challan-cum-statement) with tenant PAN, landlord PAN, property, rent, period, TDS amount. | P1 | T |
| FR-10.3 | Pay TDS via e-Pay Tax portal (UPI/net-banking/card) — API or guided deep-link. | P1 | T |
| FR-10.4 | Generate **Form 132** TDS certificate to share with landlord. | P1 | T |
| FR-10.5 | For audited tenants / businesses: support Form 26Q flow (TAN required, 10% on building rent). | P2 | T |
| FR-10.6 | Annual TDS summary in tenant's vault. | P1 | T |

### 8.11 Document Vault & Audit Trail

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-11.1 | Per-user encrypted vault holding all agreements, addenda, notices, e-stamp certificates, eSign audit trails, 65B certificates, rent receipts, TDS certificates. | P0 | B |
| FR-11.2 | Share signed document via WhatsApp / email / public read-only link (time-bound, watermarked). | P0 | B |
| FR-11.3 | Tamper verification — anyone with the PDF can verify its integrity against the stored eSign audit trail. | P1 | B |
| FR-11.4 | 7-year retention (per IT Act / Evidence Act / Income-tax); DPDP-aligned deletion after retention unless legally required. | P0 | B |
| FR-11.5 | Search, filter, tag. | P1 | B |

### 8.12 Renewal, Amendment & Termination

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-12.1 | Renewal reminders 60/30/7 days before expiry. | P0 | B |
| FR-12.2 | One-tap renewal (same terms) or revised terms; re-stamp + re-eSign; re-registration where needed. | P0 | B |
| FR-12.3 | Amendment workflow (e.g., rent revision mid-term) with side-letter eSign. | P1 | B |
| FR-12.4 | Termination / vacate notice with state-correct notice period and eSign + delivery proof. | P0 | B |
| FR-12.5 | Move-out checklist + handover photo log. | P1 | B |

### 8.13 Notifications, Communication & Support

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-13.1 | Notifications via push, SMS (transactional), WhatsApp Business. | P0 | B |
| FR-13.2 | In-app chat between landlord & tenant with the agreement as context. | P1 | B |
| FR-13.3 | Help centre + guided chatbot for legal/compliance FAQs. | P1 | B |
| FR-13.4 | Grievance redressal workflow per DPDP Rules (grievance officer contact visible in-app). | P0 | B |
| FR-13.5 | Multilingual support content (8 languages at GA). | P1 | B |

### 8.14 Admin / Compliance Console (internal, not in mobile app)

| ID | Requirement | Priority | Role |
| --- | --- | --- | --- |
| FR-14.1 | State-wise stamp duty / registration rule CMS (compliance team maintains). | P0 | Internal |
| FR-14.2 | ESP / e-stamp / UPI / bureau integration health + reconciliation. | P0 | Internal |
| FR-14.3 | DPDP consent ledger + rights-request workflow + breach-notification runbook. | P0 | Internal |
| FR-14.4 | Audit log of all template / rule changes (for legal defensibility). | P0 | Internal |
| FR-14.5 | Fraud / abuse monitoring (e.g., same Aadhaar used across many landlord accounts, suspicious rent values). | P1 | Internal |

---

## 9. Non-Functional Requirements

| Category | Requirement |
| --- | --- |
| **Performance** | Agreement creation wizard ≤3s screen-to-screen; eSign redirect-to-ESP ≤2s; vault document open ≤2s; rent payment confirmation ≤5s. |
| **Availability** | 99.5% for in-app flows; 99.9% for vault + eSign callback endpoints. Graceful degradation when an ESP/e-stamp portal is down (auto-failover to second ESP). |
| **Scalability** | Design for 1M agreements/year at GA, 10M by year-3. Stateless API tier; horizontally scalable; event-driven eSign/e-stamp orchestration. |
| **Security** | OWASP MASVS L2 for mobile; end-to-end TLS 1.3; AES-256 at rest; HSM-backed key management; signed PDFs (PAdES); no Aadhaar number stored (only masked reference); PII tokenisation; least-privilege internal access with full audit. Annual CERT-In empanelled VAPT; STQC audit for ASP onboarding per CCA. |
| **Privacy / DPDP** | Data Fiduciary posture; standalone DPDP notice; granular per-purpose consent with versioned records; easy withdrawal; rights (access, correction, erasure, grievance, nomination) in-app; data localisation (all Indian user data stored in India region); cross-border transfer only with explicit consent + whitelist; breach notification to DPB + users within prescribed timelines; Data Protection Officer + Grievance Officer designated. |
| **Aadhaar / eSign compliance** | CCA ASP onboarding completed; only CCA-empanelled ESPs; eSign audit logs archived per CCA guidelines; no Aadhaar number / biometric stored by RentSign. |
| **Accessibility** | WCAG 2.1 AA-equivalent on mobile; TalkBack/VoiceOver support; dynamic font scaling; high-contrast mode. |
| **Localization** | UI strings externalised; 8 languages at GA; agreement templates in English + state language where accepted. |
| **Observability** | Structured logs, metrics, traces (OpenTelemetry); per-agreement lifecycle event stream; SLO dashboards. |
| **Compliance monitoring** | Quarterly state-rule update cycle; monthly compliance attestation by legal counsel; ESP/e-stamp SLA monitoring. |
| **Compatibility** | Android 9+ (covers >95% of Indian installed base); iOS 15+. Low-bandwidth and intermittent-connectivity tolerant (offline draft caching). |

---

## 10. Legal Compliance Mapping (Traceability Matrix)

| Obligation | Source | How RentSign meets it | Feature IDs |
| --- | --- | --- | --- |
| Legal validity of e-signature | IT Act 2000 §3A; IT (Electronic Signature) Rules 2015 | Aadhaar eSign via CCA-empanelled ESPs; DSC option | FR-6.1–6.6 |
| E-record admissibility | Evidence Act §65B / BSA 2023 §63 | Auto-generated 65B certificate + audit trail | FR-6.5, FR-11.1 |
| Mandatory e-stamping | Indian Stamp Act 1899 + state amendments; e-stamp mandatory from 1 Jul 2025 | In-app e-stamp purchase via SHCIL / state portals | FR-5.1–5.5 |
| Mandatory registration | Registration Act 1908 §17(1)(d); MRC Act 1999 §55 (Maharashtra, all tenures) | State-aware registration advisor; e-registration for Maharashtra; appointment + checklist elsewhere | FR-3.5, FR-7.1–7.4 |
| Written agreement + deposit cap + refund timelines | Model Tenancy Act 2021 (where state adopted) | Templates + deposit cap warning + refund tracker | FR-3.2, FR-9.1–9.4 |
| Data protection | DPDP Act 2023 + DPDP Rules 2025 | Granular consent, rights, DPO, breach runbook, India data residency | FR-1.7, FR-1.10, FR-14.3, NFR Privacy |
| TDS on rent | Income-tax Act 2025 §393(1) (formerly §194-IB); Form 141 Schedule A; Form 132 | Auto-detect threshold, pre-fill Form 141, pay via e-Pay Tax, generate Form 132 | FR-10.1–10.6 |
| Recurring payment mandates | NPCI UPI Autopay / e-mandate rules | UPI Autopay registration + lifecycle | FR-8.1 |
| Consumer protection | ASCI guidelines; CG Act | Transparent pricing, no dark patterns, grievance redressal | FR-13.4, §12 pricing |
| Accessibility | RPwD Act 2016 | WCAG 2.1 AA-equivalent | NFR Accessibility |

---

## 11. High-Level System Architecture

### 11.1 Mobile clients

- **Android (primary)** and **iOS (secondary)** built on a single cross-platform codebase — recommended **Flutter** (strong Indian dev ecosystem, good offline support, mature UPI/SDK integration) or **React Native**. Native modules for camera, biometric, and where required by ESP SDKs.
- Offline-first draft editing with sync-on-reconnect.
- Secure local storage (Android Keystore / iOS Secure Enclave) for tokens; no PII cached at rest beyond session.

### 11.2 Backend services (modular monolith → microservices)

- **Identity & KYC service** — OTP, Aadhaar eKYC orchestration, PAN validation, role/profile management.
- **Property & agreement service** — templates, rules engine, draft state, field placement.
- **Stamp duty rules engine** — versioned state-wise rules with effective dates; published by compliance console.
- **e-Stamp service** — integrations with SHCIL + state portals; payment, reconciliation.
- **eSign orchestration service** — multi-ESP router (eMudhra + Capricorn at launch), ASP callbacks, audit trail + 65B cert generation.
- **Registration service** — IGR Maharashtra e-registration; sub-registrar appointment APIs where available.
- **Payments service** — UPI Autopay mandate lifecycle, UPI one-time, NEFT/RTGS; nodal/escrow (P2).
- **Rent & deposit service** — schedules, receipts, settlement flows.
- **TDS service** — threshold detection, Form 141 / Form 132 generation, e-Pay Tax integration.
- **Vault service** — encrypted document store, sharing, integrity verification.
- **Notification service** — push (FCM/APNs), transactional SMS (DLT-compliant), WhatsApp Business.
- **Compliance console** — internal admin CMS for rules, ESP/e-stamp health, consent ledger, grievance workflow.

### 11.3 External integrations

- **eSign ESPs:** eMudhra, Capricorn (CCA-empanelled); fallback to C-DAC / Protean.
- **e-Stamp:** SHCIL + state portals (Kaveri, IGR Maharashtra, IGRSUP, etc.).
- **Aadhaar eKYC:** via ESP (RentSign does not directly integrate with UIDAI; this keeps ASP scope simpler and within UIDAI's permitted use).
- **UPI / payments:** Razorpay / Cashfree / PayU aggregator for UPI Autopay mandate registration + recurring debit; or direct NPCI member-bank sponsorship at scale.
- **Credit bureau:** CIBIL / Experian (opt-in tenant screening).
- **WhatsApp Business API** for delivery of signed documents and reminders.
- **DLT-approved SMS** providers for transactional SMS.
- **India-region cloud** (AWS Mumbai / Azure Central India / GCP Mumbai) for data residency.

### 11.4 Data model (high level)

Core entities: `User` (with roles), `Property`, `CoOwner`, `Agreement` (draft/stamped/signed/registered), `Signer`, `Field`, `ESignTransaction`, `EStampCertificate`, `RegistrationFiling`, `RentSchedule`, `Payment`, `RentReceipt`, `Deposit`, `DepositSettlement`, `TDSFiling`, `Document` (vault item), `ConsentRecord` (versioned per purpose), `AuditEvent`. All PII fields tokenised; Aadhaar never persisted.

---

## 12. Pricing & Monetisation

### 12.1 Principles

- Free to install and free to draft; pay only at execution.
- Transparent pass-through of government fees (stamp duty, registration, TDS) and per-signature ESP cost.
- No dark patterns; prices shown before any payment.

### 12.2 Proposed tiers (illustrative)

| Tier | Price (incl. GST) | Includes |
| --- | --- | --- |
| **Free (Draft & Review)** | ₹0 | Draft agreement, share, review, in-app chat. No stamping/eSign. |
| **Pay-per-Agreement** | ₹199 platform fee + pass-through (e-stamp + ~₹15 per eSign + state registration fee) | End-to-end execution for one agreement. |
| **RentSign Plus (annual)** | ₹999/year per landlord | Unlimited agreements, free renewals, UPI Autopay, vault, TDS assistant, priority support. |
| **Tenant — Free** | ₹0 | Signing, rent payment, receipts, TDS assistant, vault. |
| **Tenant — Plus (optional)** | ₹299/year | CIBIL pull, multi-property tenancy tracking, priority support. |

### 12.3 Government fee pass-through (no markup)

- e-Stamp duty: actual state rate.
- eSign per signature: actual ESP fee (~₹15).
- Registration fee: actual state fee (e.g., ₹1,000 urban Maharashtra).
- TDS: actual tax amount, paid to the Government, not to RentSign.

### 12.4 Revenue mix

Platform fee + annual subscriptions + optional bureau pull + future escrow/settlement fees. No ads. No data sale.

---

## 13. User Experience Principles

1. **Plain language first.** Every legal clause has a one-line plain-English summary; the legal text is one tap away, not the default.
2. **Two-screen rule for the wizard.** Common path ≤6 screens; advanced options hidden behind "Customise".
3. **Same document, same status.** Both parties see identical, real-time status of the agreement.
4. **Trust signals.** ESP/e-stamp logos, "Aadhaar eSign — legally valid under IT Act 2000 §3A" badge, 65B certificate preview.
5. **India-respectful defaults.** PIN code → state → language auto-detect; regional language templates; rupee formatting (₹, lakh/crore); DD-MM-YYYY dates.
6. **Forgiving of errors.** Drafts auto-save; eSign failures have clear re-try; counterparty not responding? gentle reminders, not nags.
7. **Senior-friendly mode** and **low-bandwidth mode** as first-class settings.
8. **No surprise fees.** Final cost screen shows every line item before payment.

---

## 14. Phased Roadmap

### Phase 0 — Foundations (pre-MVP)
- CCA ASP onboarding with at least one ESP; eMudhra + Capricorn integrations.
- SHCIL + 2 state e-stamp portal integrations (Maharashtra, Karnataka).
- DPDP consent ledger, notice, DPO/Grievance Officer appointment, India-region infra.
- State stamp duty / registration rules engine for top 4 states.

### Phase 1 — MVP (P0 features, 2 states)
- Maharashtra + Karnataka end-to-end: draft → stamp → eSign → (e-registration for MH) → vault.
- UPI one-time + Autopay rent; rent receipts; deposit tracking.
- Landlord + Tenant apps (Android first, iOS second).
- English + Hindi + Marathi + Kannada UI.

### Phase 2 — GA (top 8 states, full P1)
- Add Tamil Nadu, Telangana, Delhi, UP, Gujarat, West Bengal.
- TDS assistant (Form 141 / Form 132) live.
- Renewals, amendments, termination notices.
- Tenant verification pack with opt-in CIBIL pull.
- In-app chat, WhatsApp delivery.

### Phase 3 — Expansion
- All 36 states/UTs rules coverage; regional language templates.
- Escrow/nodal settlement; deposit dispute mediation.
- iOS feature parity; lightweight web read-only vault.
- NRI mode; senior mode polish.

### Phase 4 — Adjacencies (v2 candidates, out of current scope)
- Listings marketplace; broker partner channel; commercial leasing; PG/co-living; renter insurance / deposit-guarantee partnerships.

---

## 15. Success Metrics / KPIs

| Category | Metric | Target (12 months post-GA) |
| --- | --- | --- |
| Adoption | Monthly active users (MAU) | 500k |
| Adoption | Agreements executed via app | 100k / month |
| Quality | % of agreements fully stamped + eSigned + (if required) registered | ≥ 98% |
| Quality | Agreement completion rate (started → signed) | ≥ 70% |
| Reliability | eSign success rate (first attempt) | ≥ 97% |
| Compliance | DPDP rights-request turnaround | ≤ 30 days |
| Compliance | Legal defect rate (post-execution audit sample) | ≤ 0.5% |
| Trust | NPS (landlord / tenant) | ≥ 45 |
| Revenue | Paying landlords (Plus + pay-per-agreement) | 50k |
| Retention | 12-month landlord retention | ≥ 70% |

---

## 16. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| State rules change frequently (stamp duty, registration) | High | High | Compliance console + quarterly update cycle + legal counsel attestation; "rules version" stamped on every agreement. |
| ESP / e-stamp portal downtime | Medium | High | Multi-ESP router with failover; multi-portal e-stamp; clear user messaging + retry. |
| Aadhaar eKYC / OTP friction (international NRI, network) | Medium | Medium | NRI OTP fallback; retry; assisted WhatsApp support. |
| DPDP enforcement evolution (Consent Managers Nov 2026; full May 2027) | High | High | Build to full-obligation bar from day one; integrate a registered Consent Manager once regime live. |
| Misuse / fraud (fake landlord listings, deposit scams) | Medium | High | KYC + PAN + ownership self-declaration + optional property-tax/electricity bill; fraud monitoring; flag-and-hold for suspicious patterns. |
| Maharashtra e-registration API dependencies | Medium | High | Build with manual fallback; partner with e-registration service providers if direct API access is restricted. |
| TDS rule changes (Income-tax Act 2025 transition) | Medium | Medium | Rules engine versioned by FY; auto-update on 1 April each year. |
| User pushes agreement outside the app after draft (avoiding fees) | Medium | Medium | Drafts are watermarked; e-stamp + eSign are only triggered inside the app; value of vault + receipts + TDS keeps users in-app. |
| Legal liability for defective templates | Low | High | Lawyer-reviewed state templates; quarterly review; clear "guidance, not legal advice" disclaimer; ToS + professional indemnity. |
| Data breach of PII / Aadhaar metadata | Low | Very High | No Aadhaar number stored; India-region encryption; HSM keys; CERT-In VAPT; breach runbook; cyber insurance. |

---

## 17. Open Questions & Dependencies

1. **ESP choice & commercial terms** — finalise eMudhra vs Capricorn vs both; per-signature unit economics.
2. **Direct IGR Maharashtra e-registration API access** — confirm whether RentSign can integrate directly or must partner with an existing e-registration service provider.
3. **UPI Autopay above ₹15,000 recurring cap** — confirm NPCI's latest threshold and the bank-sponsorship path for higher recurring amounts (most rents are well above ₹15,000 in metros).
4. **Consent Manager integration** — once the DPDP Consent Manager regime goes live (~Nov 2026), decide whether to register RentSign as a Consent Manager or integrate with registered ones.
5. **Language acceptance of regional-language agreements by sub-registrars** — some states accept only English / bilingual at registration; confirm per state.
6. **Tenant screening data sourcing** — finalise CIBIL vs Experian vs CRIF; consent + pricing model.
7. **Insurance / deposit-guarantee partnership** — explore (v2) to backstop deposit refunds.
8. **iOS distribution in India** — confirm App Store availability + UPI SDK support on iOS (some Indian UPI SDKs are Android-first).

---

## 18. Glossary

| Term | Meaning |
| --- | --- |
| **Aadhaar eSign** | Aadhaar-based electronic signature service under IT Act 2000 §3A, operated by CCA-empanelled ESPs. |
| **ASP** | Application Service Provider — RentSign's role w.r.t. the ESP. |
| **CCA** | Controller of Certifying Authorities (MeitY) — regulates ESPs/CAs. |
| **DSC** | Digital Signature Certificate — USB-token-based e-signature for companies/power-users. |
| **DPDP** | Digital Personal Data Protection Act, 2023 + Rules 2025. |
| **e-Stamp** | Digitally issued stamp certificate (SHCIL / state portals) evidencing stamp-duty payment. |
| **ESP** | eSign Service Provider (eMudhra, CDAC, Protean, Capricorn, Sify, (n)Code). |
| **L&L** | Leave & Licence — the common Indian residential structure, typically 11 months, exempt from compulsory registration in most states. |
| **MTA** | Model Tenancy Act, 2021 — central model; binding only where states enact. |
| **Section 65B certificate** | Evidence Act §65B / BSA 2023 §63 certificate for admissibility of electronic records. |
| **Sub-registrar** | Local Registration Authority under the Registration Act, 1908. |
| **TDS u/s 194-IB / §393(1)** | Tax Deducted at Source on rent > ₹50,000/month by non-audited individual/HUF tenants. |
| **UPI Autopay** | NPCI's recurring UPI mandate (e-mandate) for subscriptions/recurring payments. |

---

## 19. Appendix A — Illustrative State-Wise Stamp Duty (Residential, 11-month L&L)

> Maintained by the compliance console; values below are illustrative and must be re-verified at the time of agreement creation.

| State | Stamp duty formula (residential, ≤11 months) | Min | Registration fee | Registration mandatory? | Official portal |
| --- | --- | --- | --- | --- | --- |
| Maharashtra | 0.25% × (total rent + non-refundable deposit + 10% p.a. × refundable deposit) | ₹100 | ₹1,000 (urban) / ₹500 (rural) | **Yes — all tenures** (MRC Act §55) | igrmaharashtra.gov.in |
| Karnataka | ₹100–₹500 flat (typically on ₹200–₹500 stamp paper) | ₹100 | Per state fee | >12 months only | Kaveri Online |
| Delhi | ₹100 stamp paper (standard); 2% for >12 months up to 5 yrs | ₹100 | Per state fee | >12 months only | e-Stamp SHCIL |
| Tamil Nadu | ₹1 per ₹100 of annual rent + 1% for 1–3 yr | ₹20 | Per state fee | Yes (TN L&T Act 2017) | Tamil Nadu e-Stamp |
| Telangana | 0.4% × total rent for the period | ₹100 | Per state fee | >12 months only | Telangana e-Stamp |
| Gujarat | 0.2% × total rent for the period | ₹100 | Per state fee | >12 months only | Gujarat IGR |
| Uttar Pradesh | ₹500 flat (residential, ≤5 yrs) | ₹100–₹200 | ₹150 | Optional (≤12 mo) | IGRSUP |
| West Bengal | Per state slab on annual rent + deposit | ₹100 | Per state fee | >12 months only | WB IGR |

> For tenures >12 months (or any tenure in Maharashtra), additional stamp duty slabs and mandatory registration apply — handled by the rules engine.

---

## 20. Appendix B — Reference Legal Citations

- Information Technology Act, 2000 — §§3A, 5, 10A.
- IT (Electronic Signature) Rules, 2015 — GSR 61(E).
- Indian Stamp Act, 1899 + state amendments; e-stamp mandatory from 1 July 2025.
- Registration Act, 1908 — §§17(1)(d), 18, 49.
- Maharashtra Rent Control Act, 1999 — §55.
- Model Tenancy Act, 2021 (central model).
- Digital Personal Data Protection Act, 2023 + Digital Personal Data Protection Rules, 2025 — G.S.R. 846(E).
- Indian Evidence Act, 1872 — §65B; Bharatiya Sakshya Adhiniyam, 2023 — §63.
- Income-tax Act, 2025 — §393(1) (formerly §194-IB); Form 141 Schedule A; Form 132 (certificate).
- NPCI UPI Autopay / e-mandate framework.

---

_End of PRD v1.0._
