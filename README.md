# B3 — AI Proposal Generator (Make)

## What this does

When a prospect finishes a discovery form, this scenario drafts a proposal in PandaDoc and the short email that goes with it as a Gmail draft. Both wait for a person to review them. Nothing is ever sent automatically.

## How it works

1. **Typeform: Watch Responses (instant).** A completed discovery-form submission starts the run.
2. **Typeform: List Responses.** Fetches that completed response, giving every answer a field ID.
3. **OpenAI: Create a Chat Completion (sales assistant), model `gpt-6.2-sol`, JSON output.** Turns the answers into proposal content: `title`, `problem` (in the prospect's own words), `scope`, four `deliverables` (each a milestone and a timeline sized to the prospect's stated timeline), and `priceLines`. The prompt forbids invented numbers, results, testimonials or guarantees. Prices are copied only from the form's price fields.
4. **JSON: Parse JSON.** Turns the completion into mappable fields.
5. **OpenAI: Create a Chat Completion (writing assistant), max 300 tokens, JSON output.** Drafts the cover email (`subject`, `body`): under 120 words, no prices, no hype.
6. **JSON: Parse JSON.**
7. **PandaDoc: Create a Document from a template, `send = false`.** Fills the template tokens (client, proposal, milestones, prices, sender). The prices come straight from the form's price fields through the `Price.Install` and `Price.Monthly` tokens — the AI never sets or touches a price. The client is added once, in the Client role, as the **signer**. The drafted email is also stored on the document as metadata (`draft_email_subject`, `draft_email_body`), so the reviewer has it beside the proposal.
8. **Gmail: Create a Draft.** To = the client email; Subject and Body from module 6, plus a reviewer note linking to the PandaDoc draft, labeled "remove before sending" (the link is PandaDoc's internal app link, which a client cannot open). The Gmail draft is a **review artifact**: the reviewer checks the proposal in PandaDoc and sends it through PandaDoc's own Send. Nothing in this scenario sends anything, ever.

Two completions, not one: the proposal content and the email can each be checked on their own, and a bad email never contaminates the proposal.

## What it takes to run

**Accounts / connections the owner must authorize in Make**
- **Typeform** connection (modules 1 and 2), and create the instant webhook on module 1.
- **OpenAI** connection (modules 3 and 5).
- **PandaDoc** connection (module 7).
- **Gmail** connection (module 8, creates the review draft).

**Placeholders to fill**

| Placeholder | Where | What goes there |
|---|---|---|
| `FORM_ID_PLACEHOLDER` | Module 2, Form ID | Your discovery form |
| `FIELD_ID_FIRST_NAME`, `FIELD_ID_LAST_NAME`, `FIELD_ID_EMAIL`, `FIELD_ID_COMPANY`, `FIELD_ID_BUSINESS_DESCRIPTION`, `FIELD_ID_PROBLEM`, `FIELD_ID_DESIRED_OUTCOME`, `FIELD_ID_TIMELINE`, `FIELD_ID_INSTALL_PRICE`, `FIELD_ID_MONTHLY_PRICE` | Modules 3, 5, 7 | The matching Typeform field. Re-map each one by clicking it in Make's mapping panel after module 2 has run once. Real Typeform IDs contain hyphens, so a plain find-and-replace in the JSON won't map them. |
| `PANDADOC_TEMPLATE_ID_PLACEHOLDER` | Module 7, Template | Your PandaDoc proposal template |
| `SENDER_FIRST_NAME_PLACEHOLDER`, `SENDER_LAST_NAME_PLACEHOLDER`, `SENDER_COMPANY_PLACEHOLDER`, `SENDER_EMAIL_PLACEHOLDER` | Module 7 tokens; first name also in module 5's prompt | The sender |

**Discovery form fields (10):** first name, last name, email, company, business description, problem, desired outcome, rough timeline, install price, monthly price. The two price fields are filled in by the seller before the form is finalized. The AI never sets a price.

**PandaDoc template tokens:** `Client.FirstName`, `Client.LastName`, `Client.Email`, `Client.Company`, `Proposal.Title`, `Proposal.Problem`, `Proposal.Scope`, `Milestone1`–`Milestone4`, `Timeline1`–`Timeline4`, `Price.Install`, `Price.Monthly`, `Sender.FirstName`, `Sender.LastName`, `Sender.Company`, `Sender.Email`. It also needs a recipient role named **Client**, set as a signer role (a CC recipient cannot sign), and a signature field on the acceptance line. Note: new PandaDoc accounts no longer get pricing tables — they get Quote builder instead. This build does not use either; prices travel as plain tokens, which works on any account.

## Status — final, tested end to end (2026-11-30)

The full 8-module chain has run live against the owner's PandaDoc
trial and the owner's B3 Proposal Template: dummy prospect in,
PandaDoc draft and Gmail draft out, both unsent, prices exact
($1234.56 / $123.45), client in the signer role. Full record in
`B3-test-output.md`.

The blueprint in this package is the final build: copied from the
live scenario with every module's mapping hash-checked against it,
then sanitized — the real template ID replaced with
`PANDADOC_TEMPLATE_ID_PLACEHOLDER`, no connection or document IDs,
no keys or webhooks, and the only email address anywhere is the
dummy sender.placeholder@example.com (the live scenario uses that
dummy because the literal placeholder text failed Make's email
validation; replace it with the real sender before any live use).
This package is publish-ready.

## What a production version adds

- **Error handling:** a Break/Resume handler on both OpenAI modules (retry on rate limits and timeouts), and a filter after each Parse JSON that stops the run if `title`, `scope` or either price is empty. A route that stops when the form's price fields are blank, so no draft ever goes out without a price.
- **Monitoring:** a notification on every failed run and every created draft (Slack or email to the owner), plus a weekly check that every draft was reviewed and either sent or closed.
- **A named person responsible for the result:** one owner who reviews every draft before it goes out, checks it against the discovery call, and answers for what the proposal says. The automation drafts. That person owns the outcome.
- Scenario left **inactive** until all three connections and placeholders are filled and one live test form passes.

## Credit

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
