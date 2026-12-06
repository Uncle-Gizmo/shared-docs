# PaperWork — Builder process readiness and email routing discussion

**Date:** 6 December 2026 (Europe/London)  
**Participants:** Tony Hine (Uncle-Gizmo) and Grok  
**Status:** Discussion only. Nothing started or built.  
**Source:** Live conversation. Exported for review in the shared area.

---

## 1. Access to PaperWork markdown documents

Tony asked whether Grok can see all the markdown documents related to paperwork on Uncle-Gizmo’s GitHub (via the connected GitHub MCP).

**Answer:** Yes.

- Primary location: private repo **Uncle-Gizmo/PaperWork** (formerly Paperwork Not Robots, renamed 4 Nov 2026).  
  Contains ~70+ markdown files covering architecture, decisions, research, flowcharts, schema notes, PODDS material, practice samples (fictional Hartwell Plumbing & Heating), build notes, etc.
- Secondary: public **Uncle-Gizmo/shared-docs** (health report and Mazda fault codes).

Full tree and contents of key files (README, docs/README, progress-and-process, decision-log, mailbox connector, gaps brief, design review, Neon/Vercel accounts note, etc.) were retrieved and available for discussion.

There is already a dedicated **PaperWork** Grok Bot whose description matches the project and which is instructed to hand build/PC work to Bot Engineering.

---

## 2. Readiness to start the builder process

Tony asked: “Do you have enough information to start the builder process? Do not start it I want to discuss it first.”

**Answer:** No — not enough to start a real builder process, and nothing was started.

### What is clear
The design notes are extensive. The intended shape is:
- Deterministic extraction first (Python scripts / rules)
- Shared multi-tenant Postgres with row-level security (`tenant_id` + FORCE RLS)
- Residual free-text for what cannot be cleanly extracted
- Bots work only on structured data
- Human approval on anything outbound
- Decision logging by deterministic code

The progress-and-process note says the architecture is clear enough to prototype the deterministic stage against the sample emails and sheets.

### What blocks a start
The project’s own 5 December 2026 research brief (`docs/research/paperwork-gaps-for-grok-heavy-2026-12-05.md`) states:

> Status: research brief only. Nothing built.

It lists open items that must be resolved before build, including:
1. Inbound email handling and quarantine (raw MIME separate from what bots see; “proof by quotation”)
2. Personal text in the permanent log (GDPR erasure / retention)
3. Per-firm encryption for sensitive fields (bank details, key-safe codes, etc.)
4. Outbound sending checks, caps, anti-rubber-stamp approval
5. Identity and access (shared GitHub identity, broad tokens, builder-agent guardrails)
6. Attachment scanning and sender authenticity (SPF/DKIM/DMARC, lookalike domains)
7. Cost and rate caps per firm
8. Model pinning
9. Legal: DPIA (very likely mandatory even for customer zero), ICO fee, DPAs, privacy notices, retention schedule, breach plan, etc.

Any actual start would normally go through the existing PaperWork bot or Bot Engineering, and only after explicit approval of the next step.

---

## 3. Email routing through Cloudflare

Tony said: “But we have already identified the emails should be rooted through cloudflare?”

**Clarification from the recorded design:**

It is **not** a settled decision that firm email should be routed through Cloudflare.

### Canonical email design (2 December 2026)
File: `docs/decisions/paperwork-mailbox-connector-2026-12-02.md`

- One **mailbox connector** interface with provider adapters
- Order: Gmail first (history IDs + push), then Zoho Mail, later Outlook / Microsoft 365
- OAuth per firm per mailbox; read and send scopes separate
- PaperWork stores its own copy (raw MIME + parsed fields; attachments in object storage)
- Human approval on every outbound message
- Bots never talk to the provider APIs directly
- Inbox is append-only and separate from jobs; many-to-many email–job links

### Where Cloudflare appears
- As the planned **web / Workers / Hyperdrive / R2** side (Neon/Vercel accounts note of 4 Dec recommends a new direct Neon project + Cloudflare Hyperdrive + R2 for PaperWork).
- Listed as a sub-processor.
- In the 5 Dec gaps brief, as a **research constraint**: “Cloudflare for the web side, where Cloudflare Email Routing or Email Workers **might fit**.”  
  That is guidance for investigating safer inbound handling, not a decision that firms’ live mail should be routed through Cloudflare.

**Current recorded position:** Firms keep their existing Gmail / Zoho / Outlook mailboxes. PaperWork connects via OAuth adapters. Cloudflare is the place for the web app, Workers, and file storage, and a candidate to investigate for safer inbound processing.

If the intention is to change this and make Cloudflare Email Routing (or Email Workers) the primary path, the implications (MX changes, SPF/DKIM/DMARC, relationship to the Gmail-first adapter plan, quarantine, etc.) need to be discussed first.

---

## 4. Status

- Discussion only.
- Nothing has been started, built, or changed in the PaperWork repo or elsewhere.
- Ready to continue the discussion on gaps, sequencing, the first prototype, Cloudflare email options, or how to involve the PaperWork bot / Bot Engineering later.

**Related private repo:** https://github.com/Uncle-Gizmo/PaperWork  
**This export:** in the public shared-docs repo for LLM review.
