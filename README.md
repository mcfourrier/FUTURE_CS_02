# FUTURE_CS_02 — Phishing Email Detection & Awareness

This repository contains sample **phishing emails** and supporting material used for a security project focused on **phishing detection** and **user awareness**.

> Note: the repository currently serves mainly as a **dataset/resources** repo (emails, screenshots, report). It does not include a full detection pipeline at the root.

---

## What’s inside

### `Phishing_Mail/` (3 samples)
Contains **three phishing email samples** in `.eml` format:

- `mail_1.eml`
- `mail_2.eml`
- `mail_3.eml`

These are provided as examples to analyze typical phishing indicators (headers, spoofing attempts, social engineering language, URLs, attachments, etc.).

### `Screenshot/`
Contains screenshots related to the emails, organized per sample:

- `Screenshot/mail_1/`
- `Screenshot/mail_2/`
- `Screenshot/mail_3/`

### `Reports/`
Project report (PDF):

- `Phishing Email Detection & Awareness Report.pdf`

---

## Suggested analysis workflow

- **Open `.eml` files** with a mail client such as Thunderbird
- Review:
  - email **headers** (From / Reply-To / Return-Path, authentication results if present)
  - **links/domains** (mismatches, look‑alike domains, redirects)
  - **content patterns** (urgency, threats, rewards, impersonation)
  - **attachments** (types, naming tricks)

---

## Phishing indicators checklist

Use this as a quick checklist when reviewing each sample:

### Sender & identity
- Display name does not match the sender domain
- `From` domain differs from `Reply-To` domain
- Suspicious `Return-Path`
- Look‑alike domains (typosquatting), unexpected TLDs, punycode/IDN tricks

### Authentication & headers (when available)
- SPF / DKIM / DMARC results indicate **fail** or **softfail**
- Email originates from unusual infrastructure / IP ranges
- Inconsistent mail routes or abnormal sending patterns

### Links & web content
- URL text shown ≠ actual link target
- Shorteners, redirects, tracking links, “login” pages on non‑official domains
- Links to raw IPs or uncommon ports
- Mixed domains in the same email (legit brand + random domains)

### Message content
- Urgency, fear, threats, or pressure (“act now”, “account suspended”)
- Requests for credentials, payments, MFA codes, personal details
- Unusual formatting, spelling mistakes, generic greetings
- Unexpected invoices, HR docs, shipping notifications

### Attachments
- Executables or risky types (`.exe`, `.js`, `.iso`, `.img`, macro docs)
- Archive chains (`.zip` inside `.zip`) or password-protected archives
- Filenames designed to look harmless (“Invoice.pdf.exe”)

---

## How to extract indicators (IOCs)

Below are common **Indicators of Compromise (IOCs)** you can extract from each `.eml`:

### Email IOCs
- Sender addresses (`From`, `Reply-To`)
- Domains found in headers (sender domain, relay domains)
- Sending IPs (from `Received:` headers)
- Message-ID domain
- Subjects and common lure keywords (useful for detection rules)

### URL / Domain IOCs
- All URLs found in the body (HTML + plain text)
- Domains and subdomains (including redirect domains)
- URL paths and query parameters (campaign identifiers)
- Shortener targets (resolve carefully in a sandbox)

### Attachment IOCs (if attachments exist)
- Attachment filenames and MIME types
- Hashes (SHA256 preferred) of extracted attachments
- Embedded URLs inside attachments (Office docs, PDFs)

### Practical tips
- Prefer extracting URLs/domains **without clicking** (copy link target / view source).
- For headers, focus on `Received:`, `From:`, `Reply-To:`, `Return-Path:`, and authentication results.
- Keep IOCs in a structured format (CSV/JSON) per sample, e.g.:
  - `sample_id, sender, reply_to, sending_ips, urls, domains, attachment_hashes`

---

## Safety note

Handle these samples carefully:
- Do **not** click unknown links.
- Do **not** open attachments on a non-isolated machine.
- Use a sandbox/VM if you need to inspect anything interactively.

---

## Repository structure

- `README.md` — documentation
- `Phishing_Mail/` — phishing `.eml` samples (3)
- `Screenshot/` — screenshots per sample
- `Reports/` — report PDF

---

## License

No license is currently specified. If you plan to share/reuse this material, add a `LICENSE` file (e.g., MIT, Apache-2.0).
