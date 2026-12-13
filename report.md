# Phishing Email Analysis Report
## Elevate Labs Cyber Security Internship — Task 2

**Case:** Advance-fee phishing / impersonation email ("Attention Dear Beneficiary")  
**Sample type:** Publicly available real-world research sample; redacted/handled for educational analysis  
**Reported message date:** 6 December 2023 (as recorded in the sample)  
**Verdict:** Malicious — advance-fee fraud / social engineering

> Transparency: This is a desk-based analysis of a publicly available research sample and its published raw `.eml` source. The original sample is hosted by a third-party GitHub repository. This report does not claim that the author personally received the email or independently ran a live scan. The header values below are transcribed from the public raw message and cross-checked against the repository's written analysis.

## 1. Objective
Identify phishing characteristics in a suspicious email, review sender authenticity and email headers, examine the message content, and document indicators and safe response actions.

## 2. Source and sample integrity
- Public case-study repository: https://github.com/ojasy/Phishing-Email-Analysis
- Raw `.eml` sample: https://raw.githubusercontent.com/ojasy/Phishing-Email-Analysis/main/samples/First_Email.eml
- Published case analysis: https://github.com/ojasy/Phishing-Email-Analysis/blob/main/docs/01-email1-advance-fee-scam.md
- Sample filename: `First_Email.eml`
- SHA-256 stated by the source repository: `d7942b86529946bff77914a0569c1c8ee31f6dc3aa647289747cdae21638ddb0`

The source repository describes this as an advance-fee scam. The original `.eml` is the authoritative artifact for the transcribed header/body fields. A short excerpt is included in `sample/`; it is not represented as the complete message.

## 3. Email overview
The email uses the subject **"Attention Dear Beneficiary"**. It claims that the recipient has been selected to receive COVID-relief funds worth USD 16,000,000. It describes delivery of the money in luggage and asks the recipient to choose between two supposed diplomatic agents by email. It also instructs the recipient not to discuss the delivery with third parties.

This is a classic advance-fee/social-engineering lure: an implausibly large unexpected payment is used to initiate a conversation, after which the victim may be asked for personal information or fees.

## 4. Header analysis

| Header field | Observed value | Security interpretation |
|---|---|---|
| From | `p.chambers@sasktel.net` with display name "Mrs Janet Yellen" | Display-name/identity mismatch; the display name does not authenticate the sender. |
| Reply-To | `agentcynthiajamescontact01@gmail.com` | Reply address differs from the From domain and diverts replies to a free-mail account. |
| Return-Path | `p.chambers@sasktel.net` | Envelope return address is not the same as the Reply-To destination. |
| Received origin | `mail.yobow.cn` — `183.56.179.169` | The sender-side host/domain does not align with the claimed `sasktel.net` identity. |
| SPF | `softfail` for `sasktel.net` | The sending IP was not authorized by the sender domain's SPF policy, according to the receiving system's recorded result. |
| DKIM | `none` | No DKIM signature was reported for this message. |
| DMARC | `none` | No DMARC policy/result was available in the recorded authentication result; do not describe this as a DMARC fail. |
| Subject | `Attention Dear Beneficiary` | Generic beneficiary wording supports the mass-scam pattern. |
| Date | Wed, 6 Dec 2023 05:00:12 -0800 | Recorded message date in the raw source. |
| X-Mailer | Microsoft Outlook Express 6.00.2600.0000 | Old client string; suspicious in context, but not conclusive on its own. |
| Spam flag | `X-Synology-Spam-Flag: yes` | The receiving environment marked the message as spam. |

### Authentication interpretation
The raw message contains `spf=softfail`, `dkim=none`, and `dmarc=none`. SPF softfail means the sender domain's policy indicates that the connecting IP is not an authorized sender, but the policy is not a hard reject. DKIM `none` means no DKIM signature was reported. DMARC `none` means no DMARC policy/result was available in the shown result. These values must not be inaccurately rewritten as three authentication failures.

### Routing interpretation
The raw header records the message arriving from `mail.yobow.cn` at `183.56.179.169`, while the visible From address claims `sasktel.net`. This mismatch is a strong warning sign. The published case analysis also reports that the sending IP did not match the authorized senders in the `sasktel.net` SPF record.

## 5. Body and social-engineering analysis

| Indicator | Evidence in message | Why it is suspicious |
|---|---|---|
| Unrealistic financial reward | USD 16,000,000 COVID-relief funds | Uses greed/curiosity to engage the recipient. |
| Generic greeting | "Attention: Email Owner" / "Dear Beneficiary" | Does not establish a genuine relationship with the recipient. |
| Authority impersonation | Claims to represent a funds authority and references a bank | Borrows institutional credibility without proof. |
| Reply-based engagement | Asks recipient to choose a diplomatic agent by email | Starts a conversation that can be used for follow-up fraud. |
| Secrecy instruction | Says not to discuss the delivery with third parties | Isolates the victim from advice and verification. |
| Name/address mismatch | Names of supposed agents paired with free-mail addresses | Makes the claimed official process less credible. |
| Poor language quality | Awkward grammar and phrasing throughout the body | Supports the suspicion, although grammar alone is not proof. |

## 6. URLs and attachments
The examined sample is described by the source analysis as containing **no URLs and no attachments**. The lure operates through social engineering and replies rather than a clickable link. Therefore:
- URL reputation scanning was not applicable to this sample.
- Attachment analysis was not applicable.
- Do not invent VirusTotal/urlscan results for this case.

## 7. Indicators of compromise (IOCs)
These indicators are included solely as historical research artefacts from the public sample. They should not be treated as current threat-intelligence verdicts.

| Type | Value |
|---|---|
| Sending host | `mail.yobow.cn` |
| Sending IP | `183.56.179.169` |
| Claimed From domain | `sasktel.net` |
| Reply-To | `agentcynthiajamescontact01@gmail.com` |
| Subject | `Attention Dear Beneficiary` |
| Message date | 6 December 2023 |

## 8. Risk assessment
**Assessment: High confidence phishing / advance-fee scam.**

The verdict is supported by the mismatch between claimed sender and sending infrastructure, SPF softfail, unrelated Reply-To address, implausible financial promise, secrecy instruction, and spam classification in the message headers. No single header field is sufficient alone; the combined technical and contextual evidence supports the conclusion.

## 9. Recommended handling
1. Do not reply, send money, disclose personal details, or share identity documents.
2. Report the message to the mail provider or organizational security team.
3. Preserve the original `.eml` and full headers for investigation.
4. Search for other messages with the same subject, sending host/IP, and Reply-To address, while accounting for the possibility of spoofed legitimate domains.
5. If anyone replied or shared information, stop contact, notify the relevant security team, and assess potential financial/identity exposure.
6. Do not block a legitimate third-party domain solely because it appears in a spoofed From field; validate indicators before blocking.

## 10. Limitations
- The analysis is based on a public sample and its publicly documented case study.
- The sample is historical (December 2023); infrastructure reputation and ownership can change.
- The report does not claim a new live VirusTotal, urlscan, WHOIS, or DNS lookup.
- No URL or attachment existed in this sample, so those checks were not applicable.
- The included sample file is an excerpt, not the complete `.eml`.

## 11. Conclusion
The analyzed email is a malicious advance-fee scam that impersonates a credible identity and uses an implausible financial reward to induce a reply. Header evidence shows an unrelated sending host, a Reply-To mismatch, and SPF softfail with no DKIM signature reported. The body uses authority, secrecy, and financial temptation to manipulate the recipient. The message should be reported and deleted, and any replies should be treated as a potential fraud incident.
