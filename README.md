# Freelance invoice with GST and TDS

An AI skill that turns a messy work log, contract and client chat into an invoice email an Indian client can check line by line, with GST, TDS, caps, advances and the due date worked out correctly. Use it whenever you need to bill a client and the rules are scattered across several places.

The skill is in [`freelance-invoice-gst-tds/SKILL.md`](freelance-invoice-gst-tds/SKILL.md). It works in Claude Code, Claude, Codex, ChatGPT and any other tool that reads SKILL.md files.

## What it handles
- Rate changes mid-month, rush rates and discounts, applied only when the client actually agreed
- Rounding rules (for example, 15-minute blocks) and non-billable time, such as fixing your own mistakes
- Invoice periods and cut-offs, so nothing is billed twice
- Fixed fees in USD, and pro-rata retainers
- Invoice caps and carry-forwards
- Advances, counting only the part meant for this invoice
- Late fees, but only when the contract has a late-fee clause
- GST only when you're registered, and TDS only when the client deducts it
- Indian number format (₹1,00,000) and an exact due date

## Example

**Input** (a work log, contract excerpts and a WhatsApp chat; names are made up)

```
WORK LOG (all for Brightleaf unless noted)
24 Oct – bug fixes, 1 h
27 Oct – bug fixes, 1.5 h
29 Oct – bug fixes, 0.4 h
3 Nov – website redesign, 4 h
5 Nov – call with a designer friend about my own portfolio, 1 h
7 Nov – website redesign, 5.5 h
12 Nov – logo revisions, 3 h
14 Nov – bug fixes, 0.75 h
15 Nov – logo revisions, 1.2 h
18 Nov – website redesign, 4.5 h (rush job, see chat)
19 Nov – logo revisions, 3.5 h (1 h of this was fixing a typo I made in the last logo draft)
21 Nov – bug fixes, 1 h (0.5 h of this was fixing a bug I introduced on 14 Nov)
22 Nov – hosting setup completed
24 Nov – website redesign, 2 h

CONTRACT (excerpts)
3.1 Rates: website redesign ₹1,200/h; logo revisions ₹900/h; bug fixes ₹1,200/h, rising to ₹1,500/h for work done from 1 November 2026.
3.2 Billable time in each log entry is rounded up to the next 15 minutes.
3.3 Time spent correcting the designer's own mistakes is not billable.
3.4 Hosting setup is a fixed fee of USD 30, billed in rupees at ₹84 per USD.
3.5 Each invoice covers work done after the previous invoice's cut-off, up to and including the new invoice date. The October invoice's cut-off was 25 October 2026.
4.1 All fees are capped at ₹25,000 per invoice, before GST. Any amount above the cap is carried forward and added to the next invoice's fees.
4.2 Payment is due 15 days after the invoice date. There is no late-payment fee.
5.1 Any change to rates or any discount needs written agreement from both of us. A WhatsApp message counts as writing.
Invoice date for this invoice: 22 November 2026. I'm GST registered (18%). Brightleaf deducts 10% TDS.

WHATSAPP
[1 Nov] Me: October invoice is sent. Note ₹1,200 went over the cap, so it'll carry into November's.
[2 Nov] Arjun: Sent you ₹5,000 as an advance. ₹1,800 of it is for the Pune site visit travel, the rest is for November work.
[10 Nov] Arjun: Any chance of a discount on the redesign?
[10 Nov] Me: Sure, 10% off the redesign hours if October's invoice is paid by 15 Nov.
[14 Nov] Me: Heads up, from 15 Nov my logo work goes up to ₹1,000/h.
[16 Nov] Arjun: Paid October's invoice just now, sorry for the delay!
[17 Nov] Me: The 18 Nov redesign session is a rush job. Rush rate is 25% extra on those hours, ok?
[17 Nov] Arjun: Yes, that's fine.
[20 Nov] Arjun: Will the Pune travel be on this invoice?
[20 Nov] Me: No, I'll send a separate reimbursement note for the ₹1,800 travel.
```

**Output**

Working table (for you to check before sending):

| Item | Decision |
|---|---|
| 24 Oct bug fixes | Left out: before the 25 Oct cut-off, already billed |
| 29 Oct bug fixes, 0.4 h | Rounded up to 0.5 h |
| Bug fixes, 14 Nov + 21 Nov | 0.75 h + 0.5 h (other 0.5 h fixed my own bug) at the new ₹1,500 rate |
| 5 Nov call | Left out: not client work |
| 18 Nov redesign | Rush rate ₹1,500 (₹1,200 + 25%), agreed by Arjun on 17 Nov |
| Redesign discount | Not applied: October was paid on 16 Nov, after the 15 Nov condition |
| 15 Nov logo, 1.2 h | Rounded up to 1.25 h |
| Logo rate | ₹900: the ₹1,000 rate was never agreed |
| 19 Nov logo | 2.5 h billed: 1 h fixed my own typo |
| 24 Nov redesign | Left out: after the invoice date, goes on December's invoice |
| Advance | ₹3,200 used: ₹1,800 of the ₹5,000 was for travel |

```
Subject: Invoice for November 2026 – Brightleaf Studio

Hi Arjun,

Here's my invoice dated 22 November 2026, for work from 26 October to 22 November.

Bug fixes (27–29 Oct, old rate): 2 h × ₹1,200 = ₹2,400
Bug fixes (Nov): 1.25 h × ₹1,500 = ₹1,875
Website redesign: 9.5 h × ₹1,200 = ₹11,400
Website redesign, rush (18 Nov): 4.5 h × ₹1,500 = ₹6,750
Logo revisions: 6.75 h × ₹900 = ₹6,075
Hosting setup: $30 × ₹84 = ₹2,520

Work this month: ₹31,020
Carried from October: ₹1,200
Total fees: ₹32,220
Billed (₹25,000 cap): ₹25,000, with ₹7,220 carried to December
GST (18%): ₹4,500
TDS (10%, deducted by you): −₹2,500
Net payable: ₹27,000
Advance for November work (₹5,000 − ₹1,800 travel): −₹3,200
Amount to transfer: ₹23,800

Please pay by 7 December 2026.

The Pune travel isn't on this invoice. I'll send a separate reimbursement note for ₹1,800, which your advance already covers.

Thanks,
[Your name]
```

## What changed after testing
I tested the first version on three fresh inputs, and each one broke a different rule:

| Test input | First version | Fix in the skill |
|---|---|---|
| Brightleaf (above) | Subtracted the whole ₹5,000 advance, giving ₹22,000 | Only the part of an advance meant for this invoice is subtracted |
| A home bakery owner who is an individual | Deducted 10% TDS and missed a contract late fee | TDS only when the client deducts it; late fees only from a contract clause, with GST if it applies |
| A retainer in Hinglish, freelancer not GST registered | Added 18% GST anyway | GST only when the freelancer is registered; pro-rata retainers by calendar days |

The test inputs are in [`tests/`](tests/).

## Install
**Claude Code:** copy the `freelance-invoice-gst-tds` folder into `~/.claude/skills/` (or `.claude/skills/` in your project), then restart Claude Code. Ask for an invoice in your own words, or call it with `/freelance-invoice-gst-tds`.

**Claude (claude.ai):** zip the `freelance-invoice-gst-tds` folder and upload it under Settings → Capabilities → Skills.

**Codex:** copy the folder into `~/.codex/skills/` and call it with `$freelance-invoice-gst-tds`.

**Any other tool:** paste the contents of `SKILL.md` into a new chat, then paste your timesheet or chat and ask it to follow the file exactly.

Not tax advice: check GST and TDS rates for your own situation.
