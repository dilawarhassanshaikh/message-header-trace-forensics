<div align="center">

# >_ Header Trace

**Holistic hop-by-hop & authentication forensics for reported email headers.**

Paste raw headers in, get a triage-ready picture out — no backend, no data transmitted, nothing logged.

[![Live Tool](https://img.shields.io/badge/live-github.io-4FC3F7?style=flat-square)](https://dilawarhassanshaikh.github.io/message-header-trace-forensics/)
[![Zero backend](https://img.shields.io/badge/backend-none-39D9A6?style=flat-square)](#how-it-works)
[![Dependencies](https://img.shields.io/badge/dependencies-0-39D9A6?style=flat-square)](#tech)
[![License: MIT](https://img.shields.io/badge/license-MIT-8593A8?style=flat-square)](#license)

**[Open the live tool →](https://dilawarhassanshaikh.github.io/message-header-trace-forensics/)**

</div>

---

## Contents

- [Why this exists](#why-this-exists)
- [Features](#features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Usage](#usage)
- [Notes & limitations](#notes--limitations)
- [Tech](#tech)
- [License](#license)

## Why this exists

Microsoft's Message Header Analyzer decodes headers, but the output is a raw technical dump — great for someone who already knows what SCL, compauth, or a `Received` chain means, not so great for a first responder trying to get a fast answer, or for handing to a less technical stakeholder mid-incident. Getting the full picture usually means cross-referencing the raw header source with a separately-pulled Extended Message Trace.

**Header Trace consolidates both into one visual, holistic view** — paste, click analyze, and get a plain-language verdict alongside the technical detail underneath it.

## Features

| | |
|---|---|
| 🗺️ **Live flow map** | Sender → edge transport → antispam → Exchange Online → mailbox, rendered as an animated node graph. Hop gaps of 5+ min glow amber, 30+ min glow red with the exact delay labeled. |
| ✅ **Plain-language verdict banner** | One sentence at the top telling you whether to trust the sender, generated from combined SPF/DKIM/DMARC/composite-auth/SCL logic — not just a wall of raw results. |
| 🔐 **Authentication chips** | Color-coded SPF, DKIM, DMARC, Composite (compauth), SCL, and BCL at a glance — green pass, red fail, amber soft-fail/neutral, grey not present. |
| ⏱️ **Hop-by-hop timeline** | Every `Received` header decoded into `from → by`, protocol, and timestamp, in chronological order, with the same delay-flagging as the flow map. |
| 🛡️ **Spam filter verdict decode** | `X-Forefront-Antispam-Report` / `X-Microsoft-Antispam` KV pairs translated into plain English — SCL, BCL, PCL, CTRY, SFV, DIR, CAT. |
| 🏢 **Client auth & tenant path** | `AuthAs` / `AuthMechanism` / `AuthSource`, `X-Originating-IP`, and cross-tenant headers — useful for tracing internal vs. external vs. anonymous senders and B2B/guest mail flow. |
| 📄 **Raw header viewer** | Collapsible pane with the untouched pasted source for anyone who wants to eyeball it directly. |
| 🌓 **Light / dark theme** | One click swaps the entire palette — no reload. |
| 🔒 **Fully client-side** | Everything runs in the browser. Nothing you paste is transmitted, stored, or logged anywhere. |

## Screenshots

<!--
  Drop screenshots into docs/screenshots/ and uncomment the rows below.
  Suggested filenames: overview.png, flow-map.png, verdict-and-auth.png,
  hop-timeline.png, spam-filter.png, client-auth.png
-->
<!--
![Header input, live flow map, and verdict summary](docs/screenshots/overview.png)
![Hop-by-hop delivery path with delay flags](docs/screenshots/hop-timeline.png)
![Spam filter verdict and client authentication tables](docs/screenshots/spam-filter.png)
-->

Paste headers → the flow map animates in, the verdict banner renders at the top of the summary card, and the hop-by-hop / spam-filter / client-auth sections populate below it. Try it live or click **Load sample** in the tool for a pre-built spoofed-invoice walkthrough.

## How it works

Everything runs entirely in the browser in vanilla JavaScript — no framework, no server, no external calls except loading two Google Fonts. Clicking **Analyze headers** runs this pipeline against the pasted text:

1. **Parsing** — raw text is unfolded (RFC 5322 continuation lines rejoined), then split into a header-name → values map, preserving order and repeated headers like multiple `Received:` lines.
2. **Flow map** — the first `Received` header (bottom of the raw source) is the origin; each hop's `by` server is classified by hostname pattern (EOP/Antispam, Exchange Online, MX/Edge Transport, Mailbox) and connected with an animated flowing-dot line. Gaps ≥5 min turn amber, ≥30 min turn red with the gap labeled.
3. **Summary & verdict** — pulls `From`/`To`/`Subject`/`Date`/`Message-ID`/`Return-Path`, parses `Authentication-Results` for `spf=`/`dkim=`/`dmarc=`/`compauth=`, and renders color-coded chips plus one combined-logic verdict banner: composite-auth-fail/DMARC-fail/SCL≥5 → "likely spoofed or filtered"; all-pass → "authentication signals passed"; anything partial → "verify manually."
4. **Hop-by-hop delivery path** — every `Received` header parsed individually for `from` host/IP, `by` host, protocol, and timestamp; reversed into chronological order as a vertical timeline with the same delay flags.
5. **Spam filter verdict** — decodes `X-Forefront-Antispam-Report` and `X-Microsoft-Antispam` (semicolon-delimited `KEY:VALUE` pairs) against a plain-English lookup table for the fields admins actually reference during triage.
6. **Client authentication & tenant path** — surfaces `X-MS-Exchange-Organization-AuthAs`/`AuthMechanism`/`AuthSource`, `X-Originating-IP`, `X-Sender-IP`, and cross-tenant headers.
7. **Raw header viewer** — collapsible pane with the untouched pasted text.

A light/dark toggle (top right) swaps the entire CSS custom-property palette instantly.

## Usage

1. Open the [live tool](https://dilawarhassanshaikh.github.io/message-header-trace-forensics/).
2. Copy headers from Outlook's **"View source"**, a downloaded `.eml` file, or the **Message header** field in the Exchange admin center / OWA.
3. Paste into the box and click **Analyze headers**.
4. Click **Load sample** to see it populated with a pre-built spoofed-invoice example.

## Notes & limitations

- Everything runs client-side. No header content is transmitted, stored, or logged anywhere.
- The SCL / BCL / compauth-reason decode tables reflect commonly published Microsoft values, not the complete/current published set — cross-check against Microsoft's antispam message headers reference before relying on this for anything customer-facing, since Microsoft updates these periodically.
- This tool only decodes what's already present in the pasted headers — it does not perform live GeoIP, reverse-DNS, or sender-reputation lookups.
- Timestamps and delay calculations depend on each `Received` header having a parseable trailing date; malformed or heavily redacted headers may show gaps as "no timestamp parsed."

## Tech

Single self-contained `index.html` — vanilla HTML/CSS/JavaScript, no build step, no dependencies beyond two Google Fonts (JetBrains Mono, Inter).

## License

MIT
