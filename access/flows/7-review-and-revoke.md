# READI Access — Flow 7: Review and revoke

*What the person can always see and stop.*

**Goal:** at any time, the person can see which agents can do what, where, until when, and what each did. One tap ends any of it, and the resource stops honoring it within minutes, not hours.

## What the person's dashboard MUST show

For each agent (by name, logo and `client_id` hostname, with its operator, and its host and platform when verified, per RA-6.7):
- **Active approvals:** each `authorization_details` entry in plain words, the resource, when it was granted and when it expires.
- **Pending requests:** flow 4 asks waiting for an answer.
- **Activity:** receipts from flow 6 and a log of calls, with time, resource and action.
- **Controls:** "Revoke this approval", "Revoke everything for this agent", and "Revoke everything at this site".

## Steps

**1. The person taps Revoke.** The Access server marks the grant revoked and revokes its tokens (RFC 7009).

**2. The Access server tells resources at once,** using a Shared Signals stream with a CAEP `session-revoked` event, so resources don't have to wait for tokens to expire.

**3. The agent learns on its next call** (401 with `error="invalid_token"`) and reports to the person that the approval was withdrawn.

## Requirements

| ID | Requirement | Source |
|---|---|---|
| RA-7.1 | The Access server MUST offer a revocation endpoint. Agents MUST revoke refresh tokens they no longer need. | RFC 7009 §2 |
| RA-7.2 | The dashboard MUST list every active grant per agent with plain-language details, expiry and activity, and MUST offer per-grant, per-agent and per-site revocation. | READI profile; OpenID Grant Management for OAuth 2.0 (Implementer's Draft 2) informs the grant model |
| RA-7.3 | Revocation MUST take effect at the Access server immediately. Resources MUST stop honoring revoked grants within 5 minutes, either through a Shared Signals / CAEP stream (SHOULD) or by token lifetime (access tokens ≤ 10 minutes per RA-3.8). | OpenID SSF 1.0 and CAEP 1.0 (Final Specifications, approved Sept 2, 2025); READI profile |
| RA-7.4 | Receipts and the activity log MUST be kept for the person for at least 12 months and be exportable. | READI profile |
| RA-7.5 | An agent MUST tell the person when an approval it relied on was revoked or expired, rather than retrying another way. | READI profile |
| RA-7.6 (proposed) | When the person blocks an agent, the AS MUST say exactly what the block covers. For a hosted integration shared by several platforms (spec §10), a block SHOULD cover only the verified platform client the request came through, identified from the platform-facing grant bound to the request (RA-5.11). Until the AS can verify that client, it MUST label the block as covering every assistant that uses the hosted integration. A blocked request MUST NOT end silently: the AS MUST tell the person the agent is blocked and since when, and offer to unblock and review this request or keep the block. A block MUST stop new grants at once. Access tokens already issued MAY run until they expire if they last at most 5 minutes; longer-lived grants MUST be revoked. Separately, the person MUST be able to disconnect one platform client from the hosted integration in one step. | READI profile |
