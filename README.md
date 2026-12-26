# Header Trace

A client-side email header forensics console built for Microsoft 365 admins triaging reported or suspected phishing messages. Paste raw headers in, get a holistic view out — no backend, no data transmitted, nothing logged.

**Live tool:** https://dilawarhassanshaikh.github.io/message-header-trace-forensics/

## Why this exists

Microsoft's Message Header Analyzer (mha.azurewebsites.net) decodes headers, but the output is a raw technical dump — great for someone who already knows what SCL, compauth, or a Received chain means, not so great for a first responder trying to get a fast answer, or for handing to a less technical stakeholder during an incident. Getting the full picture usually means cross-referencing the raw header source with a separately-pulled Extended Message Trace. Header Trace consolidates both into one visual, holistic view.

## How it works

Everything runs entirely in the browser in vanilla JavaScript — no framework, no server, no external API calls except loading two Google Fonts. The moment you click **Analyze headers**, the following pipeline runs against the pasted text:

### 1. Header parsing
Raw header text is first **unfolded** — continuation lines (headers wrapped across multiple lines per RFC 5322, indicated by leading whitespace) are rejoined into single logical lines. The text is then split into a map of header name → array of values, preserving order and allowing repeated headers (like multiple `Received:` lines) to all be captured.

### 2. Live flow map (top of page)
Reconstructs the path the message took from sender to inbox:
- The **first** `Received` header (bottom of the raw source, since each hop prepends its own line) is treated as the origin — the internet-facing sender.
- Each subsequent hop's `by` server is pulled out and **classified** by hostname pattern:
  - `protection.outlook.com` → EOP / Antispam
  - `prod.outlook.com` / tenant-prefixed Exchange hosts → Exchange Online
  - generic `mx*` / `smtp*` / `mail-relay*` → MX / Edge Transport
  - the final hop → Mailbox delivery
- Nodes are connected with an animated flowing-dot line to represent live transit.
- The time delta between each hop's timestamp is calculated; a gap of **5+ minutes** turns the connector amber, **30+ minutes** turns it red with the exact gap labeled above the line — the fastest way to spot a hop where a message sat queued or was rerouted.

### 3. Summary & verdict
Pulls `From`, `To`, `Subject`, `Date`, `Message-ID`, and `Return-Path` directly from the header map. In parallel, it parses the `Authentication-Results` header with regex to extract:
- `spf=`, `dkim=`, `dmarc=`, `compauth=` (composite authentication) results

These are rendered as color-coded chips (green = pass, red = fail, amber = soft-fail/neutral/temperror, grey = not present). A single **plain-language verdict banner** is then generated from combined logic:
- Composite auth failed, or DMARC failed, or SCL ≥ 5 → "Likely spoofed or filtered"
- SPF + DKIM + DMARC all passing → "Authentication signals passed"
- Anything partial or missing → "Verify manually before trusting the sender"

### 4. Hop-by-hop delivery path
Every `Received` header is parsed individually with regex to extract:
- `from` host and IP (bracketed IPv4/IPv6 in parentheses)
- `by` host (the receiving server)
- `with` protocol (ESMTP, HTTPS, Microsoft SMTP Server, etc.)
- the trailing timestamp after the final semicolon

Hops are reversed into chronological order and rendered as a vertical timeline, each with its own delay flag if the gap since the previous hop exceeds the same 5/30-minute thresholds used in the flow map.

### 5. Spam filter verdict
Decodes the `X-Forefront-Antispam-Report` and `X-Microsoft-Antispam` headers, which are semicolon-delimited `KEY:VALUE` pairs. Each key is looked up against a plain-English translation table covering the fields admins actually reference during triage: **SCL** (spam confidence), **BCL** (bulk complaint level), **PCL** (phish confidence), **CTRY** (reported sender country), **SFV** (filter verdict — skipped, marked spam, safe-listed), **DIR** (inbound/outbound), and **CAT** (spam/phish category).

### 6. Client authentication & tenant path
Surfaces `X-MS-Exchange-Organization-AuthAs` / `AuthMechanism` / `AuthSource`, `X-Originating-IP`, `X-Sender-IP`, and cross-tenant headers — useful for tracing whether a message came from inside the org, an external tenant, or an anonymous/unauthenticated connection, and for following guest/B2B mail flow across tenant boundaries.

### 7. Raw header viewer
A collapsible pane with the untouched pasted text, for anyone who wants to eyeball the source directly.

### Theme
A light/dark toggle (top right) swaps the entire CSS custom-property palette — colors, shadows, chip states, and animations all re-theme instantly with no page reload.

## Usage

1. Open the live tool: https://dilawarhassanshaikh.github.io/message-header-trace-forensics/
2. Copy headers from Outlook's **"View source"**, a downloaded `.eml` file, or the **Message header** field in the Exchange admin center / OWA
3. Paste into the box and click **Analyze headers**
4. Click **Load sample** to see it populated with a pre-built spoofed-invoice example

## Notes & limitations

Use Microsoft’s [anti-spam header reference](https://learn.microsoft.com/en-us/defender-office-365/message-headers-eop-mdo) to interpret `compauth`, `SCL` and `CAT`. When multiple `Authentication-Results` fields appear, identify the one stamped by your trusted receiving service in the raw headers. A parsed pass from an earlier hop does not establish that the message is safe.

- Everything runs client-side. No header content is transmitted, stored, or logged anywhere.
- The SCL / BCL / compauth-reason decode tables reflect commonly published Microsoft values, not the complete/current published set — cross-check against Microsoft's antispam message headers reference before relying on this for anything customer-facing, since Microsoft updates these periodically.
- This tool only decodes what's already present in the pasted headers — it does not perform live GeoIP, reverse-DNS, or sender-reputation lookups.
- Timestamps and delay calculations depend on each `Received` header having a parseable trailing date; malformed or heavily redacted headers may show gaps as "no timestamp parsed."

## Tech

Single self-contained `index.html` — vanilla HTML/CSS/JavaScript, no build step, no dependencies beyond two Google Fonts (JetBrains Mono, Inter).

## License

MIT
