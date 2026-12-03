# Field mode (offline): design notes

> From Vectora, a private CRM I lead. File paths refer to its repository. [← Back to profile](../README.md)

**Context.** The pilot customer's reps drive to mines and industrial sites with no reception.
They need their week, their customers and their tasks there, and they need to log what
happened before they forget it.

**Code:** `frontend/src/offline/`, `crm/api/offline.py` · **Internal reference:** `.pi/feats/offline/README.md`

## 1. Scope: a field app, not the whole CRM offline

The biggest decision was what *not* to build. Field mode has three tabs (My week, Customers,
Tasks) plus capture actions. Dashboards, reports, deal editing, email and the assistant stay
online only. Offline-first for a whole CRM means conflict resolution on every field of every
doctype. Offline for six well-defined actions is something one can make correct.

## 2. The shell: getting a server-rendered app to cold-start offline

Frappe renders `/crm` from a template with the session's CSRF token inlined, so that page can
never be precached (doing so took production down once). Instead, a separate `shell.html` with
no session data is precached; a service worker serves `/crm` network-first and falls back to the
shell after a failure or 6 s. The shell restores the last boot data from storage, **minus the
CSRF token**, which is never stored at rest.

A phone drops session cookies when the app is closed, so a separate, non-authenticating cookie
says *whose saved copy to show* until the server can be asked. The first successful handshake
settles it; if the session belongs to someone else, the device's stores are emptied.

## 3. Connectivity: don't trust `navigator.onLine`

One bar of signal at a mine gate reports "online" while every request hangs. So
`navigator.onLine` is trusted to say *offline*, never *online*. Only a probe (a handshake that also
returns a fresh CSRF token and the server clock) changes the state. One dropped request on a
laptop waking from sleep must not bounce a user into field mode.

## 4. The pack: a permission-scoped snapshot, not a diff

The server builds a snapshot of the rep's data with the **same `get_list` permission scoping**
as the app, so offline is not a second access path. It carries only contacts at the rep's
customers, not every contact they could read: what is not on the phone cannot be lost with it.

**Trade-off: snapshot vs. incremental sync.** A cursor-based diff is cheaper on the wire but has
to get deletions and reassignments exactly right, and getting that wrong shows a rep a customer
they no longer own. I chose a full snapshot with per-section hashes: unchanged sections are skipped,
so one new note costs the notes list, not every customer again.

## 5. The outbox: exactly-once writes over an unreliable line

Every field write goes through the outbox, **online too**, so the code path used at a mine is
the one exercised every day.

- **Idempotency.** Each entry gets an id on the device. The server stores a receipt with that id
  in the same transaction as the work, so a retry is answered `duplicate` and never applied twice.
- **Refusal vs. failure.** Only Frappe's own error (status *and* exception type) counts as a
  refusal. A bare 403 is a captive portal or proxy: stop, keep the order, probe.
- **Order, with one escape hatch.** An entry that keeps failing while the server is clearly up is
  set aside after a backoff schedule, so one bad entry cannot block a day's work.
- **"Send again" is always safe; typing it in again is not.** The UI says so, because a slow
  request may already have been applied.

## 6. Trusting the device's clock, knowingly

An activity captured offline carries the device's time, which the server cannot verify. That
time buys one thing: a grace window (24 h by default, configurable) past the "no back-dating"
rule. Everything that arrives late is flagged, with the delay shown to managers, so visibility
is the control rather than refusal. The residual risk (a client could claim an earlier capture
within the grace) is documented and was accepted as a product decision.

## 7. Planning offline only adds

The weekly planner saves under an optimistic lock. A phone offline for two days cannot honour
that, and losing a week to a conflict is the wrong price for adding one visit. So offline
planning re-reads the week server-side and appends; edits and moves stay online.

## What is still open

Real-device iPhone QA. WebKit was exercised in Playwright's device emulation, not on hardware,
and iOS evicts storage for sites not installed to the home screen (the app prompts for it).
