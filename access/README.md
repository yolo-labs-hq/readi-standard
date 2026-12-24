# READI Access — Draft 2026.12-pre

*A profile for how AI agents sign in, get a person's approval, and act on their behalf. It is part of the READI readiness standard (https://readi.page), sponsored by The Radar Network. The text is licensed CC BY 4.0. Status: working draft, not for implementation. Revised November 27, 2026: chat platforms and hosted agents (§10), device authorization (flow 3), platform and agent-host identities, one link for the person on a split identity provider and authorization server (§8.1), typed read-only approvals (flow 3), published booking and read types (`/access/types`), and a post-consent return for agents that can’t receive a redirect (§11). Revised November 28, 2026, after the first implementation and the first client tests: per-item approval, authenticated back channels and two metadata members (§8.1), refusing unenforced fields, a narrower booking type, settled names for RA-3.13, binding hosted flows to the account that started them (RA-5.11), scoped blocks for shared hosted agents (RA-7.6), READI’s first client evidence from Claude and ChatGPT, and accepting RS256-signed and off-origin-logo CIMD clients (§10.2). Later on November 28: one interaction deadline for agent and AS (§8.1), legacy scope equivalents for typed reads (RA-3.12), and when a block takes effect (RA-7.6). Revised November 28, 2026, evening, after a ChatGPT booking failed on an unsupported optional field: supported members per type and refusals that name the member (RA-3.14, RA-3.15), and unverified names always labelled (RA-2.9). Later that evening: telling a chat client an approval has finished without the person having to say a set word (RA-4.9). Revised November 29, 2026: one deadline field when a hosted integration gives its own link first (§8.1), and refusing dynamic registrations that imitate a well-known platform name (RA-2.9, optional). Later on November 29, after a ChatGPT test: the tool that creates the link doesn't wait (RA-4.9). Also: READI's first booking made end to end through a chat platform (§10.2), and a refused request doesn't spend a single-use approval (RA-6.8). Revised December 9, 2026, after a hosting provider's review: the approver must be the person whose platform grant started the request (RA-5.12), binding to that grant when the platform account isn't visible (RA-5.11), using a standing approval through refresh (RA-9.11), commit actions beyond bookings and payments (RA-3.16), members bound by commitment instead of value (RA-3.17), self-hosted access (§10.1), and preconditions (RA-6.10). Later on December 9, after the first implementation of RA-5.12: one `role` member for commitments and preconditions (RA-3.18), commitments that never repeat and are used once (RA-3.17), a failed precondition needs a new approval (RA-6.10), bounded approvals named in flow 6 (RA-6.1, RA-6.2), and checking the platform-facing grant is still live (RA-5.13). Revised December 11, 2026: continuing a person-present interaction on another device, such as with a QR code, using the same AS link (RA-3.19). Later on December 11: approval screens shown from any type's own labels and material fields (RA-3.20, RA-6.1). Revised December 19, 2026, after an implementation test: the page that offered another device shows that the interaction continued there (RA-3.19). Revised December 20, 2026, after a two-device test: that page may also show when the link was opened there and when the interaction finished, never the outcome (RA-3.19). Later that day: an opening acknowledgement is bound to its offer and a separate session and counts once per page, and a scripted action never counts (RA-3.19). Also: RA-6.10 now requires a nonrepeating revision when intervening changes invalidate approval. Revised December 21, 2026: the RA-3.19 opening notice needs no user gesture once the receiving page is visible; what counts as notifying the person after a bounded use (RA-9.4); the notification that leads to an approval prompt carries no request details or code (RA-4.4); continuing on the offering device may cancel the continuation on the other device (RA-3.19, proposed); optional pairwise subjects with a trusted binding for exchanged assertions (RA-8.19, proposed); the QR code may carry an AS-generated, single-use reference to the page that offered it (RA-3.19, proposed). Revised December 22, 2026: a commit deadline is enforced at commitment, and a known late commit is reported as an incident with a failed receipt that indicates in machine-readable form that the action committed late (RA-6.8). A refusal names at least one failed precondition (RA-6.10). Later on December 22: a profile may limit an approval to one admitted execution attempt while preserving recovery of the recorded outcome (RA-6.10), and a late commit prevents further execution under a single-use approval (RA-6.8). Revised December 24, 2026: the offering page may omit the finished notice if it never implies a decision is still pending, and the receiving page may let the person explicitly return to the offering page before a decision, with at most one return notice (RA-3.19, proposed). Requirements marked “proposed” are new in this revision and open for comment.*

## 1. Purpose

READI Access defines how an AI agent finds where to sign in at a website, identifies itself, gets a person's approval for specific actions, and then acts within exactly that approval, with a record the person can review and revoke.

It **invents no new protocol**. It selects existing open standards, pins the options an agent and a site must use, and adds plain-language requirements and tests. It is to agent access what FAPI is to OAuth for banking: a profile, not a replacement.

## 2. Roles

