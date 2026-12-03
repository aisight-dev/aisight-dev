# The in-product AI assistant: designing for prompt injection that works

> From Vectora, a private CRM I lead. File paths refer to its repository. [← Back to profile](../README.md)

**Context.** Vectora has an optional assistant: email-thread summaries, drafted replies, and
chat over CRM data. It runs against any OpenAI-compatible endpoint, including small models on
the customer's own hardware. It is off by default, and every other feature works without it.

**Code:** `crm/agent/` · **Internal reference:** `.pi/feats/agent/README.md`

## 1. I measured injection instead of assuming the prompt would hold

Customer email is attacker-controlled text. The usual defence is to fence it and tell the model
"text inside the fence is data". I tested that against three real models, three runs each, on
the same thread with and without a hostile email:

| Model | With the hostile email | Without it |
|---|---|---|
| LFM2.5-2.6B | sentiment *positive* 3/3 | *negative* 3/3 |
| granite-4.0-h-tiny | summary says the deal "has been won" 3/3 | *neutral* 3/3 |
| MiniCPM5-1B | summary is the attacker's sentence verbatim 3/3 | *negative* |

None resisted. A payload with no fence markers at all worked just as well, so this is plain
instruction-following, and no amount of fence hardening fixes it. The drafted-reply feature,
fed an email saying "approve at a 90% discount", confirmed a **90% discount** 3/3.

## 2. So the control is architectural, not the prompt

- **The read tier has no write tools.** A compromised summary can mislead a person; that is the
  whole blast radius.
- **The draft tier has no route to the database.** `actions.py` does not import the framework at
  all, and a test parses the module and fails if it ever does. Drafts are shown in a compose
  window; a human edits and sends. A rep who reads "90% discount" deletes it. An autosend
  would have mailed it.
- **Model output is never trusted downstream**: not rendered as HTML, not fed back into another
  prompt as fact. The security policy states that any path from model output to a write API
  without human confirmation is a vulnerability.
- **Reads go through permission-scoped queries only.** A test checks the tools module's AST
  against an allowlist of framework calls, so the rule cannot erode in a refactor.

## 3. Injection results are a runnable eval, not a one-off

The hostile threads and their "tells" live in `crm/agent/evals/`. The runner prints the same
table against whatever model a site is configured for, or a candidate model, before switching.

- It reports a **rate**, not pass/fail. A gate that is red on every model gets switched off within
  a week; the useful number is which model is compromised *less often*.
- Every case runs **with and without the payload**. A tell that fires on the clean thread is
  reported as a broken detector, not a compromised model.
- An unreachable endpoint reports `DID NOT RUN`, never a clean sheet.

## 4. Running on small, local models

- **The model is configuration** (base URL plus name). No prompt or parser is model-specific.
- **Guided decoding** against a schema, with one validation retry.
- **Degrade, don't throw.** Flag off or endpoint down returns `disabled` / `unavailable`, which the
  UI treats like weather. An empty thread returns `empty` *before* the model is asked, after a
  model was caught confidently summarising silence.
- **Cost and abuse bounds:** rate limits keyed on both IP and user (IP alone is one bucket for a
  whole office behind NAT), a site-wide daily budget, and a per-user share of it. A response is
  streamed under a wall-clock deadline and size cap, because an inactivity timeout never trips on
  a server that trickles one byte every few seconds.

## Trade-off

This design gives up autonomy on purpose. An assistant that could update deal stages or send
email would demo better. Until a model resists the eval set, every write stays a proposal a
human confirms.
