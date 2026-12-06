%%%
title = "AAuth Supervision"
abbrev = "AAuth-Supervision"
ipr = "trust200902"
area = "Security"
workgroup = "TBD"
keyword = ["agent", "supervision", "governance", "mission", "consent", "http", "identity"]
category = "standard"

[seriesInfo]
status = "standard"
name = "Internet-Draft"
value = "draft-hardt-aauth-supervision-latest"
stream = "IETF"

[[author]]
initials = "D."
surname = "Hardt"
fullname = "Dick Hardt"
organization = "Hellō"
  [author.address]
  email = "dick.hardt@gmail.com"

%%%

<reference anchor="I-D.hardt-oauth-aauth-protocol" target="https://datatracker.ietf.org/doc/draft-hardt-oauth-aauth-protocol">
  <front>
    <title>AAuth Protocol</title>
    <author initials="D." surname="Hardt" fullname="Dick Hardt">
      <organization>Hellō</organization>
    </author>
    <date year="2026"/>
  </front>
</reference>

<reference anchor="I-D.hardt-httpbis-signature-key" target="https://datatracker.ietf.org/doc/draft-hardt-httpbis-signature-key">
  <front>
    <title>HTTP Signature Keys</title>
    <author initials="D." surname="Hardt" fullname="Dick Hardt">
      <organization>Hellō</organization>
    </author>
    <author initials="T." surname="Meunier" fullname="Thibault Meunier">
      <organization>Cloudflare</organization>
    </author>
    <date year="2026"/>
  </front>
</reference>

<reference anchor="I-D.hardt-aauth-r3" target="https://datatracker.ietf.org/doc/draft-hardt-aauth-r3">
  <front>
    <title>AAuth Rich Resource Requests (R3)</title>
    <author initials="D." surname="Hardt" fullname="Dick Hardt">
      <organization>Hellō</organization>
    </author>
    <date year="2026"/>
  </front>
</reference>

<reference anchor="I-D.hardt-aauth-budgets" target="https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets">
  <front>
    <title>AAuth Budgets</title>
    <author initials="D." surname="Hardt" fullname="Dick Hardt">
      <organization>Hellō</organization>
    </author>
    <date year="2026"/>
  </front>
</reference>

.# Abstract

This document defines AAuth Supervision — the interface between a Person Server (PS) and a Supervision Server (SS) under the AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]). The AAuth Protocol names a Supervisor that evaluates each act an agent asks its PS to authorize: the person by default, or a supervision server the PS consults on the person's behalf. This document specifies how a person connects a supervision server to their PS, how the PS puts each decision to it, how the server answers, and how the PS tells it what happened.

.# Discussion Venues

*Note: This section is to be removed before publishing as an RFC.*

This document is part of the AAuth specification family. Source for this draft and an issue tracker can be found at https://github.com/dickhardt/AAuth.

{mainmatter}

# Introduction

## The Supervisor

The AAuth Protocol concentrates the judgment about what an agent may do at the person server. The PS has the mission the person approved, the agent's justification for each request, the log of what the agent has done, and a channel to the person. It decides whether to issue a person token, whether to issue or federate an auth token, whether an agent may take an action no remote resource governs, and whether a mission proposal, update, or completion is acceptable.

The protocol calls the party that makes those decisions the Supervisor, and says that it is the person by default, or a supervision server the PS delegates to ([@!I-D.hardt-oauth-aauth-protocol], Roles). A person with one agent and a handful of missions answers each question themselves. A person with many agents working around the clock cannot, and an organization that governs its members' agents by policy will not. Supervision is the layer where a standing policy, a rules engine, or a model applying the person's preferences answers on the person's behalf, and asks the person only when it cannot.

## What This Document Defines

This document defines the supervision server (SS) role and the protocol between a PS and an SS:

- **Metadata** the SS publishes so a PS can find its endpoints and, when it signs its decisions, its keys.
- **Connect**, by which a PS establishes that a person has chosen this SS.
- **Supervision requests**, which the PS makes for every act it would otherwise put to the person: a mission proposal, update, or completion; a person token, auth token, or permission request.
- **Supervision decisions**, the SS's answers: allow, deny, or ask the person; with clarification of the agent where the SS needs it.
- **Events**, by which the PS tells the SS what it did and what the person decided.

A PS that has an SS configured for an agent makes no supervision decision of its own for that agent. It relays, records, and enforces. That is the property this document is built around: the PS is the protocol party, and the SS is the policy party, and the person can change the second without touching the first.

## Out of Scope

Revocation of missions, agents, and person tokens is at the PS, by the parties the AAuth Protocol names, and is not a supervision decision. Reading and managing missions by parties other than the owning agent is the PS's `mission_control_endpoint`, which a companion specification defines. How an SS forms its policy — from rules the person wrote, from what the person decided before, from a model — is the SS's own. This document defines what the SS is asked and what it may answer, not how it decides.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Terminology

Terms defined in [@!I-D.hardt-oauth-aauth-protocol] are used here with the same meaning. In particular: Agent, Agent Token, Person Server (PS), Person Token, Auth Token, Resource Token, Mission, Mission Log, Supervisor, Supervision, HTTP Sig, and Deferred Response.

This document additionally uses:

- **Supervision Server (SS)**: A server the person has connected to their PS, which the PS consults for every supervision decision concerning the agents routed to it.
- **Supervision Request**: A signed request from the PS to the SS putting one act to it for decision.
- **Supervision Decision**: A terminal answer to a supervision request: `allow`, `deny`, or `ask`. An SS may also answer with a clarification, which is not terminal (#decisions).
- **Supervision Decision Identifier (`sdi`)**: An identifier the PS mints for each supervision request, by which the request, its decision, what the person then decided, and any token issued under it are tied together.
- **Event**: A signed request from the PS to the SS reporting something that happened, which the SS acknowledges and does not decide.
- **Deciding SS**: For a given agent, the one SS the PS consults. The person configures which SS decides for which agent (#routing).

# Protocol Overview

An agent makes a request of its PS, as the AAuth Protocol defines. Instead of deciding, the PS puts the act to the agent's deciding SS. The SS answers, and the PS acts on the answer: it issues the token, denies the agent, or asks the person. Afterwards the PS tells the SS what it did.

~~~ ascii-art
Agent                PS                        SS                Person
  |                   |                         |                   |
  | request           |                         |                   |
  |------------------>|                         |                   |
  |                   | supervision request     |                   |
  |                   |------------------------>|                   |
  |                   |                         |                   |
  |                   |     allow / deny / ask  |                   |
  |                   |<------------------------|                   |
  |                   |                         |                   |
  |                   | [on ask] present        |                   |
  |                   |-------------------------------------------->|
  |                   |                         |          decision |
  |                   |<--------------------------------------------|
  |                   |                         |                   |
  | token / denial    |                         |                   |
  |<------------------|                         |                   |
  |                   | event: what happened    |                   |
  |                   |------------------------>|                   |
  |                   |              201        |                   |
  |                   |<------------------------|                   |
~~~
{: #fig-overview title="Supervision Overview"}

Three endpoints at the SS carry this, cut by the kind of answer each gives (#why-three-endpoints):

| Endpoint | Carries | Answers with |
|---|---|---|
| `mission_endpoint` | The mission itself changing: proposal, update, completion; and the PS's report of approval and termination | A mission-shaped decision, or `201` for a report |
| `decision_endpoint` | An act under the person's authority: a person token, auth token, or permission request | A supervision decision |
| `event_endpoint` | What happened: tokens issued, what the person decided, audit records, interactions relayed, agents bound, revocations received | `201` |

A fourth, `connect_endpoint`, is used once per person to establish the pairing (#connect).

# Supervisor Metadata {#ss-metadata}

An SS publishes its metadata at `/.well-known/aauth-supervisor.json`:

```json
{
  "issuer": "https://ss.example",
  "name": "Example Supervisor",
  "connect_endpoint": "https://ss.example/connect",
  "mission_endpoint": "https://ss.example/mission",
  "decision_endpoint": "https://ss.example/decision",
  "event_endpoint": "https://ss.example/event",
  "jwks_uri": "https://ss.example/.well-known/jwks.json"
}
```

- `issuer` (REQUIRED): The SS's HTTPS URL, conforming to the server identifier requirements of [@!I-D.hardt-oauth-aauth-protocol]. It is the `id` the SS signs with (#signed-decisions) and the value the person gives their PS to register it.
- `name` (OPTIONAL): A display name the PS MAY show the person.
- `connect_endpoint` (REQUIRED): URL where a PS connects a person (#connect).
- `mission_endpoint` (REQUIRED): URL where a PS puts mission proposals, updates, and completions, and reports approvals and terminations (#mission-endpoint).
- `decision_endpoint` (REQUIRED): URL where a PS puts token and permission requests (#decision-endpoint).
- `event_endpoint` (REQUIRED): URL where a PS reports what happened (#event-endpoint).
- `jwks_uri` (OPTIONAL): URL of the SS's JSON Web Key Set. An SS that publishes one signs its decisions (#signed-decisions). An SS that does not is a plain JSON responder, and the PS's record of its decisions rests on the PS's word alone.

The common metadata fields of [@!I-D.hardt-oauth-aauth-protocol] (`description`, `logo_uri`, `documentation_uri`, `tos_uri`, `policy_uri`) MAY be present. Endpoint URLs MUST be HTTPS and MUST be on the `issuer`'s origin or one the SS controls; a PS fetches the metadata and calls the endpoints under the egress rules of [@!I-D.hardt-httpbis-signature-key].

# Configuration and Routing {#routing}

The person registers an SS at their PS by its `issuer`. How the PS takes that registration from the person is out of scope; it is a setting at the PS like any other.

The PS consults exactly one SS for each agent: the agent's **deciding SS**. The person MAY name a default SS for all their agents and a different SS for particular agents. Every supervision request and every event concerning an agent goes to that agent's deciding SS and to no other (#why-routing-only). An agent with no deciding SS is supervised by the person, as [@!I-D.hardt-oauth-aauth-protocol] describes, and nothing in this document applies to it.

When the person changes an agent's deciding SS, the PS replays the agent's active state to the new SS (#replay) before it puts any new act to it.

An organization MAY configure routing at a PS for the people it governs, so that their agents are decided by an SS the organization operates. That is a configuration at the PS and a policy at the SS, and is not otherwise treated here.

# Authentication and Common Request Format {#common-request}

## PS Authentication

Every request from the PS to the SS is a signed POST or GET with an HTTP Sig ([@!I-D.hardt-oauth-aauth-protocol], HTTP Message Signatures Profile). The PS signs as a server, under the `jwks_uri` Signature-Key scheme ([@!I-D.hardt-httpbis-signature-key]), naming its `issuer` and its person server metadata document:

```http
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"
```

The signature MUST cover `content-digest` and `content-type` on a request with a body, along with the base components. The SS verifies the signature and takes the PS's identity from it. The SS MUST accept requests only from a PS it has connected for the `sub` the request names (#connect), and answers others with `unsupported_iss` or `unknown_sub` (#errors).

The SS never makes a request of the PS (#why-ss-never-calls). Everything the SS has to say is a response.

## Envelope {#envelope}

Every request body is a JSON object carrying the following members, in addition to those the endpoint defines:

- `sdi` (REQUIRED on a supervision request): The supervision decision identifier, minted by the PS, unique within it (#sdi).
- `id` (REQUIRED on an event and on a report): An identifier for the event, minted by the PS, unique within it. `(iss, id)` is the deduplication key, where `iss` is the PS's verified identity.
- `iat` (REQUIRED): The time of the act at the PS, as seconds since the epoch. On a retried request it is unchanged; the signature's creation time is the time of delivery, not of the act.
- `sub` (REQUIRED): The person, as the directed identifier the PS derives for this SS as audience, by the same rule it derives a `sub` for any resource ([@!I-D.hardt-oauth-aauth-protocol], Directed Identifiers). `(iss, sub)` names one person at one PS, and it is the value the PS connected (#connect).
- `agent` (REQUIRED): The agent's identifier, `aauth:local@domain`, from the `iss` and `sub` of the agent token the agent presented.
- `mission_s256` (OPTIONAL): The mission the act belongs to, when it names one.

Tokens the SS receives inside a request carry other directed identifiers for their own audiences. The SS keys its state on `sub` and treats identifiers inside forwarded tokens as opaque.

## Supervision Decision Identifier {#sdi}

The PS mints an `sdi` for each supervision request before it makes the request. The same `sdi` names the request in the PS's log, a retry of the request, the `202` and polls that follow it, the clarification round trips under it, the `decision.resolved` event that reports what the person decided after an `ask`, and the `person_token.issued` or `auth_token.issued` event for a token the decision allowed. A decision the SS never answered still has an `sdi` and a complete log entry.

## Delivery {#delivery}

The PS delivers requests for one `(sub, SS)` pair in the order the acts occurred. The PS retries an event or a report, under the same `id`, until it receives a terminal response. It retries a supervision request, under the same `sdi`, until it receives a terminal response or the SS becomes unavailable for that decision (#unavailable). The SS deduplicates on `(iss, id)` and answers a repeated event with `201` and nothing new recorded. A repeated supervision request is answered per (#idempotence).

The PS SHOULD send `Prefer: wait` ([@!RFC7240]) on every supervision request, and a wait of 30 seconds is RECOMMENDED, so that an SS which decides within it never has to hold a pending record. An SS that cannot answer within the wait returns a deferred response (#deferred-decisions).

# Connect {#connect}

Before a PS puts anything to an SS for a person, it connects the person. The connect call establishes, at the SS, that this PS speaks for this `sub`, and gives the SS the chance to have the person confirm it.

The PS makes a signed POST to the `connect_endpoint`:

```http
POST /connect HTTP/1.1
Host: ss.example
Content-Type: application/json
Prefer: wait=30
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"

{
  "action": "connect",
  "id": "c-8f3k2n9p",
  "iat": 1790600000,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "tenant": "acme.example"
}
```

- `action` (REQUIRED): `connect` or `disconnect`.
- `tenant` (OPTIONAL): The person's tenant, per the `tenant` claim of [@!I-D.hardt-oauth-aauth-protocol], when the PS asserts one. An SS operated for an organization uses it to accept the PS for that organization's people without interaction.

The SS answers in one of three ways:

- **Connected** (`200 OK`): The SS already accepts this PS for this `sub`, whether from configuration, from a tenant it trusts this PS for, or from an earlier connect. The PS proceeds.
- **Interaction required** (`202 Accepted`): The SS returns a deferred response with `requirement=interaction`, a `url`, and a `code`, exactly as any server does under [@!I-D.hardt-oauth-aauth-protocol], Interaction Required. The PS directs the person to `{url}?code={code}`. The person confirms the PS at the SS, the code is consumed, and the PS polls `Location` with a signed GET until `200 OK`. The SS MAY complete the interaction over a channel it already has with the person, as the protocol allows the host of any interaction URL to do. This is the one place the SS interacts with the person, and it is setup, not supervision.
- **Refused** (`403 Forbidden`, `unsupported_iss`): The SS does not accept this PS. The PS tells the person.

Once connected, the SS records `(iss, sub)` and accepts requests naming that pair. A later `connect` for a connected pair answers `200 OK`.

A `disconnect` tells the SS the person has removed it, or that the PS no longer routes any agent of this person to it. The SS answers `200 OK` and MAY discard what it holds for the pair. A request after disconnect is answered `unknown_sub`.

# Supervision Decisions {#decisions}

An SS answers a supervision request in one of four ways. Three are decisions: they are terminal, the PS acts on them, and they close the `sdi`. The fourth, clarification, is not: the SS asks the agent something before it decides, and the `sdi` stays open until one of the three follows.

| Response | Status | Closes the `sdi` | The PS |
|---|---|---|---|
| `allow` | `200` | yes | proceeds with the act, narrowed as the decision says |
| `deny` | `200` | yes | refuses the act |
| `ask` | `200` | yes | puts the act to the person and reports what they decided |
| `clarify` | `202` with `requirement=clarification` | no | relays the question to the agent and the answer back (#ss-clarification) |

A decision is a `200 OK` whose body is a JSON object with a `decision` member of:

- `allow`: The PS proceeds with the act. The decision MAY narrow it, with members the endpoint defines: a `scope` narrower than requested, a `budget` no larger than the resource offered (#ss-auth-token), an `exp` earlier than the PS would otherwise issue, or for a mission proposal the refined mission (#ss-mission-proposal).
- `deny`: The PS refuses the act. Except at the permission endpoint, it answers the agent `403` with `denied` ([@!I-D.hardt-oauth-aauth-protocol], Token Endpoint Error Codes and Mission Endpoint Errors). The decision MAY carry a `reason`, a Markdown string. The PS passes it to the agent unchanged as the `detail` of the `denied` error body, which is also Markdown ([@!I-D.hardt-oauth-aauth-protocol], Error Response Format), or as the `reason` of a `permission: denied` response (#ss-permission). For an auth token the decision MAY also carry a `suggested_budget` (#ss-auth-token).
- `ask`: The SS does not decide, and the PS puts the act to the person. The decision SHOULD carry a `summary`, a Markdown string the PS presents alongside the request; MAY carry a `recommendation` of `allow` or `deny`; for a mission proposal MAY carry a `proposed` refinement the PS presents for the person to confirm or edit (#ss-mission-proposal); and MAY carry `apply_options`, the reaches the SS offers the person for their answer (#apply). The PS reports what the person decided in a `decision.resolved` event (#event-decision-resolved).

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "sdi": "d-4d2a91",
  "decision": "ask",
  "summary": "The agent wants to book a $3,200 flight. The mission budget is $5,000 and $2,900 is spent.",
  "recommendation": "deny"
}
```

The response MUST echo the request's `sdi`. The PS MUST verify it matches.

The SS applies whatever reach the person has given earlier answers (#apply). The PS applies none: with an SS configured, every act goes to the SS, and the PS never answers from its own record (#why-ps-never-decides).

## Deferred Decisions {#deferred-decisions}

An SS that cannot answer within the PS's wait returns a `202 Accepted` deferred response ([@!I-D.hardt-oauth-aauth-protocol], Deferred Responses) with `Location` and `Retry-After`. The PS polls the pending URL with a signed GET, signing under the same identity that made the request, and sends no body. The SS MUST verify that identity and MUST answer `unknown_pending` (#errors) to a poll from any other. The terminal response is the decision, and is signed when the SS signs (#signed-decisions).

The PS polls until it has a decision or until the agent's own pending request at the PS expires. When the agent's request expires while the PS is still polling, the act ends unanswered, and the PS reports `decision.resolved` with `answer` `abandoned` and `supervisor` `unavailable` (#event-decision-resolved). A decision the SS returns afterwards is discarded.

## Clarification {#ss-clarification}

An SS that needs the agent to answer a question before it decides returns `202 Accepted` with `requirement=clarification` and a `clarification` body, exactly as [@!I-D.hardt-oauth-aauth-protocol], Clarification Required defines it, and with `"decision": "clarify"` in the body beside `"status": "pending"`, so the four responses read alike:

```http
HTTP/1.1 202 Accepted
Location: /pending/q7x2
Retry-After: 0
Cache-Control: no-store
AAuth-Requirement: requirement=clarification
Content-Type: application/json

{
  "sdi": "d-4d2a92",
  "status": "pending",
  "decision": "clarify",
  "clarification": "Is the fare refundable?",
  "timeout": 120
}
```
 The PS relays the question to the agent on its own pending URL, and relays the agent's answer back by a signed POST to the SS's pending URL with an `action` of `clarification_response` or `updated_request`, or a signed DELETE when the agent cancels, per Agent Response to Clarification in that document. The SS then answers with a decision, or with a further clarification within the round limit the PS enforces.

Clarification is the SS speaking to the agent through the PS. It is never the SS speaking to the person; that is `ask`.

## Idempotence {#idempotence}

A repeated supervision request under an `sdi` the SS has already answered MUST be answered with the same decision, and where the SS signs, signed for the repeated request (#signed-decisions). A request under an `sdi` the SS has answered that differs from the request it answered MUST be rejected with `invalid_request`. A repeated request under an `sdi` the SS is still deciding is answered `202` with the same `Location`. The SS keeps each decision it has given, and where it signs, the signed response as the record of the request it first answered, at least until the `exp` of any token the decision could have allowed, and MAY keep them longer.

## Signed Decisions {#signed-decisions}

An SS that publishes a `jwks_uri` signs the terminal response to every supervision request with an HTTP Message Signature ([@!RFC9421], Section 2.4 and Section 3), and identifies the signing key with a `Signature-Key` header on the response under the `jwks_uri` scheme, naming its `issuer` and this document's metadata file:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Digest: sha-256=:X48E9qOokqqrvdts8nOJRJN3OWDUoyWxBf7kbu9DBPE=:
Signature-Key: sig=jwks_uri;id="https://ss.example";
    dwk="aauth-supervisor.json";kid="ss-key-1"
Signature-Input: sig=("@status" "content-type" "content-digest"
    "signature-key" "content-digest";req "@authority";req "@path";req);
    created=1790600030;keyid="ss-key-1"
Signature: sig=:...:

{
  "sdi": "d-4d2a91",
  "decision": "allow",
  "scope": "calendar.read"
}
```

The PS asks for the signature with `Accept-Signature` ([@!RFC9421], Section 5.1) on the request, naming the components it wants covered. The signature MUST cover `@status`, `content-type`, `content-digest`, and `signature-key`, and SHOULD cover the request's `content-digest`, `@authority`, and `@path` as `;req` components, which bind a synchronous decision to the request it answers. A decision returned at a pending URL is a response to the PS's GET, and its `;req` components bind it to that poll; the binding to the supervision request is the `sdi` in the body.

The PS MUST verify the signature against the key set the SS's metadata names, and MUST verify that the `id` in the response's `Signature-Key` is the `issuer` of the SS it called. A signed response that fails either check is treated as `server_error`. An unsigned terminal response from an SS that publishes a `jwks_uri` is likewise treated as `server_error`.

The PS records the exchange, the request as it signed it and the response as it received it, as the log entry for the decision. The response identifies its signer in itself, so the entry can be verified later without knowing which SS was configured at the time.

> **Editor's Note:** [@!I-D.hardt-httpbis-signature-key] defines `Signature-Key` as a request header. Its use on a signed response, identifying the responder, is proposed in that document's issue tracker (issue 43) and this section depends on it.

# Mission Endpoint {#mission-endpoint}

The mission endpoint carries the mission itself changing. Its URL shape and `action` discriminator mirror the PS's own mission endpoint ([@!I-D.hardt-oauth-aauth-protocol], Mission), so the PS forwards what the agent sent it with the envelope added.

| Request | Kind | Answer |
|---|---|---|
| `POST {mission_endpoint}` | Supervision request: a proposal | A decision (#ss-mission-proposal) |
| `POST {mission_endpoint}/{mission_s256}` with `action: approved` | Report | `201` |
| `POST {mission_endpoint}/{mission_s256}` with `action: update` | Supervision request | A decision |
| `POST {mission_endpoint}/{mission_s256}` with `action: completion` | Supervision request | A decision |
| `POST {mission_endpoint}/{mission_s256}` with `action: terminated` | Report | `201` |

`action` is REQUIRED on a request to a mission's URL, and an SS MUST reject a missing or unrecognized `action` with `invalid_request`.

## Proposal {#ss-mission-proposal}

The PS forwards the agent's proposal:

```http
POST /mission HTTP/1.1
Host: ss.example
Content-Type: application/json
Prefer: wait=30
Accept-Signature: sig=("@status" "content-type" "content-digest"
    "content-digest";req "@authority";req "@path";req)
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"

{
  "sdi": "d-7a1c02",
  "iat": 1790600000,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "agent_token": "eyJhbGc...",
  "description": "# Plan Japan Vacation\n\nPlan and book a trip to Japan next month for 2 adults. Budget around $5k. Propose an itinerary before booking.",
  "tools": [
    { "name": "WebSearch", "description": "Search the web" },
    { "name": "BookFlight", "description": "Book flights" }
  ],
  "resources": [
    "https://flights.example",
    "https://hotels.example"
  ]
}
```

- `agent_token` (REQUIRED): The agent token the agent presented. It carries whatever posture claims the agent provider put in it, and the SS is the party that evaluates them.
- `description`, `tools`, `resources`: As the agent sent them.

An `allow` carries the approved mission, in the members the PS writes into the mission blob:

```json
{
  "sdi": "d-7a1c02",
  "decision": "allow",
  "description": "# Plan Japan Vacation\n\nPlan and book a trip to Japan next month for 2 adults. Budget $5,000. Propose an itinerary before booking. Do not book non-refundable fares.",
  "approved_tools": [
    { "name": "WebSearch", "description": "Search the web" }
  ],
  "approved_resources": [
    "https://flights.example",
    "https://hotels.example"
  ],
  "expires_at": "2026-11-01T00:00:00Z"
}
```

- `description` (REQUIRED): The approved description. It MAY differ from the proposal.
- `approved_tools` (OPTIONAL): A subset of, or a refinement of, the proposed tools. Absent means none are pre-approved.
- `approved_resources` (OPTIONAL): The resources the PS is to issue person tokens for at approval.
- `expires_at` (OPTIONAL): When the mission expires.

The PS assembles the mission blob from these, computes `s256`, issues the person tokens, records the mission, and returns the approval to the agent, all as the AAuth Protocol defines. The SS refines; the PS builds.

An `ask` MAY carry the same members under `proposed`. The PS presents them to the person as the supervisor's proposed refinement, the person confirms or edits them, and the PS builds the blob from what the person approved.

A `deny` ends the proposal. The PS answers the agent `403` with `denied`, carrying the `reason`, if any, as `detail`.

## Approved

Once the PS has built and recorded the mission, it reports it:

```json
{
  "action": "approved",
  "id": "e-9b2f",
  "sdi": "d-7a1c02",
  "iat": 1790600045,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "mission": "eyJhZ2VudCI6ImFhdXRoOmFzc2lzdGFudEBhZ2VudC5leGFtcGxlIiwiYXBwcm92..."
}
```

- `sdi`: The proposal decision this approval followed from.
- `s256` and `mission`: The mission identifier and the blob bytes, as returned to the agent. The SS SHOULD verify that `s256` is the digest of `mission`.

The SS answers `201 Created`. From here the SS has the exact bytes every later `mission_s256` refers to.

## Update

The PS forwards the agent's update to `{mission_endpoint}/{mission_s256}` with `action: update` and the agent's `description`. The SS answers with a decision. On `allow`, the PS accepts the update, appends it to the mission log, and returns its `s256` to the agent. On `ask`, the person reviews it at the PS. On `deny`, the PS answers the agent `403` with `denied`, and the mission stays active. The decision MAY narrow nothing: an update is accepted or not.

## Completion

The PS forwards the agent's completion proposal with `action: completion` and the agent's `summary`. On `allow`, the PS terminates the mission with reason `completed` and returns `200 OK` to the agent, and then reports the termination (#ss-mission-terminated). On `ask`, the person reviews the summary at the PS, and may question the agent through clarification chat there before accepting; the PS reports the outcome in `decision.resolved`. On `deny`, the mission stays active and the PS answers the agent `403` with `denied`.

## Terminated {#ss-mission-terminated}

When a mission ends for any reason, the PS reports it with `action: terminated` and a `reason` from the termination reasons of [@!I-D.hardt-oauth-aauth-protocol], Mission Management. The SS answers `201 Created` and MAY discard what it holds for the mission.

# Decision Endpoint {#decision-endpoint}

The decision endpoint carries an act under the person's authority, with or without a mission. Every request is a supervision request with an `act` member naming which. The PS forwards the tokens and body the agent presented, and for an R3 request the R3 document it fetched (`r3_document`), so the SS sees what the PS saw.

## Person Token

```json
{
  "sdi": "d-4d2a91",
  "act": "person_token",
  "iat": 1790600100,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "agent_token": "eyJhbGc...",
  "resource": "https://calendar.example",
  "upstream_token": "eyJhbGc..."
}
```

- `resource` (REQUIRED): The resource the person token is for.
- `agent_token` (REQUIRED): The agent token presented.
- `upstream_token` (OPTIONAL): Present when the request is part of a call chain, as the agent sent it.
- `subagent_token` (OPTIONAL): Present when a parent agent requests for a sub-agent, as the agent sent it.

An `allow` MAY carry `exp`, a time no later than which the issued token's `exp` MUST be. On `deny`, the PS answers the agent's person token request with `denied`.

## Auth Token {#ss-auth-token}

```json
{
  "sdi": "d-4d2a92",
  "act": "auth_token",
  "iat": 1790600200,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "agent_token": "eyJhbGc...",
  "resource_token": "eyJhbGc...",
  "presented_token": "eyJhbGc...",
  "justification": "I need to read your calendar to find a week with no meetings."
}
```

- `resource_token`, `presented_token` (REQUIRED): As the agent sent them. The resource token carries the resource, the scope it requires, and any budget or other requirement the resource attached.
- `r3_document` (REQUIRED when the resource token carries `r3_uri`): The R3 document the PS fetched at `r3_uri` and verified against `r3_s256` ([@?I-D.hardt-aauth-r3], R3 Processing), base64url-encoded without padding: the R3 document for the request, or on a per-call challenge the per-call proposal. The SS cannot fetch it ([@?I-D.hardt-aauth-r3], R3 Document Access Restriction).
- `upstream_token`, `subagent_token` (OPTIONAL): As above.
- `justification` (OPTIONAL): The agent's justification, as it sent it.

An `allow` MAY carry `scope`, a scope narrower than the resource token requested, `budget`, and `exp`. The PS applies them to the auth token it issues, or passes them to the AS it federates with where the AS accepts them; how a PS narrows a federated request is the AS's business and is not treated here. A PS that cannot convey a narrowed `scope`, `budget`, or `exp` to the AS treats the `allow` as an `ask` and puts the act to the person.

The `budget` member is a budget object ([@?I-D.hardt-aauth-budgets], The Budget Object), and MAY be present only when the resource token carries `budget`. Its `unit` and `decimals` MUST equal those of the resource token's `budget`, and its `amount` MUST NOT exceed the resource token's. The PS applies it as it applies a narrowed `scope`: it issues the auth token with that `budget`, or in four-party access sends it as the `budget` parameter of the PS-to-AS token request ([@?I-D.hardt-aauth-budgets], PS-to-AS Token Request Extensions). An `allow` without `budget` grants the resource token's `budget` unchanged, as an `allow` without `scope` grants the scope requested.

On `deny`, the PS answers the agent's auth token request with `denied`. A `deny` MAY carry `suggested_budget` ([@?I-D.hardt-aauth-budgets], Declining with Guidance): a budget object with the `unit` and `decimals` of the resource token's `budget` and the `amount` the SS would currently accept. The PS includes it in the `denied` error response.

## Permission {#ss-permission}

```json
{
  "sdi": "d-4d2a93",
  "act": "permission",
  "iat": 1790600300,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "action": "SendEmail",
  "description": "Send the proposed itinerary to the user",
  "parameters": {
    "to": "user@example.com",
    "subject": "Japan trip itinerary"
  }
}
```

- `action`, `description`, `parameters`: As the agent sent them to the PS's permission endpoint.

An `allow` becomes `permission: granted` to the agent; a `deny` becomes `permission: denied` with the `reason`.

# Event Endpoint {#event-endpoint}

The event endpoint carries what happened. Every request is a report with an `event` member, and the SS answers `201 Created` with no body. The SS does not decide an event; it records it, and MAY use it in later decisions.

| `event` | Members | Meaning |
|---|---|---|
| `person_token.issued` | `sdi`, `jti`, `aud`, `exp` | The PS issued a person token under the decision `sdi` |
| `auth_token.issued` | `sdi`, `jti`, `aud`, `scope`, `budget`, `exp`, `issuer` | The PS issued an auth token, or an AS did on the PS's federation, under `sdi`; `issuer` is the PS or the AS |
| `decision.resolved` | (#event-decision-resolved) | What the person decided after an `ask` or when the SS was unavailable, or that an act ended unanswered while the PS polled the SS |
| `audit.recorded` | `action`, `description`, `parameters`, `result` | The agent logged an action at the PS's audit endpoint, as it sent it |
| `interaction.requested` | `type`, `url` | The agent asked the PS to carry an interaction request to the person, and the PS did. Not a decision (#why-interaction-is-an-event) |
| `agent.bound` | `agent_iss`, `agent_sub` | The PS bound the agent to the person on first approval |
| `revocation.received` | `token_type`, `iss`, `jti`, `exp` | The PS received a revocation: an agent token from the agent provider, or a resource token from a resource. The SS is told; it has no part in the cascade |

Every event carries the envelope (#envelope). `interaction.requested` is sent for every interaction request the PS carried to the person, of any `type`; `url` is present for `interaction` and `payment`. The `code` of a relayed interaction is not forwarded. `token_type` is `agent_token` for a revocation from an agent provider and `resource_token` for a revocation from a resource. The `budget` of `auth_token.issued` is the `budget` claim of the auth token issued, and is absent when the token carries none.

## Decision Resolved {#event-decision-resolved}

After an `ask`, and after any decision the PS put to the person because the SS was unavailable (#unavailable), the PS reports what the person decided. It also reports an act that ended unanswered while it polled the SS (#deferred-decisions).

```json
{
  "event": "decision.resolved",
  "id": "e-c3d4",
  "sdi": "d-4d2a91",
  "iat": 1790600130,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "answer": "allow",
  "apply": "mission",
  "recommendation": "deny",
  "transcript": [
    { "from": "person", "text": "Is this fare refundable?" },
    { "from": "agent", "text": "Yes, fully refundable until 48 hours before departure." }
  ]
}
```

- `answer` (REQUIRED): `allow` or `deny`, or `abandoned` when the person did not answer before the request expired or the request expired while the PS polled the SS.
- `apply` (OPTIONAL): The reach the person gave their answer (#apply). Absent means `once`.
- `recommendation` (OPTIONAL): The recommendation the SS gave in its `ask`, echoed so the SS can compare its policy with the person's answer.
- `proposed` (OPTIONAL): For a mission proposal, the refinement as the person approved it, after any edits.
- `transcript` (OPTIONAL): The clarification chat between the person and the agent at the PS, if any, in order. Each entry has `from`, one of `person` or `agent`, and `text`, Markdown.
- `supervisor` (OPTIONAL): `unavailable` when the PS put the act to the person because it could not reach the SS, or when the request expired while the PS polled the SS. There is no `recommendation` in that case.
- `reason` (OPTIONAL): A reason the person gave, Markdown. A PS MAY offer the person a reason field and MUST NOT require one.

## Reach of an Answer {#apply}

When the PS puts an act to the person after an `ask`, it MAY offer them a choice of how far their answer reaches. The person's choice comes back to the SS as `apply` in `decision.resolved`, and the SS remembers and applies it to later acts (#why-ps-never-decides). The PS applies nothing.

The SS knows what its policy can match on and the PS does not, so the SS names the choices. An `ask` MAY carry `apply_options`, an array of objects each with a `value` the SS will recognize and a `label`, Markdown, the PS shows the person:

```json
{
  "sdi": "d-4d2a91",
  "decision": "ask",
  "summary": "The agent wants to book a $3,200 refundable fare.",
  "apply_options": [
    { "value": "once", "label": "This booking only" },
    { "value": "refundable-under-4k", "label": "Any refundable fare under $4,000 on this trip" },
    { "value": "mission", "label": "Anything else this agent asks on this trip" }
  ]
}
```

The PS presents the labels and returns the chosen `value` as `apply`. When an `ask` carries no `apply_options`, the PS MAY offer these three, whose meaning is fixed:

- `once`: this act only.
- `mission`: every act of this kind under this mission, until it terminates.
- `always`: every act of this kind by this agent, under any mission or none, until the person changes it.

What "this kind" means for `mission` and `always` is the SS's to determine, since the SS applies it. A PS that offers them SHOULD word them as above and no more precisely.

# Unavailable Supervisor {#unavailable}

An SS is unavailable for a decision when the PS cannot reach it: the connection fails or times out, the response is malformed, the SS answers `server_error`, or the SS answers `rate_limited` with a `Retry-After` past the point the agent's request would expire. An SS that answers `202` is not unavailable. The PS polls it, and the act ends unanswered if the agent's request expires first (#deferred-decisions).

When the SS is unavailable, the PS puts the act to the person, as it would with no SS configured. The `sdi` stands, the PS's log entry records that the SS was not consulted, and when the SS is reachable again the PS reports the outcome in `decision.resolved` with `supervisor: unavailable`. Events that could not be delivered are delivered then, in order.

The PS does not decide in the SS's absence. It asks the person or it waits.

# Replay and Recovery {#replay}

An SS holds state: the missions it has seen, the tokens issued under them, its earlier decisions, the reach the person has given earlier answers (#apply), and what it learned from an R3 `result` (#ss-auth-token). The PS holds the first two authoritatively, and can send them to an SS without the SS asking, since the SS never calls the PS. The rest is the SS's own.

**Routing change.** When an agent's deciding SS changes, the PS sends the new SS, before any new act, what it holds authoritatively: `agent.bound` for the agent; for each active mission, `action: approved` with the blob and `s256`; and `person_token.issued` and `auth_token.issued` for each outstanding token. The `id` of each replayed event is the `id` it had, or one the PS mints if the PS never sent it.

**Unknown mission.** When the SS answers a request with `unknown_mission` (#errors), the PS replays that mission as above, then resends the request under the same `sdi` or `id`.

**SS state.** The SS's own state, such as its earlier decisions, the `apply` choices the person made, and what it learned from an R3 `result`, moves from the old SS to the new SS by a mechanism outside this document. An SS SHOULD offer a way to export its state and to import another SS's. When the old SS is unavailable, the new SS starts from what the PS sends.

The PS's mission log is authoritative (#why-ps-authoritative). Replay is the PS giving the SS a copy of what it holds; it is not the SS's record becoming the PS's.

# Errors {#errors}

Error responses use the format of [@!I-D.hardt-oauth-aauth-protocol], Error Response Format. A request whose signature does not verify is answered `401` with the `Signature-Error` header ([@!I-D.hardt-httpbis-signature-key]).

| Error | Status | Meaning | PS action |
|---|---|---|---|
| `invalid_request` | 400 | Malformed body, missing member, unrecognized `action`, `act`, or `event` | Logs it and treats the SS as unavailable for this act. It is a PS defect or a version mismatch, and retrying will not help |
| `unsupported_iss` | 403 | The SS does not accept requests from this PS | Treats the SS as unavailable and tells the person the SS has dropped the pairing |
| `unknown_sub` | 404 | The SS accepts this PS but has no connection for this `sub` | Connects (#connect), then resends under the same `sdi` or `id` |
| `unknown_mission` | 404 | The SS has no record of `mission_s256` | Replays the mission, then resends (#replay) |
| `unknown_pending` | 404 | A poll or clarification reply names a pending URL the SS does not hold, or the poller is not the requester | Treats the SS as unavailable for this act |
| `rate_limited` | 429 | The SS will not take more from this PS for now. `Retry-After` is REQUIRED | Waits `Retry-After`; unavailable if that passes the agent's request expiry |
| `server_error` | 500 | Internal failure | Treats the SS as unavailable for this act |

Polling a pending URL uses the polling error codes of the AAuth Protocol. A status or error not in this table is treated as `server_error`.

# Security Considerations

## The Supervisor Holds the Person's Authority

An SS decides, on the person's behalf, what every agent routed to it may do. A compromised SS can allow anything the person could allow, and can deny everything. That is the same authority a compromised PS has over consent, held by a second party. A person choosing an SS is choosing who exercises their judgment, and a PS SHOULD make that plain when the person registers one.

The SS cannot act; it can only answer. It issues no tokens, reaches no resource, and calls no one (#why-ss-never-calls). Everything it allows is issued by the PS, bounded by what the agent asked for, and revocable at the PS by the parties the AAuth Protocol names.

## Forwarded Tokens

Supervision requests carry the agent token, the resource token, and the presented token as the agent sent them. Each is bound to the agent's key by its `cnf` and is of no use to a holder without that key. An SS learns from them; it cannot present them. Events name issued tokens by `jti` only.

## Connect

The interaction at connect is the person confirming, at a server they chose, that a PS speaks for them there. An attacker who could complete that interaction for a `sub` the person did not initiate would have a PS they control accepted as the person's. The SS MUST show the connecting PS's `issuer` and `name` on the confirmation, and SHOULD show the `code`, so the person can recognize a connect they did not start. Interaction Code Misdirection in the AAuth Protocol applies.

## Response Authenticity

Over TLS to an origin the PS resolved from the person's registration, an unsigned decision is authentic when it arrives. A signed decision is authentic afterwards, when the log entry is read by someone who was not on the connection. A PS that will ever have to show what its supervisor said SHOULD require an SS with a `jwks_uri`. The check that the response's `id` is the SS the PS called (#signed-decisions) is what stops one SS's signed decision being presented as another's.

## Egress

The person names the SS, and anyone can run one. A PS that posted to whatever endpoint an SS's metadata named could be induced to send signed requests to addresses it should not reach. The egress admission rules of [@!I-D.hardt-httpbis-signature-key] apply before the PS fetches the SS's metadata or calls an endpoint in it.

# Privacy Considerations

## What the Supervisor Sees

The SS sees everything the PS puts to it for the agents routed to it: mission text, justifications, the resources an agent reaches, the actions it takes, and what the person decides. For an R3 request it receives the R3 document or per-call proposal the PS fetched, including its `parameters`. That is the point; a supervisor that saw less could decide less. It is the person's own choice of a party to see it, made agent by agent (#routing), and the PS SHOULD say so when the person registers an SS.

## Identifiers

The `sub` the PS sends is directed to the SS and appears nowhere else. Tokens forwarded in supervision requests carry directed identifiers for their own audiences, and the SS can trivially correlate them, since every request names the same `sub`. Nothing is gained by hiding that from the person's own supervisor, and nothing is lost by it: no other party receives the SS's `sub`.

## Organizational Supervisors

Where an organization routes its people's agents to an SS it operates, the organization sees what the SS sees. The `tenant` at connect is how the SS knows it has that standing. What an organization may lawfully see of its members' agents is outside this document.

# IANA Considerations

## Well-Known URI Registration

This specification registers the following well-known URI per [@!RFC8615]:

| URI Suffix | Change Controller | Reference |
|---|---|---|
| `aauth-supervisor.json` | IETF | This document, (#ss-metadata) |

# Implementation Status

*Note: This section is to be removed before publishing as an RFC.*

Known implementations are listed at <https://github.com/openid/aauth/blob/main/resources.md#implementations>.

# Document History

*Note: This section is to be removed before publishing as an RFC.*

- **-00**: Initial version. Supervisor metadata, connect, three endpoints, supervision decisions, events, replay, signed decisions.
  - An `auth_token` supervision request carries the R3 document or per-call proposal the PS fetched and verified, as `r3_document`. Issue #256.
  - A repeated supervision request under an answered `sdi` gets the same decision, signed for the repeated request, and the SS keeps the signed response it first gave as the record. A request under an answered `sdi` that differs from the one answered is rejected with `invalid_request`. Issue #258.
  - The PS retries a supervision request until it gets a terminal response or the SS becomes unavailable for that decision. Issue #280.
  - When the agent's request expires while the PS polls the SS, the act ends unanswered, and the PS reports `decision.resolved` with `answer` `abandoned` and `supervisor` `unavailable`. Issue #281.
  - `revocation.received` `token_type` is `agent_token` or `resource_token`. Issue #283.
  - A PS that cannot convey a narrowed `scope` or `exp` to the AS treats the `allow` as an `ask`. Issue #284.
  - `interaction.requested` is sent for an interaction request of any `type`. Issue #285.
  - An `auth_token` `allow` MAY carry `budget`, a budget object no larger than the resource token's, which the PS applies to the auth token as it applies a narrowed `scope`. A `deny` MAY carry `suggested_budget` as AAuth Budgets defines it. `auth_token.issued` carries the `budget` granted. Issue #259.
  - Signed Decisions: the signature covers `signature-key`, as HTTP Signature Keys requires of a signed response that carries `Signature-Key`.
  - A `deny` becomes the AAuth Protocol's `403` `denied` for a mission proposal, update, or completion and for a person token or auth token request, with the `reason` as the error's `detail`. A `deny` for an update leaves the mission active.
  - Replay and Recovery: on a routing change the PS sends the new SS only what it holds authoritatively, `agent.bound`, each active mission's `action: approved`, and the issued events for outstanding tokens, and no longer replays log entries. The SS's own state, including its decisions, the person's `apply` choices, and what it learned from an R3 `result`, moves from SS to SS by a mechanism outside this document, and an SS SHOULD offer export and import. Issues #257, #282.
  - A `deny`'s Markdown `reason` reaches the agent unchanged as the `detail` of the `denied` error, which the AAuth Protocol makes a Markdown string.
  - Implementation Status points to the list of known implementations in the OpenID AAuth repository. Issue #265.

# Acknowledgments

TBD.

{backmatter}

# Design Rationale {#design-rationale}

## Why the PS Never Decides {#why-ps-never-decides}

A PS that applied some of the person's standing decisions itself and forwarded the rest would hold part of the person's policy, and the SS the other part. The person could then not change their supervisor without losing what the PS held, and neither party would have the full record of how a decision was reached. Routing every act to the SS keeps the policy in one place, and makes the PS what the protocol wants it to be: the party that verifies, issues, and records, with no judgment of its own. The reach of an answer (#apply) is therefore delivered to the SS and applied there, and a person with no SS gets none. When the person changes supervisor, that policy moves from the old SS to the new one, not through the PS (#replay).

## Why Three Endpoints {#why-three-endpoints}

One endpoint with a discriminator would carry everything, and an implementer writes one dispatch either way. The three are cut by what comes back: a mission-shaped answer, a decision, or an acknowledgment. Events are high-volume and fire-and-forget; decisions are few and latency-bound. Separate URLs let those be deployed, scaled, and rate-limited separately, and let the mission endpoint mirror the PS's own, so its shape is already known.

## Why the PS Is Authoritative {#why-ps-authoritative}

A person may have no SS, one, or several, one per agent. Only the PS sees every act for the person, so only the PS can hold the whole record. The SS holds what it needs, and may drop a mission when it ends. Replay gives any SS the missions and tokens in the PS's record; the SS's own decisions and the reach of the person's answers move from SS to SS (#replay). An SS-held record would also require the PS to read from the SS, and the SS is a party the PS trusts to answer, not one it trusts to be reachable.

## Why the SS Never Calls the PS {#why-ss-never-calls}

An SS that could call the PS would need keys the PS trusts, an authorization model at the PS for what an SS may do, and a way for the person to bound it. Everything the SS needs to say fits in a response: a decision, a refinement, a question for the agent. What it cannot do in a response, such as act between events, belongs to mission control, under the authorization model that document defines. An SS with no inbound calls also has no attack surface toward the PS beyond what it answers.

## Why the `sdi` Is Minted by the PS

The PS's log entry for a decision begins before the SS has answered, and must be complete when the SS never does. An identifier the SS assigned would arrive, if at all, after the entry existed. Minting it at the PS makes one identifier cover the request, its retries, its polls, its clarifications, the person's answer, and the tokens issued, from the first moment.

## Why Decisions Are Signed Responses, Not JWTs

A JWT would be a second encoding of a body that is already JSON, and a new token type. An HTTP Message Signature over the response leaves the body as it is, binds the decision to the request through `;req` components, and, with `Signature-Key` on the response, makes the stored exchange say who signed it. The log entry is then the exchange itself, request and response, each carrying its signer's identity.

## Why Interaction Relay Is an Event {#why-interaction-is-an-event}

An interaction request is not authorization. For `interaction` and `payment`, a resource or an AS has already decided the person is needed. For `question`, the agent has decided to ask the person. A `deny` from the SS could stop the PS relaying, but the protocol then has the agent direct the person itself, so the deny would remove the person's better channel and stop nothing. The SS is told, so an agent that keeps sending the person to interaction pages is visible in its record.

## Why Routing, Not Fan-Out {#why-routing-only}

Delivering the same act to two SSes raises which one decides and what the other is for. One deciding SS per agent answers the first, and a passive second supervisor is a PS configuration feature that adds nothing on the wire: an SS that only receives events already gets the same calls and answers `201`. It can be added without changing this document.