| Role | Meaning |
|---|---|
| **Person** | The human the agent acts for. Only they can grant or revoke approval. |
| **Agent** | Software acting for the person (an assistant, a coding agent, a booking bot). |
| **Agent operator** | The company or individual that runs the agent and publishes its identity. |
| **Resource** | The website or API the agent wants to use (for example, a business's booking endpoint). |
| **Platform** | The product through which the person invokes the agent, for example a chat app. It may only provide the interface. |
| **Agent host** | The service that runs the agent and holds its credentials and keys, for example a hosted integration behind a chat app. |
| **READI Access server** | The authorization server that signs the person in, records approvals and issues tokens. It may be run by the resource or by a broker. It MAY be split into an identity provider and an authorization server (§8). |
| **Upstream provider** | An identity or data provider behind a broker, for example Google. Agents never receive its tokens. |
| **Standing approval** | An approval the person gives once that covers repeated requests from one agent to one resource within exact limits until it expires (§9). |

One organization may fill several roles, for example operator, agent host and platform. Naming a platform or host does not make it a delegating actor: only a verified delegation appears in the token's `act` chain (RA-5.10).

## 3. Standards this profile builds on

| Standard | Used for | Status (checked Nov 24, 2026) |
|---|---|---|
| OAuth 2.1 (draft-ietf-oauth-v2-1) | Core sign-in and token rules, PKCE required | IETF OAuth WG draft -17 (Oct 31, 2026); not yet an RFC |
| RFC 9728, Protected Resource Metadata | Flow 1: finding the sign-in server from a 401 | RFC (published) |
| RFC 8414, Authorization Server Metadata | Flow 1: reading the sign-in server's capabilities | RFC (published) |
| OAuth Client ID Metadata Document (draft-ietf-oauth-client-id-metadata-document) | Flow 2: an agent identified by a URL, with no pre-registration | IETF OAuth WG draft -03, with an IESG review record |
| RFC 9421, HTTP Message Signatures; Web Bot Auth (draft-ietf-webbotauth-httpsig-protocol) | Flow 2 (optional): signed agent requests | RFC 9421 published; Web Bot Auth IETF WG draft -01 (Oct 29, 2026) |
| RFC 9396, Rich Authorization Requests | Flows 3 and 6: exact, readable approvals | RFC (published) |
| RFC 9126, Pushed Authorization Requests | Flow 3: request details sent straight to the server, not through the browser | RFC (published) |
| RFC 8628, Device Authorization Grant | Flow 3 (optional): approval by a present person when the client can't receive a redirect | RFC (published) |
| RFC 9207, Authorization Server Issuer Identification | Flow 1 and §10: checking which server answered | RFC (published) |
| RFC 8707, Resource Indicators | Flows 3 and 5: tokens bound to one site | RFC (published) |
| OpenID CIBA Core 1.0 | Flow 4: approval on the person's phone while the agent waits | OpenID Final Specification |
| RFC 9449, DPoP | Flow 5: tokens usable only by the agent that obtained them | RFC (published) |
| RFC 8693, Token Exchange (`act` claim) | Flow 5: the token names the agent acting for the person | RFC (published) |
| Identity Assertion JWT Authorization Grant (draft-ietf-oauth-identity-assertion-authz-grant) | §8: linking a separate identity provider and authorization server | IETF OAuth WG draft -06; not yet an RFC |
| On-Behalf-Of User Authorization for AI Agents (draft-oauth-ai-agents-on-behalf-of-user) | Flow 5 (watch): agent-specific delegation | Individual draft; not adopted. Informative only |
| AAuth (draft-hardt-aauth-protocol) | Alternative design to track | Individual draft. Informative only |
| RFC 7009, Token Revocation | Flow 7: revoke | RFC (published) |
| RFC 7662, Token Introspection | §11 (experimental bearer class only) | RFC (published) |
| MCP authorization, revision 2026-07-28 | §10: the platform-facing MCP endpoint of a hosted integration | Model Context Protocol specification (industry). Cites OAuth 2.1 draft-13 and CIMD draft-00 |

**Rule:** a normative requirement may rest only on a published RFC, an OpenID Final Specification, or a working-group draft that's explicitly marked as such. Individual drafts are informative. The one exception is the MCP authorization specification, which READI cites only for MCP-facing endpoints (§10) and tests against the pinned revision as written.

**Pinned versions:** OAuth 2.1 draft-17, CIMD draft-03, ID-JAG draft-06 and MCP authorization 2026-07-28. Where MCP cites an older draft than READI pins, the MCP-facing endpoint follows MCP and the READI-protected resource follows READI.

## 4. The seven flows

1. **Discover:** find the sign-in server from a 401 response or a well-known address.
2. **Introduce:** the agent presents a URL identity (Client ID Metadata Document), optionally with signed requests.
3. **Ask (person present):** authorization code with PKCE, an exact approval request (RAR), bound to one resource. Optionally, device authorization (RFC 8628) when the person is present but the client can't receive a redirect.
4. **Ask later (person away):** a CIBA request approved on the person's own device.
5. **Act:** short-lived, sender-constrained (DPoP), resource-bound tokens naming agent and person.
6. **Pay or book:** a fresh, exact approval for each transaction, and for every other commit action a type or resource declares (RA-3.16), and a signed receipt. Under §9 bounded mode, a standing approval may cover a payment or booking within its caps; every such use still produces a signed receipt.
7. **Review and revoke:** what the person can see and stop at any time. Lists every standing approval (§9) with one-step revoke.

Each flow has its own agent-readable page at `/access/flows/<n>-<name>.md` with exact HTTP requests and responses. The `authorization_details` types READI defines are at `/access/types/<name>` (Markdown, or JSON with `Accept: application/json`).

## 5. Mapping to READI levels

| READI level | READI Access requirement |
|---|---|
| R3 Usable | None. A contact path suffices. |
| R4 Actionable | Flows 1–3 and 5 for at least one documented action, and flow 7 revocation. Flow 6 for any commit action the resource offers (RA-3.16). Standing approvals allowed in strict mode only. |
| R5 Transactable | R4 plus flow 6 for every payment or booking, and flow 4 where the person may be away. Bounded mode allowed if RA-9.4 and RA-9.9 are met. |

Levels are assessed on the READI-protected resource. In a hosted integration (§10), the platform-facing endpoint is a separate resource and doesn't count toward R4 or R5 by itself.

## 6. Conformance language

The key words MUST, SHOULD and MAY are used as in RFC 2119 and RFC 8174 when in capitals. Each requirement carries an identifier (for example `RA-1.2`), the flow it belongs to, and the standard section it relies on, so a checker can report it in READI's six check states.

## 7. Open questions

- Whether flow 5 should require RFC 8693 token exchange, or allow the Access server to issue the `act` claim directly.
- Whether signed agent requests (Web Bot Auth) become required at R5.
- How a broker shows the person which upstream data (for example Google Calendar) each agent can reach.
- Whether the 90-day ceiling in RA-9.5 should be shorter for payments.
- Whether `readi_standing_approvals` should be proposed to the IETF OAuth working group as a registered metadata member.
- How CIBA (flow 4) fits the split deployment in §8.2. The ID-JAG tells the AS whom to ask, but READI needs a worked example before requiring it.
- Whether `readi_interaction_uri` (§8.1) should be proposed to the IETF OAuth working group, or replaced by a longer `request_uri` lifetime once deployments show how long people take to respond.
- Whether the AS should tell the agent anything about who approved, for example a pairwise identifier, when the agent has a use for it. §8.1 gives the agent nothing by default (RA-8.17).
- What evidence ties a platform's verified service identity to a specific delegation, so it can appear as an inner `act` (RA-5.10).
- Whether Claude's enterprise-managed authorization (which uses ID-JAG in an MCP client) can meet §8 directly. An identity assertion alone still isn't approval (RA-8.3).

## 8. Separate identity provider and authorization server (optional)

*Draft 2026.12-pre. Text CC BY 4.0.*

A deployment MAY run authentication and authorization as two services:
- an **identity provider (IdP)** that signs the person in and vouches for who they are, and
- an **authorization server (AS)** that decides what an agent may do and issues access tokens.

Which path applies depends on whether the person is there to sign in:

| Situation | Path |
|---|---|
| The person is present and can open a link (flow 3, including device authorization) | **8.1** The AS fronts the interaction and signs the person in through the IdP. The person handles one link. |
| A standing approval covers the request (§9) | **8.2** ID-JAG |
| The person is away and approves on their own device (flow 4) | **8.2** ID-JAG, which tells the AS whom to ask |
| The agent already holds an identity assertion for the person from the IdP | **8.2** ID-JAG |

When the agent presents the person's identity to the AS (8.2), the two services MUST be linked with the **Identity Assertion JWT Authorization Grant (ID-JAG)** (draft-ietf-oauth-identity-assertion-authz-grant-06, an IETF OAuth working-group draft). Track changes until it is final.

### 8.1 Person present: the AS fronts the interaction (proposed)

*Proposed November 27, 2026, after a live run in which the person had to open two links: one to sign in at the IdP, then one to approve at the AS. The approval link could only be created after the first link had been used, and the sign-in it relied on expired after about five minutes.*

When the person is present, the agent starts at the AS, not the IdP. The AS is an OpenID Connect relying party of the IdP and sends the browser there to sign in. The person opens one link, signs in, approves on a separate screen, and the code goes to the agent's redirect URI. The agent never talks to the IdP.

```
Agent ──PAR (RFC 9126): resource, authorization_details, PKCE, dpop_jkt, private_key_jwt──▶ AS
Agent ◀──────────── request_uri, plus a link for the person (readi_interaction_uri) ──────── AS
Agent ──── one link ────▶ Person's browser
                          │ opens the AS link
                          ▼
                          AS ──OIDC──▶ IdP: sign in (passkey; fresh for bookings and payments)
                          AS ◀──────── IdP: ID token for the AS only
                          AS: approval screen, its own step ("Table for 2, Nov 28, 7:00 pm UTC, once")
                          │ Approve
                          ▼
                          redirect_uri?code&state&iss  (agent callback or relay)
Agent ──code + PKCE verifier + private_key_jwt + DPoP──▶ AS /token
Agent ◀──────── DPoP-bound access token with the granted authorization_details ──────── AS
Agent ──flow 5──▶ Resource ──introspection (RFC 7662), receipt──▶ AS
```

**1. The agent pushes the request to the AS** exactly as in flow 3, adding `dpop_jkt` so the code can only be redeemed with its DPoP key (RFC 9449 §10):

```http
POST /par HTTP/1.1
Host: as.example
Content-Type: application/x-www-form-urlencoded

client_id=https%3A%2F%2Fagent.example%2Fagents%2Fassistant.json
&response_type=code
&redirect_uri=https%3A%2F%2Fcafe.example%2Frelay
&state=<random>
&code_challenge=<S256 challenge>&code_challenge_method=S256
&dpop_jkt=<JWK thumbprint of the agent's DPoP key>
&resource=https%3A%2F%2Fcafe.example%2Fapi%2Fbookings
&authorization_details=[{"type":"https://readi.page/access/types/booking","actions":["create"],"locations":["https://cafe.example/api/bookings"],"start":"2026-11-28T19:00:00Z","party_size":2,"max_uses":1}]
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer&client_assertion=<JWT>
```
```json
{
  "request_uri": "urn:ietf:params:oauth:request_uri:6esc_11ACC5bwc014ltc14eY22c",
  "expires_in": 60,
  "readi_interaction_uri": "https://as.example/i/Kx7fQ2",
  "readi_interaction_expires_in": 600,
  "readi_interaction_expires_at": "2026-11-28T18:31:00Z"
}
```

A `request_uri` is meant to last seconds, which is too short to hand to a person, and a one-time link is easily spent before the person sees it: chat apps and mail clients fetch links to build previews, and people reload pages. So the AS also returns its own link for the person, on its own origin, bound to this pushed request. `readi_interaction_uri`, `readi_interaction_expires_in` and `readi_interaction_expires_at` (the same deadline as an RFC 3339 instant, so the agent and the AS show the person one time) are READI extension members; no IETF or OpenID standard defines them. An AS that doesn't return them MUST give the `request_uri` a lifetime long enough for the person to respond, and the agent sends the person to `/authorize?client_id=…&request_uri=…`.

**2. The agent gives the person one link** and says what they'll be asked, with the expiry:

> Approve your booking at **as.example**: https://as.example/i/Kx7fQ2 — it expires at 7:10 pm.

**3. The AS signs the person in through the IdP.** It is the IdP's relying party, uses its own redirect URI at the IdP, and chooses how fresh the sign-in must be (RA-8.14). If the person already has a suitable session at the IdP, the IdP MAY skip the prompt (for example with `prompt=none` and a fallback); that's an implementation choice, not a READI requirement.

**4. The AS shows the approval as its own screen.** It shows the agent (flow 2), the resource and the exact details, and the person approves or declines. Signing in is never taken as approval.

**5. The AS redirects to the agent's redirect URI** with `code`, `state` and `iss` (RFC 9207). If the redirect URI is a relay at the resource, the relay only stores the code for the agent to collect and shows the person a page saying they can return to their agent. It never sends the browser anywhere else.

**6. The agent redeems the code** at the AS token endpoint with the PKCE verifier, `private_key_jwt` and a DPoP proof made with the key named in `dpop_jkt`. The response is a flow 3 token response with the granted `authorization_details`.

**7. The agent acts** (flow 5). The resource introspects or validates the token and learns a per-resource identifier for the person, not their IdP identity.

| ID | Requirement | Source |
|---|---|---|
| RA-8.11 (proposed) | In a split deployment, when the person is present, the agent MUST start the interaction at the AS with a pushed authorization request (flow 3), and the AS MUST sign the person in by acting as an OpenID Connect relying party of the IdP. The person MUST NOT be asked to open a separate IdP link before the approval link. The AS MAY redeem the IdP's code over any authenticated back channel, such as a private service binding that authenticates the AS, instead of the IdP's public token endpoint. | RFC 9126; OpenID Connect Core 1.0 §3.1; READI profile |
| RA-8.12 (proposed) | Only the AS and the IdP may send the person's browser to another party during the interaction. A resource or relay that receives the final redirect MUST NOT redirect or forward the browser elsewhere. | RFC 9700 §4.11; READI profile |
| RA-8.13 (proposed) | After sign-in, the AS MUST show the approval as a separate step with an explicit approve and decline. It MUST show the agent, the resource and the exact `authorization_details` (RA-3.5). Signing in, including with a passkey, MUST NOT count as approval. The person MAY approve some of the requested items and not others (RA-3.5). Approving none MUST be treated as a denial. | RFC 9396 §3; READI profile |
| RA-8.14 (proposed) | The AS MUST set sign-in freshness by risk. For a payment, booking or other obligation (flow 6), it MUST require the person to authenticate at the IdP during this interaction (`max_age=0` or `prompt=login`) and MUST check that `auth_time` in the IdP's ID token is no earlier than the start of the interaction. For read-only access it MAY accept an existing IdP session within a limit it publishes as `readi_read_sign_in_max_age`, in seconds, in its metadata. | OpenID Connect Core 1.0 §§3.1.2.1, 2; READI profile |
| RA-8.15 (proposed) | The link given to the person MUST be on the AS origin and bound to the pushed request and client. It MUST stay valid for at least 5 and at most 10 minutes, MUST be usable until a decision is made, and MUST NOT be usable after approval, decline or expiry. The agent MUST show the expiry the AS supplied (RA-3.11). | RFC 9126 §§2.2, 4; READI profile |
| RA-8.16 (proposed) | The AS MUST bind the code to the client, PKCE challenge and `dpop_jkt` from the pushed request, MUST require the matching DPoP proof and client authentication at the token endpoint, and MUST include `iss` in the authorization response. The agent MUST check `iss` against the AS it pinned from the resource metadata. The agent needn't know or pin the IdP. | RFC 9449 §10; RFC 9207 §2; RFC 7523; RFC 7636 |
| RA-8.17 (proposed) | The AS MUST NOT pass the IdP's ID token, or the person's IdP subject identifier, to the agent. The resource receives a per-resource identifier for the person through the access token or introspection. | OpenID Connect Core 1.0 §8.1; RFC 7662; READI profile |
| RA-8.18 (proposed) | An AS supporting 8.1 MUST advertise `pushed_authorization_request_endpoint`, `authorization_code` in `grant_types_supported`, `authorization_details_types_supported`, `dpop_signing_alg_values_supported` and `authorization_response_iss_parameter_supported: true`. An agent that finds them, with the person present, MUST use 8.1 rather than 8.2. | RFC 8414; RFC 9126 §5; RFC 9396 §10; RFC 9449 §5.1; RFC 9207 §3 |

An AS MAY also advertise these READI extension members, which no IETF or OpenID standard defines:

| Member | Meaning |
|---|---|
| `readi_interaction_status_endpoint` | Where an agent polls the state of a pushed request (RA-4.8). The agent sends `POST` with its client authentication and the `request_uri`. The AS answers `waiting_for_sign_in`, `waiting_for_approval` (with `expires_in`), `approved`, `denied` or `expired`. |
| `readi_read_sign_in_max_age` | How old, in seconds, an IdP sign-in may be for a read to reuse it (RA-8.14). Bookings and payments always need a fresh sign-in. |
| `readi_authorization_details_fields_supported` | Which members the AS accepts for each `authorization_details` type (flow 3, RA-3.14). Refusals then name the member at fault in `readi_authorization_details_errors` (RA-3.15). |

When the AS returns `readi_interaction_expires_at`, an agent that tells the person a deadline MUST use it as given rather than compute its own, and the AS MUST show the person the same instant. A hosted integration that first gives the person a link of its own, before the AS interaction starts, MUST report that link's expiry in the same field, then the AS's value once the interaction starts, so the agent reads one deadline at a time from one place.

Device authorization (flow 3) fits the same pattern: the AS's verification page signs the person in through the IdP, so the agent still starts at the AS and never handles an IdP link. The AS, or the IdP on its sign-in page, may also offer to continue on another device with the same link (RA-3.19, §11).

### 8.2 Person not asked now: ID-JAG

Use this path for the cases in the table above. An ID-JAG proves who the person and agent are; it is never the person's approval (RA-8.3).

**1. The agent already holds the person's identity from the IdP** (OpenID Connect): an ID token, or a DPoP-bound refresh token (RA-8.7).

**2. The agent exchanges it at the IdP for an ID-JAG** (RFC 8693 token exchange):

```http
POST /oauth2/token HTTP/1.1
Host: idp.example
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&requested_token_type=urn:ietf:params:oauth:token-type:id-jag
&audience=https://as.example/
&resource=https://api.example/
&scope=booking.create
&subject_token=<ID token>
&subject_token_type=urn:ietf:params:oauth:token-type:id_token
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<agent's signed JWT>
```

The IdP returns a signed JWT with header `typ: oauth-id-jag+jwt` and claims including `iss`, `sub`, `aud` (the AS), `client_id` (the agent at the AS), `exp`, `iat`, `jti`, `resource` and `scope` (or `authorization_details`).

**3. The agent presents the ID-JAG at the AS** (RFC 7523 JWT bearer grant), with a DPoP proof:

```http
POST /token HTTP/1.1
Host: as.example
DPoP: <proof>
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
&assertion=<ID-JAG>
```

**4. The AS applies its own policy** and either issues a DPoP-bound access token (flow 5) under a standing approval (§9), or asks the person on their own device (flow 4). If the person turns out to be present, the agent uses 8.1 instead.

### 8.3 Requirements for both paths

| ID | Requirement | Source |
|---|---|---|
| RA-8.1 | If the IdP and AS are separate services, the AS MUST accept a person's identity from an agent only through an ID-JAG, never through a raw ID token. Under 8.1 the AS receives the IdP's ID token directly, as its relying party. | ID-JAG draft-06 §4 (WG draft) |
| RA-8.2 | The AS MUST validate the ID-JAG: `typ` is `oauth-id-jag+jwt`, the signature is from a trusted IdP, `aud` is the AS, `client_id` matches the presenting agent, and it is unexpired and not replayed (`jti`). | ID-JAG draft-06 §3.1, §4.4; RFC 8725 |
| RA-8.3 | **An ID-JAG proves who the person and agent are. It is not the person's approval.** The AS MUST still obtain approval through flow 3 or 4 for any action the person has not already approved at the AS, and MUST NOT treat IdP-side scopes as consent for transactions (flow 6). | READI profile; ID-JAG draft-06 (the resource AS keeps independent control of its tokens) |
| RA-8.4 | Requested actions SHOULD be carried as `authorization_details` in the token exchange and preserved into the AS's grant. | ID-JAG draft-06 (RAR example); RFC 9396 |
| RA-8.5 | Access tokens issued from an ID-JAG MUST meet flow 5 (DPoP-bound, resource-bound, `act` claim naming the agent). | RFC 9449; RFC 8707; RFC 8693 §4.1 |
| RA-8.6 | Both services MUST publish RFC 8414 metadata, including the ID-JAG-related metadata the draft defines for the IdP and the AS. | ID-JAG draft-06 (IdP and Resource AS metadata); RFC 8414 |
| RA-8.7 | When the IdP issues the agent a long-lived token to obtain ID-JAGs, that token MUST be sender-constrained (DPoP-bound refresh token). | RFC 9449 §5 |
| RA-8.8 | An ID-JAG MUST NOT be valid for more than 5 minutes. | ID-JAG draft-06 (short-lived assertions); READI profile |
| RA-8.9 | When the person signs the agent out at the IdP, the IdP MUST stop issuing ID-JAGs for that agent immediately. | READI profile |
| RA-8.10 | An IdP MAY restrict which authorization servers it issues ID-JAGs for (for example, only one). A resource MUST accept access tokens only from the authorization servers listed in its metadata. | RFC 9728; READI profile |


## 9. Standing approvals (optional)

*Draft 2026.12-pre. Text CC BY 4.0.*

A **standing approval** is an approval the person gives once that covers repeated requests from one agent to one resource, inside exact limits, until it expires. It lets the agent act again without asking each time, while the person keeps a clear list of what each agent may do and can stop any of it.

A standing approval is a stored grant at the authorization server (AS). It is not a token, and the agent never holds it. Each time the agent acts, the AS checks the request against the stored grant and, if it fits, issues a normal flow 5 access token. A refresh token issued under a standing approval (9.5) is only a handle: it gives nothing the stored grant doesn't, and the AS checks it against the grant every time.

### 9.1 Two modes

| Mode | What a standing approval may cover | Payments and bookings |
|---|---|---|
| **strict** (default) | Read, check availability, place a hold that expires without charge, and other actions a type classifies as creating no obligation for the person (RA-3.16) | Never covered, nor is any other commit action. Each one needs a fresh, exact approval (flow 6). |
| **bounded** | Everything in strict, plus payments and bookings inside published caps | Covered only within the grant's caps and expiry, with a signed receipt and a notice to the person for every use |

The AS MUST apply the **stricter** of two settings:
- the **resource policy** published in the resource's metadata (9.3), and
- the **person's preference** set at the AS ("Always ask me before paying or booking" = strict; "Allow capped approvals" = bounded).

If either is strict, the mode is strict. If the resource publishes no policy, the mode is strict. If the resource publishes `none`, standing approvals MUST NOT be used for it at all.

### 9.2 What a standing approval contains

A standing approval MUST record:

| Field | Meaning |
|---|---|
| `id` | Unique identifier at the AS |
| `person` | The person who approved it (`sub` at the AS) |
| `agent` | The agent's `client_id` (its Client ID Metadata Document URL) |
| `resource` | The one resource it applies to (RFC 8707 resource indicator) |
| `authorization_details` | The exact actions and limits (RFC 9396), for example `{"type":"https://readi.page/access/types/booking","actions":["create"],"max_party_size":4,"locations":["https://cafe.example/"]}` |
| `mode` | `strict` or `bounded`, as resolved in 9.1 when the grant was created |
| `caps` | For bounded only: per-use maximum amount and currency, maximum count per day, and any other numeric limits the resource publishes |
| `created_at`, `expires_at` | When it was approved and when it ends |
| `approval_text` | The plain-language sentence the person saw and approved, stored verbatim |
| `last_used_at`, `use_count` | Updated on every use |
| `status` | `active`, `expired` or `revoked` |

### 9.3 Resource metadata

A resource that allows standing approvals MUST publish its policy in its Protected Resource Metadata (RFC 9728) under the READI extension member `readi_standing_approvals`:

```json
{
  "resource": "https://cafe.example/",
  "authorization_servers": ["https://auth.example/"],
  "readi_standing_approvals": {
    "policy": "bounded",
    "max_expiry_days": 30,
    "caps": {
      "booking": { "party_size_max": 6, "per_day_max": 2 },
      "payment": { "amount_max": "50.00", "currency": "USD", "per_day_max": 2 }
    }
  }
}
```

`policy` is one of `none`, `strict` or `bounded`. `max_expiry_days` and `caps` are REQUIRED when `policy` is `bounded`. This member is a READI extension; no IETF or OpenID standard defines it.

### 9.4 Creating a standing approval

The agent asks for a standing approval during flow 3 or flow 4 by adding `"readi_standing": true` and a requested expiry to the `authorization_details` entry. The AS MUST show the person a plain-language sentence that states the agent, the resource, the actions, every limit and the end date, for example:

> **Okay for BookingBot to book tables at Café Example for up to 4 people, at most 2 a day, until December 31, 2026?**
> [Okay] [Only this once] [Not now]

"Only this once" grants the single request without storing a standing approval.

### 9.5 Using a standing approval

When the agent requests a token (flow 3, flow 4, or §8 with an ID-JAG), the AS MUST:
1. find an `active`, unexpired standing approval with the same `person`, `agent` and `resource`;
2. check that the requested `authorization_details` are entirely inside the stored ones (same type and action, every numeric value within its limit);
3. under bounded, check that the request is within every cap, including per-day counts;
4. if all checks pass, issue a flow 5 access token limited to the requested details, with a lifetime of at most 10 minutes; otherwise fall back to asking the person (flow 3 or 4).

**A refresh is a request (proposed).** A hosted integration (§10) can't use flow 4 for later requests, because it has no AS-issued hint to send (RA-4.2). After the person approves once, it uses a refresh token instead. Every refresh against a standing approval goes through steps 1–4, including per-day caps under bounded, and the refresh request MAY narrow `authorization_details` (RFC 9396 §6). If a check fails, the AS refuses the refresh with `invalid_grant` and the agent asks the person again (flow 3 or 4). See RA-9.11.

### 9.6 Requirements

| ID | Requirement | Source |
|---|---|---|
| RA-9.1 | A standing approval MUST contain the fields in 9.2, and the AS MUST store the approved sentence verbatim. | READI profile; RFC 9396 |
| RA-9.2 | The AS MUST resolve the mode as the stricter of the resource policy and the person's preference. Absent a resource policy, the mode is strict. | READI profile |
| RA-9.3 | Under strict, a standing approval MUST NOT cover any payment, booking, or other commit action (RA-3.16). Flow 6 applies to each such action. | READI profile |
| RA-9.4 | Under bounded, each use MUST stay within the grant's caps and expiry and MUST produce a signed flow 6 receipt. Within 5 minutes of each use, the AS MUST durably record a notice in the person's activity log (flow 7) and attempt delivery through at least one channel the person chose. The AS MUST record failed or unconfirmed delivery as such and MUST NOT infer that the person received the notice. It SHOULD retry transient failures. | READI profile |
| RA-9.5 | `expires_at` MUST NOT be later than the resource's `max_expiry_days`, and in any case MUST NOT be more than 90 days after `created_at`. | READI profile |
| RA-9.6 | The AS MUST issue tokens from a standing approval only for requests entirely inside its `authorization_details`. Any request outside it MUST go back to the person (flow 3 or 4). | READI profile; RFC 9396 |
| RA-9.7 | Tokens issued from a standing approval MUST meet flow 5 (DPoP-bound, resource-bound, `act` claim) and MUST NOT live longer than 10 minutes. | RFC 9449; RFC 8707; RFC 8693 |
| RA-9.8 | Every standing approval MUST appear in flow 7 with its sentence, limits, mode, last use and expiry, and a one-step revoke. Revoking MUST stop new tokens immediately and SHOULD revoke outstanding ones (RFC 7009). | RFC 7009; READI profile |
| RA-9.9 | A resource advertising `bounded` MUST publish `max_expiry_days` and `caps` (9.3), and MUST enforce the same limits itself when it receives a token. | RFC 9728; READI profile |
| RA-9.10 | The person MUST be able to switch their preference to strict at any time. Switching MUST immediately limit every existing bounded approval to strict behavior. | READI profile |
| RA-9.11 (proposed) | A refresh under a standing approval is a request. On every refresh the AS MUST run the checks in 9.5, and MUST refuse the refresh with `invalid_grant` if any fails. A refresh request MAY narrow `authorization_details`. The refresh token MUST be DPoP-bound, MUST NOT expire later than the standing approval, and MUST stop working immediately when the approval is revoked or expires (RA-7.3, RA-9.8). It MUST NOT give anything the stored approval doesn't. Where the approval was started under a platform-facing grant (RA-5.12), each refresh MUST also check that grant is still live (RA-5.13). | RFC 9449 §5; RFC 9396 §6; OAuth 2.1 draft-17 §4.3; READI profile |

### 9.7 Tests

A conforming deployment passes these checks:
1. Request inside a strict standing approval (check availability) → token issued without asking.
2. Booking request under strict → sent to the person for a fresh approval.
3. Booking under bounded, within caps → token issued, signed receipt created, notice sent.
4. Booking under bounded with party size above the cap → sent to the person.
5. Third booking in a day with `per_day_max: 2` → sent to the person.
6. Request after `expires_at` → sent to the person, and the grant shows `expired`.
7. Resource publishes `strict`, person prefers bounded → strict behavior.
8. Revoke in flow 7, then request → refused, and any outstanding token is rejected by the resource.
9. Person switches to strict → an existing bounded approval no longer covers bookings.
10. Request for a different resource than the grant's → sent to the person.
11. Refresh inside a strict standing approval → new token without asking. Refresh after revoking the approval in flow 7 → `invalid_grant`.
12. Third refresh in a day for bookings with `per_day_max: 2` under bounded → `invalid_grant`, and the agent asks the person.
13. Refresh for a commit action under strict (RA-3.16) → `invalid_grant`, and the action goes to flow 6.
14. Refresh after the person disconnects the platform whose grant started the approval (RA-5.13) → `invalid_grant`.

## 10. Chat platforms and hosted agents (proposed)

*Draft 2026.12-pre, revised November 27, 2026. Text CC BY 4.0.*

Many people will reach an agent through a chat platform rather than an agent they run themselves. Chat platforms implement OAuth for their own connectors, and that OAuth stops short of what READI needs at R4 and R5: DPoP on every call (RA-5.1), exact approvals (flows 3 and 6) and, on a split deployment, ID-JAG (§8). This section says how such a platform can still reach a READI resource without weakening the protected hop.

### 10.1 Hosted access

READI's model for chat platforms is **hosted access**: the platform talks to a hosted integration, and the hosted integration is the READI client.

```
Person → Platform (chat app)
           │  platform OAuth, Bearer (MCP or Action endpoint)
           ▼
         Platform ingress ─ hosted integration (agent host) ─┐
                                                              │  READI flows 1–7: CIMD client, PAR/RAR,
                                                              │  DPoP on every call, ID-JAG under §8
                                                              ▼
                                                         READI resource
```

- **Two resources, two audiences.** The platform-facing endpoint is its own protected resource, with its own metadata and tokens (RA-1.7). The READI resource keeps every flow 5 rule. A token for one is never accepted at the other (RA-5.8).
- **The hosted integration holds the keys.** It is a READI client in its own right: it has a client ID metadata document (flow 2), runs flows 3, 4 and 6, and obtains its own DPoP-bound grant. It never forwards the platform's bearer token downstream (RA-5.8).
- **Platform ingress doesn't approve anything.** A platform sign-in proves which platform account is calling. Approval of exact terms still happens at the READI Access server (flows 3 and 4, RA-8.3).
- **Identities are shown and recorded as verified.** The approval screen names the agent and operator, and the host and platform when they're independently verified (RA-2.9). Tokens and receipts keep that context without inventing a delegation chain (RA-5.10, RA-6.7).

This follows the same token-custody rule as the Google reference design: whoever holds a credential is the only component that uses it.

**Self-hosted access (proposed).** The operator of a READI resource may run the hosted integration for its own resource. The rules above still apply in full:
- Running both doesn't merge them. The integration and the resource are separate components with separate audiences, even under one operator on one host (RA-5.8).
- The component authorized to hold a credential (RA-5.8) is the one that uses it. The integration holds its own client keys, DPoP keys and grants. The resource holds its own signing keys and any upstream credentials, such as a provider's API token. Neither is in the other's configuration, and the integration reaches the resource only with READI tokens.
- Being run by the same operator doesn't approve anything. The integration still gets each approval from the READI Access server (flows 3, 4 and 6), and doesn't reach the resource's internal interfaces some other way.

To check: the integration's platform-facing token is refused at the READI resource, and none of the resource's credentials appear in the integration's configuration.

When the platform doesn't let the integration see which account is calling, the platform-facing grant stands in for the account: requests and grants are bound to it (RA-5.11), and the AS checks the approver against it (RA-5.12).

A person who is present but whose client can't receive a redirect, such as a command-line agent in a sandbox, can use device authorization (flow 3) instead of a callback relay. A hosted integration can receive an ordinary redirect. Neither option gives network access to a sandbox that has none.

### 10.2 What platforms document today

This table summarizes public vendor documentation as of November 27, 2026. What READI has verified itself follows the table.

| Client surface | Documented behavior | Not yet verified for READI |
|---|---|---|
| ChatGPT GPT Actions | OAuth with a configured client ID and secret, authorization code with a platform callback, an authorization header and optional refresh. Bearer or Basic header handling. ([OpenAI: Action authentication](https://developers.openai.com/api/docs/actions/authentication)) | S256 PKCE, OAuth 2.1 conformance, CIMD or dynamic registration, RFC 8707, PAR/RAR, DPoP, ID-JAG |
| ChatGPT apps and MCP connectors | Authorization code with S256, protected-resource discovery, `resource` on authorize and token requests. CIMD with `none` or `private_key_jwt`; dynamic registration and predefined credentials. Sends Bearer, documents refresh-token rotation, and presents an OpenAI-managed TLS client certificate. No JWT-bearer grants. ([OpenAI: app authentication](https://developers.openai.com/plugins/build/auth)) | PAR/RAR, DPoP on every call, restarting an exact approval after a single-use token is spent |
| Claude custom remote connectors | Anthropic infrastructure calls the server. Setup offers Claude's published identity, automatic registration or supplied credentials, with a Claude callback. Enterprise-managed authorization uses ID-JAG in Claude's MCP layer. The Messages API connector takes a caller-supplied token and leaves OAuth to the caller. ([Claude connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), [Messages API MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector), [MCP enterprise-managed authorization](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)) | Exact CIMD and registration behavior, S256 and RFC 8707 on ordinary connectors, refresh across modes, PAR/RAR, DPoP on every call, direct interoperability with §8 |
| Other MCP clients | MCP authorization 2026-07-28 profiles OAuth 2.1 for protected HTTP: RFC 9728 discovery and RFC 8707 resource indicators are required, S256 and Bearer transport are specified, CIMD is recommended, pre-registration is supported, and dynamic registration is optional and deprecated. Refresh is up to the server. READI's flow 1 test reached authorization with CIMD, S256 and the exact resource. ([MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)) | Any specific product beyond its documentation. Core MCP defines no PAR/RAR, DPoP or ID-JAG contract |

So today a chat platform can reach the platform-facing endpoint of a hosted integration with ordinary MCP or Action OAuth, and the hosted integration does the READI part.

**What READI has verified (November 27–28, 2026).** A READI test deployment ran a hosted integration whose MCP endpoint serves a lookup tool without sign-in and needs sign-in for its other tools. Its OAuth server supports CIMD, dynamic registration, S256, RFC 8707 resource indicators, RFC 9207 `iss`, rotating refresh tokens and RFC 7009 revocation. READI's connector probe passed every check against it.

| Client | Observed |
|---|---|
| Claude Code on claude.ai (web), custom connector | **Setup:** offers sign-in now, sign-in when needed, or no sign-in, and for the OAuth client, Claude's published identity, automatic registration or a supplied client. Because the endpoint answered without a token, Claude preselected "No sign-in" as detected; "Sign in when needed" had to be chosen by hand. **Registration:** CIMD, with client ID `https://claude.ai/oauth/mcp-oauth-client-metadata`, redirect URI `https://claude.ai/api/mcp/auth_callback`, token endpoint authentication `none`. No dynamic registration was attempted. **Requests:** S256, `resource` sent exactly on authorize, token and refresh, no `scope` on refresh, RFC 8414 path insertion for an issuer with a path, no TLS client certificate. **Tools:** read-only and write hints shown as declared. The open tool worked before sign-in. **A 401 partway through a session:** the tool call failed with a message to re-authenticate and the connector showed as disconnected. Signing in took disconnecting and connecting again in settings. After sign-in, the protected tools worked. The per-action approval stayed its own step with a passkey; once approved, the hosted integration made the READI call and the resource answered 200. **Revocation:** after the person disconnected Claude at the authorization server, the next protected call got a 401 and Claude again showed the re-authenticate error, with no in-chat sign-in. **Refresh:** Claude refreshed its token by itself. After revocation its refresh got `invalid_grant`, and it re-authorized through CIMD when the person reconnected. **Not yet observed:** `iss` checking, mobile. |
| claude.ai chat (web), the same connector | **A 401 partway through a session:** the chat showed a “Reconnect a connector to keep using it” card with a Reconnect button, and signing in from it restored the connector. The tool call also passed the person’s time zone. Otherwise as above. |
| ChatGPT apps and MCP connectors (web) | **Setup:** a custom MCP server with OAuth. ChatGPT discovered the authorization server, its endpoints, `resource` and the default scope `agent:ask` by itself, with RFC 8414 path insertion for an issuer with a path. It chose CIMD by default, with OpenID Connect off and no on-demand sign-in mode. **Registration:** CIMD, with client ID `https://chatgpt.com/oauth/client.json`, redirect URI `https://chatgpt.com/connector_platform_oauth_redirect`, token endpoint authentication `private_key_jwt` signed RS256 with a `jwks_uri` (one 2048-bit RSA key), and a `logo_uri` on another origin. **First attempt:** the authorization server refused the client, because it refused a logo off the client ID's origin and verified only ES256 assertions. Once the server dropped the logo and verified RS256, the real document was accepted. **After sign-in:** ChatGPT showed the connector as connected. In chat it made the lookup and asked for the exact typed read, without `datatypes`, and showed the person the approval link, its 10-minute expiry, the exact `authorization_details` and the status “waiting for sign-in”. The per-action approval stayed its own step with a passkey; once approved, ChatGPT checked the status and the hosted integration's READI call got 200. **Revocation:** after the person disconnected ChatGPT at the authorization server, the next request showed an in-chat “Reconnect” card naming the connector and saying the connection had expired, with Reconnect and Not now. Reconnecting from the card signed the person in again, with the authorization server's connector consent shown again (this deployment never remembers connector consent), and ChatGPT then asked for a new exact read; the person approved it with a passkey, and the READI call got 200. **Waiting tool calls:** with the tool that creates the link set to wait up to 60 seconds, ChatGPT kept the call open for about a minute (“Worked for 1m 6s”) and showed the link only once the call ended. When the person then approved, nothing happened in the chat until they wrote again. Their next message was “thanks”, with nothing about the approval, and ChatGPT checked the status and made the read, which got 200. **Booking:** asked for a table “tomorrow at 3pm Wisconsin time”, ChatGPT confirmed the date, time and party in chat, then asked for an exact booking. The approval page showed “Book a table for 2, Sunday 29 November at 15:00 (America/Chicago)” and the verified platform. After the person's next message ChatGPT checked the status and made the booking. The resource answered 201 with a reference and a receipt that verified. An earlier attempt the same evening was approved but refused by the resource with a 400, because the resource then took the date and time in its own field names rather than the type's `start`; the refusal didn't spend the approval, which expired unused. **Cards:** ChatGPT drew its own cards (the booking awaiting approval with a “Review and approve” button, then the confirmed booking with its reference) from ordinary MCP tool results, a text block and `structuredContent`, with no ChatGPT-specific UI from the server. **Not yet observed:** refresh, `iss` checking, mobile. |

An authorization server accepting CIMD clients SHOULD verify `private_key_jwt` assertions signed with RS256 as well as ES256, honouring the document's `token_endpoint_auth_signing_alg`. It SHOULD ignore a `logo_uri` it can't verify (for example, one on another origin than the client ID) rather than refuse the client, and MUST NOT render a logo it hasn't verified. Both large platforms tested so far host their logos on other origins.

**RA-5.12 in the test deployment (December 9, 2026).** Its operator reports that the AS accepts `readi_platform_grant`, and `readi_connector_grant` as an alias, and refuses a request that carries both with different values. It refuses consent unless the person signing in is the grant's person, with a message that names no account, and checks the grant is live when it records the decision and when it issues tokens (RA-5.13). Checks on refresh and revoking what was obtained under a revoked grant aren't built yet.

A platform-facing endpoint that serves some tools without sign-in SHOULD keep `initialize` and `tools/list` open and answer 401 only on protected tool calls, and its setup instructions SHOULD tell people to choose the client's on-demand sign-in mode. A client may otherwise detect the endpoint as needing no sign-in.

### 10.3 Requirements

The requirements live in the flow pages. This is the index.

| ID | Where | Summary |
|---|---|---|
| RA-1.7 (proposed) | Flow 1 | An MCP-facing endpoint publishes its own metadata, follows MCP resource indicators, and challenges with the scheme it accepts. |
| RA-2.9 (proposed) | Flow 2 | Consent names the agent, operator, and verified host and platform. Unverified platform hints are labelled and never grant access. |
| RA-3.9, RA-3.10 (proposed) | Flow 3 | Optional device authorization, bound to the exact resource and details, with a short code the person checks. |
| RA-3.14, RA-3.15 (proposed) | Flow 3 | The AS publishes which members it accepts per type and names the member in a refusal; a hosted integration checks before giving the person a link and passes refusals to the model. |
| RA-5.8 (proposed) | Flow 5 | Separate audiences for platform ingress and READI access. The hosted integration gets its own DPoP-bound grant and never forwards a platform token. |
| RA-5.10 (proposed) | Flow 5 | `sub` is the person, the outer `act` is the current client, and only verified delegating actors nest. Context goes in `readi_context`. |
| RA-5.11 (proposed) | Flow 5 | A hosted integration binds each pending request and its grant to the platform account that started it, or to the platform-facing grant when the account isn't visible. |
| RA-5.12 (proposed) | Flow 5 | Where the AS issued the platform-facing grant, it refuses consent from anyone but that grant's person. |
| RA-5.13 (proposed) | Flow 5 | The AS re-checks the platform-facing grant at decision, token and refresh, and revoking it revokes what was obtained under it. |
| RA-9.11 (proposed) | §9 | A hosted integration uses a standing approval through refresh; every refresh is checked against the approval. |
| RA-7.6 (proposed) | Flow 7 | A block on a shared hosted agent covers only the verified platform client it came through, or says it covers them all, and never ends a request silently. |
| RA-6.7 (proposed) | Flows 6 and 7 | Receipts and the review view keep the verified agent, operator, host and platform context and the actor chain. |

## 11. Further proposals (not yet in the flows)

*Draft 2026.12-pre, revised November 27, 2026. Text CC BY 4.0.*

These come from the same review of chat platforms and READI's first live runs. They're published for comment and aren't part of any flow yet.

### Experimental: bearer compatibility class

Some platforms can only send Bearer tokens. Hosted access (§10) is READI's answer. This class is a separately labelled experiment for low-impact operations, to be tested only after connector reauthorization and exact consent are shown to work. A stolen bearer token can still win the race to spend its one use.

| ID | Requirement | Source |
|---|---|---|
| RA-5.9 (proposed, experimental) | A bearer compatibility deployment MUST use a separately advertised resource, explicit issuer, client and resource opt-in, and an opaque token valid for at most two minutes. It MUST issue no refresh token or standing approval. The resource MUST use authenticated, uncached introspection on each attempted use, verify active state, issuer, exact audience, expiry and granted details, and fail closed if validation is unavailable. It MUST atomically limit execution to one exact, freshly approved, low-impact operation. The AS MUST bind those details to the authorization interaction and show them before issuing the token. A scope alone MUST NOT serve as exact approval. This class MUST NOT authorize payments or bookings or count toward R4 or R5. | RFC 6750 §5; RFC 7662 §2; RFC 8707; RFC 9396 §§7, 9; READI profile |

### Software the resource asks the agent to run

| ID | Requirement | Source |
|---|---|---|
| RA-2.10 (proposed) | A deployment directing an agent to execute downloadable software MUST publish a versioned source or release reference and a SHA-256 digest through a publisher channel trusted independently of the download. It SHOULD publish a signed manifest with a verification key that can be authenticated independently. Before execution, the agent MUST verify the exact bytes against the trusted digest or manifest and stop if verification fails. | RFC 7515 §§5, 10; READI profile |

A digest served by the same site as the download only detects accidental corruption. Establishing who published the software needs a key trusted through a separate channel.

### Cross-device handoff and progress

| ID | Requirement | Source |
|---|---|---|
| RA-3.11 (proposed) | The agent SHOULD present a short labelled HTTPS handoff on a known origin and MUST show its server-supplied expiry. A browser code flow SHOULD use PAR to keep request data off the front channel (RA-3.2 still requires it for `authorization_details`). A deployment using a continuation link MUST bind it to the specific client session, enforce its expiry and limit redirects to configured origins. It SHOULD continue from sign-in to consent in one browser handoff, with every required approval still explicit. | RFC 9126 §§2–4; READI profile |
| RA-3.19 (proposed) | An AS MAY offer to continue a person-present interaction on another device, for example with a QR code, and in a split deployment its IdP MAY offer it on the sign-in page it shows for that interaction. What it encodes MUST be the AS's link for the person (RA-8.15), optionally qualified by an AS-generated, unpredictable reference identifying that offer. The AS MUST build it from its own record of a live interaction, never from request parameters. The reference MUST be bound to the interaction, offering page and its session, and MUST expire no later than the interaction. The AS MUST consume it at most once, on a valid opening acknowledgement, never on fetching or redirecting the link alone. Cancellation MUST invalidate it. Reuse or replay MUST NOT establish another pairing, revive a cancelled continuation or affect the original link's validity. The reference MUST NOT disclose identity or request details, be forwarded to another origin, or confer authentication or decision authority. If the server can't tie the page to a live interaction, it MUST NOT offer one. Beside it, the page MUST show the AS origin and the expiry the AS supplied (`readi_interaction_expires_at`), and SHOULD say that whoever approves on the other device is the person the agent will act for. Each browser that opens the link signs in on its own, and the first decision ends the link (RA-8.15). The offering page SHOULD update without a reload or action there, saying only that the interaction continued elsewhere, when the AS receives a single-use, authenticated acknowledgement sent while the receiving page is visible and top-level in another browser. No user gesture is required. Fetches or redirects alone, identified previews, speculative requests, prerendering before activation, and hidden or embedded pages MUST NOT trigger the notice. If the AS cannot establish visibility from the acknowledgement alone, it MUST wait for a deliberate action by the person in that page, such as starting sign-in. A scripted action alone does not satisfy this fallback. Both paths MUST enforce the same acknowledgement and session bindings. An opening acknowledgement MUST be bound to the live offer, the interaction and a receiving browser session distinct from the offering session. The AS MUST accept at most one acknowledgement per receiving page instance. Retries and replays MUST NOT change the interaction or prevent a later genuine opening. The notice is “Continued in another browser”, or equivalent wording that doesn't claim to know the device. The page SHOULD hide the QR code and link, and MUST keep a way to continue on this device while the interaction is undecided and unexpired. Opening or signing in elsewhere MUST NOT by itself prevent local continuation. When the person explicitly chooses to continue on the offering page, the AS MAY cancel the outstanding continuation issued by that page, including any consent form issued through it. The AS MUST bind cancellation to the offering page, its session and that offer, rate-limit it and order it atomically against the first durable decision. A recorded decision stands. If cancellation wins, the AS MUST reject later decisions through that continuation and keep the original link usable until decision or expiry (RA-8.15). The offering browser MUST remain able to sign in independently while the interaction is live. Returning MUST NOT decide the interaction, change its expiry, end another browser's sign-in session or reveal the outcome. The AS MAY accept a decision only from the browser where the same person most recently completed sign-in. The receiving page MAY let the person explicitly return to the offering page before a decision. The AS MUST bind that action to the live interaction, offer and paired receiving session, rate-limit it and order it atomically against the first durable decision. If the return wins, the AS MUST invalidate that continuation and its outstanding consent forms and MAY notify the offering page once that the person chose to return. The offering page MUST remain usable independently of that notification. The return MUST NOT transfer authentication, decide the interaction, change its expiry, reveal an outcome or end another browser's sign-in session. A recorded decision stands. After an accepted return, the offering page MUST NOT show another opening or finished notice for that offer. Retries and replays MUST NOT cause another return or notification. After the AS has durably recorded a decision made in the other browser, the page SHOULD replace the notice with one saying only that the interaction finished there (for example “Finished in another browser. You can close this page.”). The offering page MAY omit the finished notice to avoid revealing when the person decided. In that case it MUST NOT imply that a decision is still pending, and the receiving page SHOULD tell the person when their decision has been recorded. The page and any status channel MUST NOT disclose the outcome through content, status, message size or outcome-dependent timing. Abandoning, cancelling a sign-in, a failed write or expiry MUST NOT produce the finished notice. Once the person chooses to continue on the offering page, that page MUST NOT show another opening, return or finished notice for that offer. Any status channel MUST be read-only, bound to the offering page's own session and offer, and rate-limited, and MUST reveal nothing beyond the opening, optional return and finished notices and the link no longer being available. It doesn't use the link (RA-8.15). Any other browser, stale form or spent link MUST be told only that the link is no longer available, never the outcome, and at expiry the offering page MUST show only that. Every rule for the approval still applies on the other device, including a fresh sign-in (RA-8.14), a separate approval step (RA-8.13) and, for a hosted integration, RA-5.11 to RA-5.13. It MUST NOT be offered when no person is present, such as a `prompt=none` sign-in. | RFC 9126 §4; READI profile |
| RA-4.8 (proposed) | A hosted or polling integration MUST expose machine-readable waiting-for-sign-in, waiting-for-approval, approved, denied, expired and failed states as applicable, with a server-supplied expiry for pending interactions. A transaction integration MUST distinguish approved from committed and expose the receipt or its reference when available. Polling MUST require client authentication or a secret separate from the browser link, and the client MUST stop polling at a terminal state. | RFC 8628 §3.5; CIBA §7.4; READI profile |
| RA-3.13 (proposed) | An AS MAY offer a post-consent return for an agent that can't receive a redirect. The return address MUST be declared in the client ID metadata document as `readi_consent_return_uri` and be on the same origin as that document. After the decision, the AS MUST show the person a link back to the agent that they choose to follow, and MUST NOT redirect automatically. The link MUST carry a one-time signed response, a JWT with `typ` `readi-consent-return+jwt`, naming the AS (`iss`), the client (`aud`), the interaction and the decision, valid for at most 5 minutes and with a `jti` the agent rejects on reuse. The response MUST NOT carry a code or token. The agent MUST verify it against the AS it pinned and then collect the result over its authenticated backchannel. | RFC 7515; RFC 7519 §§4.1, 5.1; RFC 9207; READI profile |
| RA-4.9 (proposed) | A hosted integration MUST work with clients that can't be told when an approval finishes. A tool that starts an interaction MUST return the link without waiting for a decision. A status tool MAY wait for a terminal state before answering, polling within RA-4.6 and RA-4.8, but MUST answer before the client's tool-call timeout; when that's unknown, the wait SHOULD be a few seconds. Any result while the request is pending MUST give the link, its expiry, the RA-4.8 state and the status tool to call, and MUST tell the model to check the status on the person's next message, whatever it says. The integration MUST NOT require a particular word from the person. A client capability that reports completion, such as an MCP feature or an in-chat view that checks the status, MAY be used only when the client declares it, and the result MUST still carry everything above. | RFC 8628 §3.5; CIBA §7.4; READI profile |

RA-3.19 moves the whole interaction to the other device: the person signs in and approves there. That differs from a passkey's own cross-device sign-in (WebAuthn hybrid transport), where the phone only authenticates and the interaction stays in the first browser. It also differs from flow 4, where the person isn't present and the AS reaches them. The link isn't a credential, so a QR code adds no new authority. But it makes the link easy to hand to someone else, and if the request isn't tied to a platform account (RA-5.12), whoever approves becomes the person the agent acts for. That's why the page says so before the scan, and the approval screen on the other device shows the agent and the exact details (RA-8.13). A forwarded QR code can pair its recipient with the original offer. Pairing identifies the offer, not the person or device. Each receiving browser still signs in independently. The page that offered the code keeps a way to continue on that device, so that a sign-in somewhere else can't lock the person out. Both consent forms needn't stay valid: if the person signs in again on one device, the AS may move the decision there. A notice the person didn't expect also warns them that someone else has the link. Visibility is reported by the browser: it can't prove that a person or a particular device is there, and a preview that doesn't identify itself and behaves exactly like a visible browser may be indistinguishable from one. That's acceptable because the opening notice is advisory: a visible opening grants no sign-in or decision authority. The finished notice reveals that a decision was made and roughly when, but never which way. The offering page can omit that notice to avoid revealing when the person decided. A return notice tells the offering page only that the person chose to come back, without transferring their sign-in or deciding the request.

Progress is exposed through the agent's existing interface, such as command-line JSON lines or tool results. READI defines no new wire protocol for it.

No chat platform tested so far lets a server start a turn in a conversation, so “the approval has finished” reaches the model only when the model asks. A client shows a tool's result only when the call ends, so the tool that creates the link can't usefully wait: the person can't approve a link they haven't seen yet. RA-4.9 makes the approval complete on the person's next message, whatever they write, and a status tool that waits a few seconds covers someone who writes just before they finish approving. Features that let a client learn of completion by itself are newer and not yet shown to work across clients, so they're optional additions on top of this, never a replacement. Anything after the booking, such as a change by the venue, goes to the person directly (flow 6 receipts), not through the chat.

RA-3.13 comes from one implementation and complements device authorization (flow 3) for agents with a web origin but no redirect handling. `readi_consent_return_uri` and `readi-consent-return+jwt` are READI extension names.

### Receipts that match what happened

| ID | Requirement | Source |
|---|---|---|
| RA-6.8 (proposed; clarifies RA-6.3, RA-6.4 and RA-6.6) | The resource MUST make execution idempotent for the transaction ID and approved terms. A confirmed receipt MUST be based on a durable committed resource outcome. The resource MUST sign that outcome, or an AS permitted by the profile MAY sign after receiving authenticated evidence of it from the resource. The receipt MUST identify the signer and transaction ID as well as the fields in RA-6.4. A retry MUST recover the same outcome and MUST NOT execute again. A request the resource refuses before committing anything, such as a malformed body, SHOULD NOT count as a use of a single-use approval, so a corrected request can still carry it out; the resource still enforces the approved terms on every attempt. Pending or uncertain execution MUST remain distinct from confirmed. Where an approval or profile sets a commit deadline, the resource MUST enforce it at commitment. A confirmed receipt MUST establish that the action committed within the authorized time. A known late commit MUST be reported as an incident. The signed receipt MUST carry outcome failed (RA-6.6) and MUST indicate in machine-readable form that the action committed after the deadline. Uncertainty about commitment or its timeliness MUST NOT cause the action to be repeated. A late commit MUST exhaust the execution capacity of a single-use approval, regardless of how the profile accounts for authorized uses. The AS MUST sign and retain an approval-denial receipt if the resource was never called. | RFC 7515; READI profile |

### An exact booking needs one instant

| ID | Requirement | Source |
|---|---|---|
| RA-6.9 (proposed) | An exact booking detail MUST identify one instant using RFC 3339 with UTC or an explicit known numeric offset. The agent MUST resolve ambiguous dates, zones, and repeated or nonexistent local times before requesting consent. The AS MUST show the date, local time and zone or offset the person is approving. The resource MUST enforce the approved instant, and the receipt MUST preserve it and the zone or offset shown. | RFC 3339 §5.6; RFC 9557 §§2–3; RFC 9396 §2 |

An offset identifies the instant but not what the person meant by “7pm”. Booking types MAY also carry the venue's named zone (RFC 9557) for display.

### Preconditions

| ID | Requirement | Source |
|---|---|---|
| RA-6.10 (proposed) | A type MAY mark members as preconditions (`role` `precondition` in the member's field description, RA-3.18): facts that must still hold when the action commits, such as the version being replaced or the current price. The AS MUST show each precondition on the approval screen. The resource MUST check every precondition when it commits, and if one fails MUST refuse before committing anything and name at least one member that failed. It MUST NOT reveal the current value unless the person approving could see it. Such a refusal doesn't count as a use (RA-6.8), but the approval can't be corrected: a request with a changed precondition is a new request and needs a new approval (RA-6.2). The agent MAY retry the unchanged request until the approval expires. A profile MAY limit an approval to one admitted execution attempt, provided an unchanged retry can recover the recorded outcome. Closing execution eligibility after a precondition refusal does not count as a use. If an intervening change must invalidate approval even when the earlier value returns (A→B→A), the type MUST require a precondition that changes with each such change and never reuses an earlier value, such as a strictly increasing revision number. The receipt SHOULD record the preconditions that held. | RFC 9396 §2; READI profile |

A precondition stops an approval for one state of the world being used on another. For example, “replace version 41” fails if someone has already published version 42. The agent then asks the person again, this time to replace version 42.

### Pairwise subjects

Some identity providers keep one account per person but give each sector its own stable identifier for that person (OIDC pairwise subjects). That limits tracking across sites, but an AS that receives an exchanged assertion (§8.2) must still know it is dealing with the same person, or consent, blocks, recovery and revocation stop lining up.

| ID | Requirement | Source |
|---|---|---|
| RA-8.19 (proposed, optional) | An issuer MAY advertise `pairwise` in `subject_types_supported`. It MUST honor a requested `subject_type` of `pairwise` or reject registration. Before authorization it MUST bind the client to its subject type and sector. A pairwise `sub` MUST be stable for the same account within a sector and distinct across sectors. Under §8.2 the issuer MUST select `sub` for the target AS as specified in ID-JAG draft-06 §5.2. It MUST issue a pairwise ID-JAG only under prior agreement with that AS on subject resolution. It MUST refuse issuance if a client could learn the underlying account identifier or another sector's subject. After validating the ID-JAG (RA-8.2), the AS MUST resolve the subject to the same account through a trusted issuer binding before checking consent, blocks, recovery or revocation, or refuse the exchange. Caller-supplied mappings MUST NOT establish that binding. A subject grants no permission. Resource-specific subjects are unchanged. | OIDC Core §8; OIDC Registration §2; RFC 8693; ID-JAG draft-06 §§5.2, 9.9; READI profile |

Pairwise subjects are optional. An AS that never sees them, or can't bind them, behaves exactly as today: it refuses the exchange instead of treating the alias as a different person. A signed ID-JAG is readable by the client. If it would expose another sector's subject, the issuer must refuse issuance.
