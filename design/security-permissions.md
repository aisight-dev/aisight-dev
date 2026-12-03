# Permissions and security hardening: design notes

> From Vectora, a private CRM I lead. File paths refer to its repository. [← Back to profile](../README.md)

**Context.** A CRM's worst bug is quiet: one rep reading another team's pipeline, with nothing
in the UI looking wrong. Vectora adds a sales hierarchy (managers see their subtree, reps see
their own) on top of Frappe, a framework whose generic APIs were not designed with that
boundary in mind.

**Code:** `crm/permissions/`, `crm/api/access.py` · **Audit record:** `docs/2026-09-10-full-app-audit.md`

## 1. Separate the real boundary from the chrome

Two settings screens look alike and are not:

- **Data access** (`get_data_access` / `set_data_access`) changes what the database returns.
  Administrator only.
- **Visibility** (`get_visibility` / `set_visibility`) decides which menu items a role is shown.
  It is safe to let managers configure it only because every consumer combines it with the
  role check it already had (`canSee(key) && isAdmin()`), so configuration can only ever
  *hide*, never reveal. A test asserts that against a real endpoint.

There is deliberately no row for System Manager, so an administrator cannot configure
themselves out of the screen that would undo it.

## 2. List scoping and single-record access must agree

Frappe checks lists with `permission_query_conditions` and single records with
`has_permission`, on different code paths. Change one without the other and you get a record
hidden from the list but openable by URL. Every permission change is reviewed against both.

## 3. Closing framework-level bypasses

Scoping Lead and Deal was not enough. The audits found ways around it through Frappe itself,
each now closed with a narrow guard and a long docstring explaining exactly why:

- **Borrowed parent.** `get_list("CRM Deal", parent="System Settings")` took permissions from a
  Single doctype, which adds none, and listed every deal to every user. Fixed by refusing a
  list whose named parent has no table for that doctype, including case-variant spellings that
  slipped past hooks keyed on exact names.
- **`_action: "discard"`.** Frappe did not reserve `_action`, so a request could set it and skip
  every `validate` hook in the app. It is now dropped before it reaches the document.
- **Ownership via ToDo** (audit's one critical finding). Inserting a ToDo assigned the lead or
  deal to whoever was named, with no check that the inserter could write the record. Now gated.
- **Notes, tasks, call logs** hung off deals with upstream's open grants. They now defer to the
  parent deal's scoping.

## 4. Smaller things that matter

- **Constant-time webhook auth** (`hmac.compare_digest`) on byte strings. The str version
  raises on non-ASCII input, which would let any guest crash the handler. There's a test for it.
- **One answer for "missing" and "not yours."** Endpoints that look records up raise the same
  error for both, so the error text cannot be used to probe for other reps' records.
- **Full-tree Semgrep scan.** The PR gate only scans the diff, so findings older than a branch
  stay invisible. Three P0s sat undetected that way (an unauthenticated Twilio webhook among
  them). A scheduled full scan is now green, and every suppression carries its reason inline.

## 5. Process: making permissions reviewable at agent speed

At ~20 commits a day, a human cannot catch every scoping regression by eye. So:

- A **`permissions-reviewer` agent** with the invariants written down (both boundaries, both
  code paths, the manager-with-no-team edge case, every new whitelisted endpoint) runs on any
  diff touching these paths.
- **Periodic multi-pass audits** across eight areas, each finding verified against the code
  and the pinned Frappe source, ranked, and fixed in order. The September audit found 74
  issues (1 critical, 15 high).

## Trade-offs

- **Monkey-patching the framework** (`engine_guard`, `document_guard`) is something I would
  normally refuse. Here the alternative was leaving a known bypass open until upstream fixed it.
  Each patch only *narrows* behaviour, is marked for removal once Frappe reserves the keyword,
  and is applied on both requests and background jobs.
- **Security vs. usability for managers with no team.** Fresh installs default them to their
  own records only, the safe choice. Some companies need them to see more, so it is an
  administrator setting, and tests pin the behaviour for each value instead of leaving it to
  the default.
