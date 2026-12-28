# AI Proposal Generator

A Make automation that turns a completed discovery form into a drafted client proposal and a drafted cover email — both held for a person's review. Nothing is ever sent automatically.

## The problem it solves

Writing proposals by hand means re-typing the same discovery answers into a template, hours after the conversation, while the prospect is still warm. Slow proposals lose deals; rushed ones drift, get numbers wrong, or promise things nobody agreed to. The drafting is mechanical. The judgment isn't — and the mechanical part is what eats the time.

## What it does

- A prospect completes a discovery form: who they are, the problem in their own words, the outcome they want, their timeline, and the agreed prices.
- The AI drafts the proposal content from those answers — problem stated in the prospect's own language, scope, and deliverables sized to their timeline. Prices are copied only from the form's price fields. The AI never sets, adjusts, or invents a number, a result, or a guarantee.
- A proposal document is created as an unsent draft, with the client in the signer role, ready for a person to check and send.
- The cover email is drafted separately, as its own review artifact, so a weak email can never contaminate a sound proposal — and the whole run stops if a price field comes back blank.

## Evidence it works

Tested end to end on dummy data (final run, November 30, 2026):

- The scenario canvas from the final run: `B3-final-run-canvas.jpg`.
- The drafted proposal as it landed in PandaDoc: `B3-final-run-pandadoc-draft.jpg`.
- The full test record: `B3-test-output.md` — dummy prospect in, PandaDoc draft and Gmail draft out, both unsent, prices carried through exactly ($1,234.56 install / $123.45 monthly), client in the signer role.

## Stack

Make · Typeform · OpenAI · PandaDoc · Gmail

## What a client version looks like

The same system pointed at your discovery form, your proposal template, and your price fields — with your reviewer named as the person who checks every draft before it goes out, and monitoring that flags a failed run or an unreviewed draft instead of letting it sit. The automation drafts; a person owns what the proposal says.

---

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
