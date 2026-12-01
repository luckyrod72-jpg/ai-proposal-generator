# B3 test record — final wired run (single run, dummy data only)

Run: B3 TEST HARNESS in Make, 2026-11-30 evening PT (Make log
2026-12-01 02:01). **All 8 modules succeeded:** dummy form input →
proposal content → parse → cover email → parse → PandaDoc draft →
Gmail draft. This record is written entirely from this one run; it
replaces the earlier partial-run record. Input:
`B3-test-input-dummy.json` (fictional prospect; the problem text
contains embedded quote marks on purpose, to prove the prompt
survives them). Raw module output: `module4.json`, `module6.json`.
Screenshots: `B3-final-run-canvas.jpg` (all 8 modules green),
`B3-final-run-pandadoc-draft.jpg` (the draft open in PandaDoc).

## Module 4: parsed proposal content

- **title:** Quote Request and Follow-Up Automation for Juniper Ridge Mobile Detailing
- **problem:** Quote requests come in by text, Facebook, and voicemail and I lose track of them. Half the people I quote never hear back from me because I'm out on a "real" job.
- **scope:** Set up one place to track quote requests from text, Facebook, and voicemail. Build a workflow to support same-day replies and follow up on open quotes until the customer books or says no.
- **deliverables:**
  1. Map how requests come in, how quotes are sent, and when follow-up should stop. (Early week 1)
  2. Set up a shared tracker for requests from text, Facebook, and voicemail. (Late week 1)
  3. Configure same-day reply reminders and follow-up messages that stop when a customer books or declines. (Week 2)
  4. Test each intake channel and walk Tessa through how to manage requests and update quote statuses. (Week 3)
- **priceLines:** Installation 1234.56 · Monthly 123.45 (exact match to input)

## Module 6: parsed cover email

**Subject:** Proposal: Quote Request and Follow-Up Automation

> Hi Tessa,
>
> I'm sending over a proposal for Juniper Ridge Mobile Detailing. It outlines how to keep quote requests from text, Facebook, and voicemail in one place and automate follow-ups after you send a quote, even when you're out on a job.
>
> Let me know if you'd like to walk through it together.
>
> Thanks,
> SENDER_FIRST_NAME_PLACEHOLDER

## Module 7: PandaDoc draft — checked in PandaDoc

- Status **DRAFT**, not sent; send = false.
- Client role is **Signer**: Tessa Quillfeather, tessa@example.com.
  Every token filled, including the signature field sitting on the
  "Accepted by Tessa Quillfeather, Juniper Ridge Mobile Detailing:"
  line.
- Prices show **$1234.56** (Install, one-time) and **$123.45**
  (Managed, monthly) — exact match to the input.
- Sender fields still show their placeholders — the owner's to fill.

## Module 8: Gmail draft — created, not sent

Make returned a Gmail draft ID, so the draft exists. To = the client
email from the form; Subject and Body from module 6, the body sent as
HTML with its line breaks kept. A reviewer note under the body links
to the PandaDoc draft and is labeled "remove before sending": the
link is PandaDoc's internal app link, which a client cannot open.
**The Gmail draft is a review artifact. The proposal itself is sent
through PandaDoc's own Send after review.**

## Build notes from the final wiring

- **Signature placement:** the template's signature field originally
  sat on top of the install price. It was moved onto its own
  "Accepted by [name], [company]:" line, so it travels with the text
  when content runs longer.
- **Duplicate recipient removed:** module 7 was adding the client a
  second time as a CC recipient on top of the Client signer role.
  Removed in both scenarios; the client is signer only (a CC
  recipient cannot sign).
- **Stray character:** the first wired test email ended with a stray
  "<" where Make's editor had eaten a closing tag. Fixed in the live
  scenario before the blueprint was copied; the test harness copy
  still carries it — cosmetic, harness only.
- **Cleanup:** test runs left a few extra dummy Juniper Ridge drafts
  in PandaDoc and Gmail. This record uses only the final run's
  drafts; the extras are the owner's to delete whenever.
