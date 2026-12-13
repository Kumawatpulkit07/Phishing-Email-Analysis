# Task 2 — Phishing Email Analysis

**Elevate Labs | Cyber Security Internship**

## Project objective
Analyze a suspicious email sample, identify phishing indicators, interpret sender/header evidence, and document safe response actions.

## Case selected
A publicly available real-world advance-fee scam email with the subject **"Attention Dear Beneficiary"**. The original `.eml` and a published technical analysis are available from the source repository below.

## Repository contents
- `report.md` — case study, header interpretation, phishing indicators, risk assessment, limitations, and response.
- `sample/public_sample_header_and_body_excerpt.txt` — selected raw-header and body excerpts transcribed from the public `.eml`; this is not the full original email.
- `interview_questions.md` — answers to the eight questions in the Elevate Labs task sheet.
- `evidence/` — space for optional screenshots you personally capture.

## Primary source material
1. Original public sample (`.eml`): https://raw.githubusercontent.com/ojasy/Phishing-Email-Analysis/main/samples/First_Email.eml
2. Published case analysis: https://github.com/ojasy/Phishing-Email-Analysis/blob/main/docs/01-email1-advance-fee-scam.md
3. Source repository overview: https://github.com/ojasy/Phishing-Email-Analysis

The sample SHA-256 recorded by its source repository is:
`d7942b86529946bff77914a0569c1c8ee31f6dc3aa647289747cdae21638ddb0`

## Method
1. Reviewed the raw message's sender, Reply-To, Return-Path, Received, and Authentication-Results fields.
2. Compared the claimed sender domain with the sending host and IP recorded in the headers.
3. Interpreted SPF, DKIM, and DMARC exactly as reported in the raw message.
4. Reviewed the body for urgency, financial lures, impersonation, secrecy, and reply-based engagement.
5. Checked the source analysis for whether URLs or attachments were present.
6. Documented limitations and recommended safe handling.

## Important transparency note
This is a **desk-based analysis of a public research sample**, not a claim that I personally received the email or independently ran every OSINT/security scan. The raw sample is hosted by a third party. The local sample file is only an excerpt. No fabricated screenshots, tool outputs, or scan results are included.

## Safety
Do not reply to, forward to unsuspecting recipients, or interact with phishing content. Do not visit malicious infrastructure. This project is for defensive education and awareness only.
