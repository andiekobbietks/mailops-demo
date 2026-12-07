# mailops — public demo

**Live demo:** https://andiekobbietks.github.io/mailops-demo/

Move your domain and mail without betting the business on one provider.

This repository is the **public demo shell** for mailops: a static landing
page with a simulated QR-pairing ceremony. It intentionally reveals only
the marketing surface — no server code, no credentials, no internal
documentation, and no real endpoints. Everything it shows is safe to try
on a phone in thirty seconds; nothing here can change anyone's DNS.

## Try it

Open the live demo above (or serve this folder locally:
`python3 -m http.server 8765`), click **Launch demo**, and scan the QR
with your phone camera — or just press **Simulate phone approval** on
the same device. You'll see the full loop: pairing code minted → QR
shown → approval → paired → sandboxed rehearsal transcript.

## How the demo works

1. **Launch** — the page mints a one-time pairing code (in this public
   static mode it is generated locally in your browser and labelled
   SIMULATED; with a real backend it is minted by the pairing broker).
2. **Scan** — the QR encodes the approval link. On a phone that's a
   passkey/biometric tap; here it's a simulation button.
3. **Approve** — codes live five minutes and work once. Expired or
   replayed codes are refused.
4. **Rehearse** — the transcript plays the cutover sequence
   (prestage → flip → verify → rollback) against a throwaway sandbox
   zone. In the full product this runs against your real records with
   dry-run-first safeguards; here it is a labelled simulation.

## Who this is for (personas, ranked)

| Rank | Persona | What the demo shows them |
|---|---|---|
| 1 | Maintainer / operator | The full ceremony plus rehearsal discipline: nothing live without a dry run first |
| 2 | Assisted SME owner | "My email survives my provider" in plain language, with a phone approval they can do themselves |
| 3 | Agency / IT operator | The same procedure, repeatable per client, with revocable scoped credentials |
| 4 | Self-serve SME operator | Guided steps, dry-run diffs, and a rollback explained before it is needed |
| 5 | Phone-first approver | Scan → see host/scope/expiry → passkey tap → done (a role, across ranks 2–4) |
| 6 | Procurement evaluator | Evidence habits: rehearsed changes, approval gates, release history |
| 7 | Developer / integrator | A clean protocol surface: mint → QR → connect → status, identical in the real backend |

Not yet: enterprise IT administration (SSO/SCIM-style identity is a
future hosted-gateway layer, not part of this demo).

## How this grows

- **Stage 1 (this shell):** static simulated pairing — public, zero
  backend, zero credentials. *You are here.*
- **Stage 2 (sandbox zone):** the same ceremony driving a real but
  throwaway DNS zone — live prestage/flip/verify/rollback you can watch
  propagate, reset to baseline afterwards.
- **Stage 3 (hosted broker):** the pairing backend deployed as a public
  service, so remote sign-off works from any network without running
  anything locally.
- **Stage 4 (agent rehearsals):** teams' agents rehearse the run in the
  sandbox through a browser session, record a successful runthrough,
  and replay that exact procedure against the real domain — behind the
  same human approvals.

## Guardrails

- Simulated mode is labelled on the page itself; it never pretends to
  touch real infrastructure.
- No credentials are accepted, stored, or transmitted by this shell.
- Production safeguards (dry-run defaults, typed confirmations, scoped
  expiring tokens, one-command revoke) live in the full product and are
  deliberately not exposed here beyond describing them.

## License note

QR rendering uses vendored `uqr` (MIT — see `UQR-LICENSE.txt`).
