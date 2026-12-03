# Two-way Acumatica ERP sync: design notes

> From Vectora, a private CRM I lead. File paths refer to its repository. [← Back to profile](../README.md)

**Context.** Vectora's pilot customer runs Acumatica as its ERP. Sales reps live in the CRM;
finance lives in the ERP. Customers created by one side had to appear on the other, without
duplicates and without a slow or offline ERP ever blocking a rep.

**Code:** `crm/integrations/acumatica/` · **Internal reference:** `.pi/feats/acumatica/README.md`

## 1. Decide who owns each record before writing any sync

| Entity | System of record | Direction |
|---|---|---|
| Customers, contacts, stock items | Acumatica | pulled in |
| Leads, deals | Vectora | pushed out on deal events |
| Sales quotes | Acumatica | created from a deal; outcome flows back and closes the deal |

Two-way sync of the *same* field is where integrations rot. Giving every entity exactly one
owner removes most conflict resolution before it is needed. Only one ERP may be enabled per
deployment, enforced on both settings forms.

**Identity** is Acumatica's `NoteID` GUID, not the human-readable customer code. Acumatica has
no create verb (every write is a PUT-upsert where key fields decide create vs update), so
keying on the immutable GUID is what makes writes safe to repeat.

## 2. Webhooks trigger; the nightly sweep is the source of truth

Acumatica push notifications only *wake* a pull. The payload is ignored. Acumatica keeps
failed notifications for two days, so a design that trusted webhooks would silently lose data
after a long weekend outage. The nightly sweep, filtered by `LastModifiedDateTime`, is the
correctness mechanism.

- **High-water mark = run start time**, not end time, so a record edited during a long run is
  swept again rather than lost.
- **One sync at a time.** Manual runs, webhooks and the nightly sweep share one job id, so a
  burst collapses in the queue. A site file lock backs that up, because queue de-duplication
  is best effort.
- **Records that fail are queued by NoteID and retried** on every sweep (a failed record never
  changes in Acumatica, so a date filter would never offer it again), then given up after five
  attempts with a visible sync issue.

**Trade-off:** latency. A webhook-first design would be faster on the happy path. I chose
"eventually correct, provably" over "usually instant".

## 3. Pushing a new customer out: never block the rep, never create a duplicate

Creating a customer in the ERP when a deal reaches a status sounds like one API call. It
turned into the hardest part of the integration.

- **Off the save path.** The deal's `on_update` hook does cheap checks and enqueues a job
  *after commit*. A down ERP produces a "Push Failed" issue, not a failed save. (An earlier
  ERPNext integration ran inside the save; the full-app audit flagged it as a high-severity
  bug, and this design came out of that.)
- **Completeness gate first.** Name, address, primary contact and customer class are checked
  locally. Anything missing means no request at all, plus a note to the deal owner naming what
  to fill in.
- **Duplicate detection, local and remote.** Same VAT number; same or similar name (normalised:
  legal-form tokens like *Pty Ltd* stripped, token-sorted similarity ≥ 0.9); same contact email.
  Any hit means no PUT and a "Possible Duplicate" for a manager to resolve: *link to existing*
  or *create as new*. The confirmation is stored as a hash of what was confirmed, so a later
  rename puts the question back.
- **An in-flight ledger for the ambiguous case.** If a PUT times out, did it create the
  customer? A write-ahead row (on its own DB connection, so a rollback cannot erase it) records
  what was sent and which matching customers already existed. The next attempt reads by name,
  subtracts the ones that existed before, and adopts exactly one survivor, or escalates.
- **No lock held across network calls.** The duplicate checks wait on Acumatica, so the row
  lock is taken only after them, followed by a re-check that nothing changed.

## 4. Quotes: outcomes come back, expiry is ours

Each sweep reads changed quotes and closes the matching deals: *Completed* → Won,
*Canceled/Rejected* → Lost with the reason. Acumatica never expires a quote, so Vectora adds an
**Expired** status (not a close; it leaves the weighted pipeline but can still be won). A deal a
rep touched in the last 14 days is left alone, because that decision belongs to a person.

## 5. Permissions on integration data

Identity fields are permission-level 1: reps can read them; only managers can write them.
Before this, a rep could point their organization at another customer's ERP code. The sync-issue
log fails closed for managers whose view is scoped: they see only rows about customers they can
already see, with candidate names from other teams removed.

## What I'd do differently

- `outbound.py` grew past 1,500 lines. The push pipeline (gate → duplicate checks → ledger →
  PUT) wants to be split into one module per stage.
- The ledger and recovery logic should have been designed up front rather than added after the
  first ambiguous timeout. "What if the write succeeded but the response was lost?" belongs on
  every integration checklist from day one.
