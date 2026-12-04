%%%
title = "AAuth Rich Resource Requests (R3)"
abbrev = "AAuth-R3"
ipr = "trust200902"
area = "Security"
workgroup = "TBD"
keyword = ["agent", "authorization", "http", "resource"]

[seriesInfo]
status = "standard"
name = "Internet-Draft"
value = "draft-hardt-aauth-r3-latest"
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

<reference anchor="I-D.hardt-aauth-events" target="https://datatracker.ietf.org/doc/draft-hardt-aauth-events">
  <front>
    <title>AAuth Events</title>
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


<reference anchor="I-D.rosomakho-oauth-txn-challenge" target="https://datatracker.ietf.org/doc/draft-rosomakho-oauth-txn-challenge">
  <front>
    <title>OAuth Transaction Authorization Challenge</title>
    <author initials="Y." surname="Rosomakho" fullname="Yaroslav Rosomakho">
      <organization>Zscaler</organization>
    </author>
    <author initials="B." surname="Campbell" fullname="Brian Campbell">
      <organization>Ping Identity</organization>
    </author>
    <author initials="K." surname="McGuinness" fullname="Karl McGuinness">
      <organization>Independent</organization>
    </author>
    <author initials="P." surname="Kasselman" fullname="Pieter Kasselman">
      <organization>Defakto Security</organization>
    </author>
    <date year="2026" month="June"/>
  </front>
</reference>

<reference anchor="MCP" target="https://modelcontextprotocol.io/specification/2025-06-18">
  <front>
    <title>Model Context Protocol Specification, Revision 2025-06-18</title>
    <author>
      <organization>Model Context Protocol</organization>
    </author>
    <date year="2025" month="June" day="18"/>
  </front>
</reference>

<reference anchor="OpenAPI" target="https://spec.openapis.org/oas/v3.2.1.html">
  <front>
    <title>OpenAPI Specification v3.2.1</title>
    <author>
      <organization>OpenAPI Initiative</organization>
    </author>
    <date year="2026" month="September" day="10"/>
  </front>
</reference>

<reference anchor="gRPC" target="https://github.com/grpc/grpc/blob/v1.84.0/doc/PROTOCOL-HTTP2.md">
  <front>
    <title>gRPC over HTTP2</title>
    <author>
      <organization>gRPC Authors</organization>
    </author>
    <date year="2026" month="September"/>
  </front>
  <refcontent>gRPC release 1.84.0</refcontent>
</reference>

<reference anchor="Protobuf" target="https://protobuf.dev/reference/protobuf/proto3-spec/">
  <front>
    <title>Protobuf Language Specification (Proto3)</title>
    <author>
      <organization>Google</organization>
    </author>
    <date year="2026"/>
  </front>
</reference>

<reference anchor="GraphQL" target="https://spec.graphql.org/September2025/">
  <front>
    <title>GraphQL Specification, September 2025 Edition</title>
    <author>
      <organization>GraphQL Foundation</organization>
    </author>
    <date year="2025" month="September"/>
  </front>
</reference>

<reference anchor="AsyncAPI" target="https://www.asyncapi.com/docs/reference/specification/v3.0.0">
  <front>
    <title>AsyncAPI Specification 3.0.0</title>
    <author>
      <organization>AsyncAPI Initiative</organization>
    </author>
    <date year="2023"/>
  </front>
</reference>

<reference anchor="WSDL" target="https://www.w3.org/TR/2001/NOTE-wsdl-20010315">
  <front>
    <title>Web Services Description Language (WSDL) 1.1</title>
    <author initials="E." surname="Christensen" fullname="Erik Christensen">
      <organization>Microsoft</organization>
    </author>
    <author initials="F." surname="Curbera" fullname="Francisco Curbera">
      <organization>IBM Research</organization>
    </author>
    <author initials="G." surname="Meredith" fullname="Greg Meredith">
      <organization>Microsoft</organization>
    </author>
    <author initials="S." surname="Weerawarana" fullname="Sanjiva Weerawarana">
      <organization>IBM Research</organization>
    </author>
    <date year="2001" month="March" day="15"/>
  </front>
  <refcontent>W3C Note</refcontent>
</reference>

<reference anchor="OData-CSDL" target="https://docs.oasis-open.org/odata/odata-csdl-xml/v4.01/odata-csdl-xml-v4.01.html">
  <front>
    <title>OData Common Schema Definition Language (CSDL) XML Representation Version 4.01</title>
    <author initials="M." surname="Pizzo" fullname="Michael Pizzo">
      <organization>Microsoft</organization>
    </author>
    <author initials="R." surname="Handl" fullname="Ralf Handl">
      <organization>SAP SE</organization>
    </author>
    <author initials="M." surname="Zurmuehl" fullname="Martin Zurmuehl">
      <organization>SAP SE</organization>
    </author>
    <date year="2020" month="May" day="11"/>
  </front>
  <refcontent>OASIS Standard</refcontent>
</reference>


.# Abstract

This document defines AAuth Rich Resource Requests (R3), an extension to the AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) that enables structured, vocabulary-based authorization for resource access. Resources publish R3 documents (content-addressed authorization definitions) and advertise vocabularies describing their operations. Agents request access using those vocabularies. Auth tokens carry granted operations in the same vocabulary format, enabling resources to enforce authorization directly from the token. Resources annotate individual operations in their vocabulary with the credential each requires, so an agent can plan before its first call. R3 provides human-displayable context for consent decisions and content-addressed audit provenance via the `r3_s256` hash in auth tokens.

.# Discussion Venues

*Note: This section is to be removed before publishing as an RFC.*

This document is part of the AAuth specification family. Source for this draft and an issue tracker can be found at https://github.com/dickhardt/AAuth.

{mainmatter}

# Introduction

**Status: Exploratory Draft**

The AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) defines resource tokens as the mechanism by which resources declare what authorization is needed to access them, and scope strings as the primary way to express what operations are available. Scopes are sufficient for simple, well-known access patterns but are limited in five respects:

1. **Human comprehension.** Scope strings like `calendar:write` are not self-describing to a person deciding whether to approve, or to the PS presenting that decision.

2. **Machine precision.** Scopes do not express which specific operations a grant covers.

3. **Audit completeness.** Scopes do not identify which specific version of an authorization definition was in effect at the time of approval.

4. **Call-specific consequence.** Even a precisely named operation does not say what one invocation of it will do. The same `drop_table` call is a scratch table made a minute ago or the table the business runs on, and the difference is in the parameters and in the state of the resource, not in the operation.

5. **Agent planning.** Neither scopes nor the resource's `access_mode` tell an agent what any one operation requires of it. `access_mode` is a single resource-wide value, so an agent holding a person token cannot tell which operations it can already call and which will be refused, and pays a `401` on each one to find out.

R3 addresses these by introducing:

- **Vocabularies** that describe a resource's operations in terms the agent already understands (MCP tools, OpenAPI operations, gRPC methods, etc.)
- **R3 documents**: structured, content-addressed authorization definitions published by the resource and fetched by the PS and by the auth token's issuer
- **Vocabulary-based grants** in auth tokens, so resources can enforce authorization directly from claims they understand
- **Operation access annotations** (#operation-access-annotations): a per-operation credential requirement published in the vocabulary the agent already reads, so it can size what it needs before its first call
- **Per-call proposals** (#per-call-proposals): an R3 document generated for a single pending call, carrying that call's concrete parameters and what the resource says the call will do

The last of these exists because the resource is the only party that can describe a particular call. An agent asking to drop a table knows the name it supplied. The resource knows whether that table holds ten records written five minutes ago or ten million written over two years, and whether anything is connected to it now. The operation is the same in both cases, and so is any scope covering it; what differs is what the person approving it needs to be told. A per-call proposal is where the resource says it, for that one call, before it runs.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Terminology

- **Vocabulary**: A defined scheme for expressing resource operations. Each vocabulary corresponds to an API description format (MCP, OpenAPI, gRPC, GraphQL, AsyncAPI, WSDL, OData). Resources advertise which vocabularies they support; agents use them to request access.
- **R3 Document**: A JSON document published by a resource, describing the operations it provides and the consequences of granting access. Identified by the SHA-256 hash of its content. Fetched by the PS (for user consent using `display` fields) and by the auth token's issuer, the AS or in three-party access the PS (for policy evaluation using `operations`); not accessible to agents.
- **R3 URI (`r3_uri`)**: A URI identifying an R3 document. Included in a resource token.
- **R3 Hash (`r3_s256`)**: A SHA-256 hash of the R3 document, base64url-encoded without padding. Included alongside `r3_uri` in the resource token and the auth token.
- **Operation Access Annotation**: A statement in a resource's vocabulary naming the credential one operation requires, and whether it consumes budget. Read by agents; advisory (#operation-access-annotations).

# Vocabularies

Resources advertise their supported vocabularies in well-known metadata. Each vocabulary maps to an API description format that agents already know how to discover and parse.

## Resource Metadata Extensions {#resource-metadata-extensions}

R3 extends the `/.well-known/aauth-resource.json` document defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]):

```json
{
  "issuer": "https://calendar.example.com",
  "r3_vocabularies": {
    "urn:aauth:vocabulary:mcp": "https://calendar.example.com/mcp",
    "urn:aauth:vocabulary:openapi": "https://calendar.example.com/openapi.json"
  }
}
```

**`r3_vocabularies`** (OPTIONAL). A JSON object mapping vocabulary URIs to their discovery endpoints. Keys MUST be vocabulary URIs from the `urn:aauth:vocabulary:` namespace for standard vocabularies defined in this document, or third-party URI namespaces for proprietary vocabularies. Values are vocabulary-specific discovery endpoints (the MCP server URL, the OpenAPI spec URL, the gRPC reflection endpoint, etc.). A resource MAY advertise multiple vocabularies simultaneously.

R3 also defines an additional value for the `access_mode` field, registered in the AAuth Access Mode Value Registry ([@!I-D.hardt-oauth-aauth-protocol]): **`per-call`**, meaning the resource authorizes each invocation individually against that call's parameters (#per-call-proposals). A resource declares it here when every operation it exposes works that way, and on individual operations otherwise (#operation-access-annotations).

## Operation Identifier Scope {#operation-identifier-scope}

Operation identifiers are scoped to the discovery endpoint the resource advertises for that vocabulary in `r3_vocabularies`. A resource advertises exactly one discovery endpoint per vocabulary, and each underlying format requires operation identifiers to be unique within a single definition (OpenAPI `operationId` within a document, MCP tool names within a server, GraphQL field names within a root operation type of a schema, AsyncAPI keys of the root `operations` object within a document). WSDL 1.1 does not, and the WSDL vocabulary applies only to documents in which its identifiers are unique (#wsdl-vocabulary). OData requires entity set names to be unique within an entity container, and a bound action or function is unique by name, binding parameter type, and, for a function, non-binding parameter names, all of which an OData entry carries (#odata-vocabulary). Bare identifiers in `r3_operations` requests, R3 documents, and `r3_granted`/`r3_per_call` claims therefore resolve unambiguously against that one definition, and no additional qualifier appears in tokens.

A resource that aggregates multiple backend services behind a single resource identifier MUST do one of the following: present them as one valid definition at the discovery endpoint (renaming colliding identifiers as needed to satisfy the format's uniqueness rules), or expose the services under separate resource identifiers (in which case the auth token's `aud` claim distinguishes them). Identical identifiers at *different* resources are already disambiguated by token binding: an auth token is bound to one resource via `aud`, and `r3_uri`/`r3_s256` pin the exact R3 document the grant was drawn from.

## Standard Vocabularies

This document defines seven standard vocabularies. Third parties MAY define additional vocabularies using their own URI namespaces. Each vocabulary defines: the vocabulary URI, the structure of operation requests, how the resource maps operations to R3 documents, and the discovery endpoint. Each standard vocabulary takes its operation identifiers from the revision of its format named in its section.

Standard vocabularies use the `urn:aauth:vocabulary:` namespace.

### MCP Vocabulary (`urn:aauth:vocabulary:mcp`) {#mcp-vocabulary}

For resources that expose an MCP server, as defined by MCP revision 2025-06-18 ([@!MCP]). The discovery endpoint is the MCP server URL. Agents discover available tool names via MCP tool discovery.

Each operation entry contains:

- **`tool`** (REQUIRED). The MCP tool name as advertised by the MCP server's tool discovery.

```json
{
  "vocabulary": "urn:aauth:vocabulary:mcp",
  "operations": [
    { "tool": "create_calendar_event" },
    { "tool": "modify_calendar_event" }
  ]
}
```

### OpenAPI Vocabulary (`urn:aauth:vocabulary:openapi`) {#openapi-vocabulary}

For resources that expose an HTTP API described by OpenAPI 3.2.1 ([@!OpenAPI]). The discovery endpoint is the OpenAPI specification URL. Agents discover available operations by fetching and parsing the spec.

Each operation entry contains:

- **`operationId`** (REQUIRED). The `operationId` of the Operation Object.

OpenAPI makes `operationId` optional. Every operation a resource exposes through R3 MUST have an `operationId`, which OpenAPI requires to be unique among all operations the document describes. An operation without one is not offered through R3. The rule covers operations under `webhooks` and `callbacks` as it covers those under `paths`, since OpenAPI's uniqueness rule spans all of them. A resource SHOULD NOT change an `operationId` it has advertised. A changed `operationId` names a different operation, which existing grants do not cover.

```json
{
  "vocabulary": "urn:aauth:vocabulary:openapi",
  "operations": [
    { "operationId": "createEvent" },
    { "operationId": "updateEvent" }
  ]
}
```

### gRPC Vocabulary (`urn:aauth:vocabulary:grpc`) {#grpc-vocabulary}

For resources that expose a gRPC server, using gRPC over HTTP2 as of gRPC release 1.84.0 ([@!gRPC]) with services defined in proto3 ([@!Protobuf]). The discovery endpoint is the gRPC server reflection endpoint (supporting `grpc.reflection.v1.ServerReflection`) or a hosted `.proto` file URL.

Each operation entry contains:

- **`method`** (REQUIRED). The fully qualified gRPC method name in the form `package.ServiceName/MethodName`.

```json
{
  "vocabulary": "urn:aauth:vocabulary:grpc",
  "operations": [
    { "method": "calendar.CalendarService/CreateEvent" },
    { "method": "calendar.CalendarService/UpdateEvent" }
  ]
}
```

### GraphQL Vocabulary (`urn:aauth:vocabulary:graphql`) {#graphql-vocabulary}

For resources that expose a GraphQL API, as defined by the September 2025 edition of the GraphQL specification ([@!GraphQL]). The discovery endpoint is the GraphQL endpoint. Agents discover the root operation types and their fields via GraphQL introspection (`__schema` query).

Each operation entry identifies one root field:

- **`type`** (REQUIRED). The root operation type: one of `query`, `mutation`, or `subscription`.
- **`field`** (REQUIRED). The name of a field of that root operation type in the resource's schema.

The resource validates each entry against its schema: `field` MUST be a field of the root operation type that `type` names.

A GraphQL operation the agent executes is identified by its root operation type and every root field it selects, by field name and not by alias, including root fields selected through fragments. One operation can select several root fields. The operation name in the agent's executable document is not an identifier, since it is not part of the schema. An operation matches a claim (#resource-enforcement) only when each root field it selects matches an entry with the same `type`. If any root field matches neither `r3_granted` nor `r3_per_call`, the resource rejects the operation. Otherwise, if any root field matches only `r3_per_call`, the resource handles the operation as a per-call request (#per-call-proposals).

```json
{
  "vocabulary": "urn:aauth:vocabulary:graphql",
  "operations": [
    { "type": "mutation", "field": "createEvent" },
    { "type": "query", "field": "events" }
  ]
}
```

### AsyncAPI Vocabulary (`urn:aauth:vocabulary:asyncapi`) {#asyncapi-vocabulary}

For resources that emit events described by AsyncAPI 3.0.0 ([@!AsyncAPI]). The discovery endpoint is the AsyncAPI specification URL.

Each operation entry contains:

- **`operationId`** (REQUIRED). The operation's key in the root `operations` object of the resource's AsyncAPI document, which AsyncAPI calls the `operationId`. The Operation Object itself has no `operationId` field.
- **`action`** (OPTIONAL). `send` or `receive`. When present, it MUST equal the `action` of that operation in the resource's AsyncAPI document. AsyncAPI states `action` from the perspective of the application the document describes, which is the resource, so an event the resource emits is `send`.

When a resource grants an agent an AsyncAPI subscription operation via R3, the actual subscription registration and event delivery use the AAuth Events protocol ([@?I-D.hardt-aauth-events]). The resource issues a subscription ticket URL in response to the authenticated request; the agent then completes subscription registration using a subscribe token per AAuth Events.

```json
{
  "vocabulary": "urn:aauth:vocabulary:asyncapi",
  "operations": [
    { "operationId": "publishCalendarUpdate", "action": "send" },
    { "operationId": "receiveCalendarEvent", "action": "receive" }
  ]
}
```

### WSDL Vocabulary (`urn:aauth:vocabulary:wsdl`) {#wsdl-vocabulary}

For resources that expose a SOAP web service described by WSDL 1.1 ([@!WSDL]). The discovery endpoint is the WSDL document URL. This vocabulary covers WSDL 1.1 only.

Each operation entry contains:

- **`operation`** (REQUIRED). The `name` of an `operation` in a WSDL `portType`.
- **`service`** (OPTIONAL). The `name` of a WSDL `service`. When present, the entry identifies only operations of a `portType` whose `binding` a `port` of that service references.

WSDL 1.1 does not require operation names to be unique. A `portType` may contain overloaded operations that share a name, and the ports of one service may be bound to port types that each define an operation of the same name. The vocabulary therefore applies only to a WSDL document in which the identifier of each operation the resource offers through R3, `operation` together with `service` where given, identifies exactly one operation. A resource cannot use this vocabulary for any other WSDL document, and MUST NOT advertise it with such a document as the discovery endpoint. The resource rejects an entry whose identifier matches more than one operation.

```json
{
  "vocabulary": "urn:aauth:vocabulary:wsdl",
  "operations": [
    { "operation": "CreateCalendarEvent", "service": "CalendarService" }
  ]
}
```

### OData Vocabulary (`urn:aauth:vocabulary:odata`) {#odata-vocabulary}

For resources that expose an OData service whose model is described in CSDL as defined by OData Version 4.01 ([@!OData-CSDL]). The discovery endpoint is the OData service root URL. Agents discover entity sets, functions, and actions via the `$metadata` document.

Each operation entry contains:

- **`operation`** (REQUIRED). An entity set name, or the namespace-qualified name of a bound action or bound function.
- **`binding`** (REQUIRED for a bound action or function). The type of the operation's binding parameter, as the `Type` attribute of that parameter gives it in `$metadata`, such as `Calendar.Event` or `Collection(Calendar.Event)`. An entry without `binding` names an entity set.
- **`parameters`** (REQUIRED for a bound function). An array of the names of the function's non-binding parameters, in any order. An empty array names a function with none. MUST NOT be present for an entity set or a bound action.
- **`methods`** (OPTIONAL). For an entity set, an array of the HTTP methods covered on requests to the entity set and its entities (e.g., `["GET", "POST"]`). When omitted, the entry covers every method the resource supports for that entity set. MUST NOT be present for a bound action or function.

CSDL allows a bound action or function to be overloaded. Bound action overloads differ in binding parameter type, and bound function overloads in binding parameter type or in the set of non-binding parameter names. An entry's `operation` and `binding`, with `parameters` for a function, therefore select exactly one overload.

An issuer narrowing the grant (#auth-token-extensions) MAY narrow an entity set's `methods` to a subset of the methods the R3 document's entry covers.

```json
{
  "vocabulary": "urn:aauth:vocabulary:odata",
  "operations": [
    { "operation": "Events", "methods": ["GET", "POST", "PATCH"] },
    { "operation": "Calendar.SendCancellation",
      "binding": "Calendar.Event" },
    { "operation": "Calendar.FreeSlots",
      "binding": "Collection(Calendar.Event)",
      "parameters": ["start", "end"] }
  ]
}
```

# Operation Access Annotations {#operation-access-annotations}

An agent cannot read R3 documents (#r3-document-access-restriction), so R3 by itself tells it nothing about what any one operation requires. What the agent can read is the vocabulary — the OpenAPI specification, the MCP server's tool list, the AsyncAPI specification, the OData `$metadata` document — because it has to parse that to make the call at all.

An **operation access annotation** states, in that document and alongside the operation it describes, which credential the operation requires and whether it consumes budget. An agent reading the vocabulary before its first call can then tell which operations the credential it holds already covers, which cost an authorization round trip, and which will stop and wait for a person.

Annotations carry a credential requirement, not a consequence. What an operation *does* — its implications, the data it touches, what cannot be undone — stays in the R3 document, which only the PS and the AS fetch. Publishing the credential an operation needs does not weaken agent opacity (#r3-document-access-restriction).

## Access Mode Annotation {#access-mode-annotation}

The access mode annotation carries one of the `access_mode` values defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol], Resource Metadata) and extended by (#resource-metadata-extensions):

| Value | What the agent presents |
|---|---|
| `agent-token` | Its agent token — identity only |
| `person-token` | A person token from its PS |
| `auth-token` | An auth token obtained from its PS with a resource token |
| `per-call` | An auth token obtained for that one call, from a per-call proposal (#per-call-proposals) |

`session-token` MUST NOT appear in an annotation. R3 grants travel in auth tokens, and a session token is the resource's own credential and carries none ([@!I-D.hardt-oauth-aauth-protocol], AAuth-Access Response Header), so R3 has nothing to annotate for such an operation.

The first three values are ordered by increasing requirement, and a credential satisfying a later one satisfies an earlier one. An agent holding an auth token for a resource presents it on every request there ([@!I-D.hardt-oauth-aauth-protocol], Auth Token Usage), and a resource issues the resource token that an auth token is obtained with only after verifying a person token or an earlier auth token ([@!I-D.hardt-oauth-aauth-protocol], Resource Token), so every auth token follows from a person token the resource verified. An agent holding an auth token may therefore call that resource's `person-token` and `agent-token` operations without obtaining anything further. An `agent-token` operation is satisfied this way only where the resource does not decide on the agent identifier, which no person token or auth token carries ([@!I-D.hardt-oauth-aauth-protocol], Why No Agent Identifier Reaches a Resource). Where it does, the resource answers `requirement=agent-token` ([@!I-D.hardt-oauth-aauth-protocol], Agent Token Required), and the agent presents its agent token for that call.

`per-call` is not a fourth rung on that ladder. It says that no credential held in advance is sufficient: the resource challenges every invocation, builds a proposal from that call's parameters, and the grant that results is consumed by that one call. An agent planning unattended work uses `per-call` to identify the operations that will block on a person.

## Budget Annotation {#budget-annotation}

The budget annotation is a boolean. `true` means invoking this operation draws down a budget ([@?I-D.hardt-aauth-budgets]), and an agent intending to call it states a ceiling in its authorization endpoint request.

The annotation names no unit and no amount. The resource sets `unit` and `decimals` when it mints the resource token, by which point it has seen the agent's `r3_operations` request and knows which of its operations are in play. Any amount the agent proposes is narrowed by the resource, the PS, and the AS in turn.

A budget is carried in the `budget` claim of an auth token, so an annotated operation requires at least an auth token. Where the access mode annotation is absent, a budget annotation of `true` implies `auth-token` rather than the resource-wide `access_mode`. A resource MUST NOT combine a budget annotation of `true` with an access mode of `agent-token` or `person-token`; an agent encountering that combination MUST treat the operation as `auth-token`.

## Applying Annotations {#applying-annotations}

**Annotations are sparse.** An operation with no access mode annotation takes the resource's `access_mode`. A resource whose operations all work the same way annotates nothing.

**An annotation replaces the default rather than intersecting with it.** A `person-token` annotation on a resource declaring `access_mode: auth-token` lowers the requirement for that operation. This is what lets a metered resource serve balance and history calls without an authorization round trip.

**Annotations are advisory.** As with `access_mode` itself ([@!I-D.hardt-oauth-aauth-protocol], Resource Metadata), a resource MAY return any `AAuth-Requirement` at runtime regardless of what it published. An agent MUST be prepared for any operation to answer `401` or `202` with an `AAuth-Requirement`, including one annotated as needing no more than the agent already holds. Annotations let an agent plan; the runtime requirement is authoritative.

**Annotations are not an enforcement surface.** A resource enforces `r3_granted` and `r3_per_call` from the auth token (#resource-enforcement). An annotation is a published expectation about what an operation needs, and a resource MUST NOT rely on an agent having read one.

## Vocabulary Encodings {#vocabulary-encodings}

Each vocabulary encodes the two annotations using its own format's extension mechanism, on the definition of the operation:

| Vocabulary | Location | Access mode | Budget |
|---|---|---|---|
| MCP | `_meta` of the Tool | `aauth.dev/access-mode` | `aauth.dev/budget` |
| OpenAPI | Operation Object | `x-aauth-access-mode` | `x-aauth-budget` |
| AsyncAPI | Operation Object | `x-aauth-access-mode` | `x-aauth-budget` |
| OData | `Annotation` in `$metadata` | `AAuth.AccessMode` | `AAuth.Budget` |

OpenAPI, using a specification extension on the Operation Object:

```json
"/datasets/{id}/purchase": {
  "post": {
    "operationId": "purchaseDataset",
    "x-aauth-access-mode": "per-call",
    "x-aauth-budget": true
  }
}
```

MCP, using `_meta` on the tool with a prefix per that specification's convention:

```json
{
  "name": "purchase_dataset",
  "_meta": {
    "aauth.dev/access-mode": "per-call",
    "aauth.dev/budget": true
  }
}
```

The OpenAPI encoding deliberately does not use the Operation Object's `security` field. AAuth does not correspond to any OpenAPI security scheme type, and tooling acting on a misdeclared scheme would do the wrong thing, where an unrecognized `x-` extension is ignored.

OData, using two terms declared in a vocabulary whose namespace is `dev.aauth.R3.V1` ([@!OData-CSDL]):

```xml
<edmx:Edmx xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx"
           Version="4.0">
  <edmx:DataServices>
    <Schema xmlns="http://docs.oasis-open.org/odata/ns/edm"
            Namespace="dev.aauth.R3.V1" Alias="AAuth">
      <Term Name="AccessMode" Type="Edm.String"
            AppliesTo="EntitySet Action Function"/>
      <Term Name="Budget" Type="Edm.Boolean" DefaultValue="true"
            AppliesTo="EntitySet Action Function"/>
    </Schema>
  </edmx:DataServices>
</edmx:Edmx>
```

`AccessMode` is a string carrying one of the values in (#access-mode-annotation). `Budget` is a boolean, and an `Annotation` naming it without a value is `true`, the term's `DefaultValue`. Each is applied to the entity set, bound action, or bound function the R3 operation identifier names (#odata-vocabulary). A `$metadata` document brings the terms into scope with an `edmx:Include` naming the namespace. The alias `AAuth` used in this document is the one the vocabulary declares; a `$metadata` document chooses its own alias in `edmx:Include`, so a client identifies the terms by namespace.

## Vocabularies Without an Encoding {#no-annotation-encoding}

This document defines no encoding for three vocabularies:

- **gRPC.** Custom options survive in descriptors but are interpretable only by a caller that already holds the extension definition, so server reflection does not deliver them to a generic agent.
- **GraphQL.** Standard introspection returns directive *definitions*, not the directives applied to schema elements, so an agent using the discovery mechanism cannot see an annotation placed as a directive.
- **WSDL.** No encoding is defined.

A resource using one of these advertises what it expects through the resource-wide `access_mode` and relies on `AAuth-Requirement` for anything more specific. Nothing else in R3 depends on annotations being present.

# Authorization Endpoint Extensions {#authorization-endpoint-extensions}

R3 extends the authorization endpoint defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) with an `r3_operations` request parameter. When an agent wants to declare intended operations using a resource's vocabulary, it includes `r3_operations` in the authorization endpoint request body.

## Request

The agent sends `r3_operations` in the authorization endpoint request, presenting a person token in `Signature-Key` as the protocol requires there ([@!I-D.hardt-oauth-aauth-protocol], Authorization Endpoint):

```http
POST /authorize HTTP/1.1
Host: calendar.example.com
Content-Type: application/json
Signature-Input: sig=("@method" "@authority" "@path" "signature-key");created=1741824000
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtcGVyc29uK2p3dCJ9..."

{
  "r3_operations": {
    "vocabulary": "urn:aauth:vocabulary:openapi",
    "operations": [
      { "operationId": "createEvent" },
      { "operationId": "updateEvent" }
    ]
  }
}
```

**`r3_operations`** (OPTIONAL). An object containing:

- **`vocabulary`** (REQUIRED). A URI identifying the vocabulary. MUST be supported by the resource as advertised in `r3_vocabularies`.
- **`operations`** (REQUIRED). An array of operation requests. Structure is vocabulary-specific; see (#mcp-vocabulary) through (#odata-vocabulary).

An agent MAY send `r3_operations` in place of `scope` at the authorization endpoint, as R3 claims may replace `scope` in the resource token ([@!I-D.hardt-oauth-aauth-protocol], Resource Token Structure).

When `r3_operations` is present, the resource maps the declared operations to an appropriate R3 document and includes `r3_uri` and `r3_s256` in the resource token. When `r3_operations` is absent, the resource MAY still include R3 claims in the resource token based on its own policy.

## Response

The resource returns a resource token as defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]), extended with R3 claims:

```json
{
  "resource_token": "eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtcmVzb3VyY2Urand0In0..."
}
```

The resource token contains `r3_uri` and `r3_s256` identifying the R3 document that covers the requested operations. The resource's internal mapping from operations to R3 documents is opaque to the agent.

## Operations Spanning Multiple Definitions {#operations-spanning-definitions}

A resource MAY organize its authorization definitions into multiple R3 documents internally — for example, one document per scope or operation group. A single resource token carries exactly one `r3_uri`/`r3_s256` pair, and the resulting auth token therefore pins exactly one R3 document.

When an agent's `r3_operations` request includes operations that the resource maps to more than one of its internal definitions, the resource MUST compose a single R3 document that covers all of the requested operations and reference that composed document in the resource token:

- **`operations`** is the union of the requested operations, expressed in the request's vocabulary.
- **`display`** describes the combined access. The resource MAY merge the `display` sections of the underlying definitions (for example, concatenating `implications` and unioning `data_accessed`) or author a purpose-built summary for the combination.

The composed document is served at a fresh content-addressed `r3_uri` exactly like any other R3 document (see (#content-addressing)): the resource builds it on the fly and persists the serialized bytes so the hash remains stable across the AS and PS fetches. Because R3 documents are content-addressed, an identical combination of operations reduces to the same hash and MAY be cached and reused across requests.

This composition is opaque to the agent. The agent sees one `r3_uri`/`r3_s256` in the resource token regardless of how many internal definitions the requested operations were drawn from, and the auth token's `r3_granted` and `r3_per_call` claims express the granted operations against that single composed document.

# R3 Document {#r3-document}

An R3 document is a JSON object published by the resource at a URI. It describes the authorization semantics for a class of access: what operations are covered (in vocabulary format), what the access means in human terms, and what consequences it carries.

The document MUST be served over HTTPS. The resource MUST require a valid HTTP Message Signature on requests to R3 document URIs, and MUST reject requests not signed by the AS or the PS entitled to that document (#r3-document-access-restriction). Agents cannot fetch R3 documents.

```json
{
  "vocabulary": "urn:aauth:vocabulary:mcp",
  "operations": [
    { "tool": "create_calendar_event" },
    { "tool": "modify_calendar_event" }
  ],
  "account": "dick@example.com",
  "display": {
    "summary": "Create and modify events on your work calendar (dick@example.com)",
    "implications": "Meetings can be scheduled or rescheduled. Existing events can be modified.",
    "data_accessed": "Event titles, times, attendees, and descriptions in the work calendar",
    "irreversible": "Sent meeting invitations cannot be unsent"
  }
}
```

## Fields

**`vocabulary`** (REQUIRED). The vocabulary URI identifying how operations are expressed. MUST match one of the vocabularies the resource advertises in `r3_vocabularies`.

**`operations`** (REQUIRED). An array of operations covered by this R3 document, using the vocabulary-specific structure defined in (#mcp-vocabulary) through (#odata-vocabulary). This is the same format used in the agent's `r3_operations` request and in the auth token's `r3_granted` and `r3_per_call` claims.

**`account`** (OPTIONAL). Present when the authorization endpoint request carried an `account` parameter ([@!I-D.hardt-oauth-aauth-protocol], Account Binding), carrying that same value. It identifies which account at the resource this authorization covers.

When `account` is present, the `display` section SHOULD name the account in terms the person recognises. The value itself is an identifier in the resource's namespace and may be opaque — a numeric company id, a workspace key — so a consent screen rendering it verbatim tells the person nothing about which of their accounts is being authorized. The resource holds the human-readable name and `display` is where it belongs; a PS renders `display` and is not expected to interpret `account`.

**`display`** (RECOMMENDED). Human-readable descriptions of the consequences of granting this access. The resource describes what *it* does, not what the agent intends:

- `summary` (REQUIRED if `display` present). A short plain-language description suitable for a consent screen.
- `implications` (OPTIONAL). Side effects of granting this access: emails sent, records modified, costs incurred.
- `data_accessed` (OPTIONAL). What data becomes visible to the caller.
- `irreversible` (OPTIONAL). Plain-language description of actions that cannot be undone.

## Content Addressing {#content-addressing}

The R3 hash (`r3_s256`) is computed as the SHA-256 hash of the bytes of the R3 document as served by the resource, base64url-encoded without padding.

The resource's serialization is the document. There is no canonicalization step — verifiers hash the bytes received over the wire, not a normalized form. Resources MUST serialize the R3 document once and serve those exact bytes verbatim on every request for the same `r3_uri`. Re-serialization between hash computation and serving (e.g. middleware that parses and re-stringifies JSON, CDN minification, response framework helpers that reorder keys) will produce different bytes and break hash verification. Resources that build R3 documents on the fly SHOULD persist the serialized bytes (e.g. in a key-value store keyed by `r3_uri` or `r3_s256`) rather than re-build the document per request.

The `r3_s256` hash is the document's identity, not the URI. The AS caches documents by hash. If a resource updates the document at the same URI, existing auth tokens still reference the previous hash (which the AS has cached). New resource tokens reference the new hash. This enables:

- **Infinite caching by the AS.** A document that verifies against its hash need never be re-fetched.
- **Audit records.** An auth token carrying `r3_s256` identifies the exact authorization semantics that were approved, regardless of subsequent changes at the same URI.

Verifying such a record later needs the bytes that were hashed. Either of two things is enough: a retained copy of the document, or an `r3_uri` whose bytes never change, for example because the resource serves each revision at a new URI. Without either, `r3_s256` still names the approved document, but nothing remains to check it against.

## Resource Token Extensions

R3 extends the resource token defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) (a JWT with `typ: aa-resource+jwt`) with two additional payload claims. When a resource includes R3 information, it MUST include both.

The base claims are those of Resource Token Structure in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) and are not restated here. Note that `aud` is the PS URL in three-party access and the AS URL in four-party access, and that on a per-call challenge `presented_jti` names the auth token the request carried.

R3 extension claims:
- **`r3_uri`** (REQUIRED for R3): The URI where the AS and the PS fetch the R3 document, with a signed request (#r3-document-access-restriction).
- **`r3_s256`** (REQUIRED for R3): The SHA-256 hash of the R3 document at `r3_uri`, base64url-encoded without padding.

```json
{
  "typ": "aa-resource+jwt",
  "alg": "Ed25519",
  "kid": "resource-key-1"
}
```

```json
{
  "iss": "https://calendar.example.com",
  "dwk": "aauth-resource.json",
  "aud": "https://as.example.com",
  "jti": "rt-8f3a2b",
  "ps": "https://ps.example",
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "presented_jti": "pt-3ab910",
  "agent_jkt": "NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs",
  "r3_uri": "https://calendar.example.com/r3/a1b2c3d4",
  "r3_s256": "aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789abcd",
  "iat": 1741824000,
  "exp": 1741824300
}
```

Resource tokens MAY include both `scope` (as defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol])) and R3 claims. When both are present, the auth token's issuer MUST enforce both independently.

# R3 Processing {#r3-processing}

The PS and the issuer of the auth token fetch R3 documents, for different purposes:

- **The PS** fetches R3 to present the `display` section to the user during consent — summary, implications, data accessed, irreversibility. The PS uses this information to determine whether the request fits the mission scope and to obtain informed user consent. `display` is resource-asserted content, which the PS visually distinguishes from the agent's `justification` ([@!I-D.hardt-oauth-aauth-protocol], Consent Presentation).
- **The issuer** fetches R3 to evaluate `operations` for policy decisions and to populate `r3_granted` and `r3_per_call` in the auth token.

The issuer is the AS in four-party access and the PS in three-party access ([@!I-D.hardt-oauth-aauth-protocol], PS Authorization Access (Three-Party)), where the PS fetches for both purposes. Each verifies `r3_s256` against the fetched document independently, and because R3 documents are content-addressed, each can cache aggressively by hash.

## Issuer Processing

When the issuer of the auth token receives a resource token containing `r3_uri` and `r3_s256`, it MUST:

1. Verify the resource token, and the `presented_token` sent with it, per ([@!I-D.hardt-oauth-aauth-protocol], Resource Token Verification).
2. Fetch the R3 document at `r3_uri`. The issuer MAY use a cached copy if the cache entry was stored with the same `r3_s256` value.
3. Compute the SHA-256 hash of the bytes received and compare it to `r3_s256`. If the hashes do not match, the issuer MUST reject the resource token.
4. Record `r3_uri` and `r3_s256` in its audit log alongside the token issuance event, the timestamp, `ps` and `sub` from the resource token, `agent_jkt` from the resource token, and the agent identifier.
5. Use the `operations` section for policy evaluation.
6. Include `r3_uri`, `r3_s256`, `r3_granted`, and (if applicable) `r3_per_call` in the issued auth token.

The agent identifier in step 4 does not come from the resource token. No token a resource issues carries one ([@!I-D.hardt-oauth-aauth-protocol], Why No Agent Identifier Reaches a Resource): the resource token binds to the agent's key through `agent_jkt` and names the person through `ps` and `sub`. The issuer takes the agent identifier from the `sub` of an agent token. In three-party access that is the agent token that signed the token request ([@!I-D.hardt-oauth-aauth-protocol], Auth Token Request). In four-party access it is the `agent_token` the PS is REQUIRED to send alongside the resource token ([@!I-D.hardt-oauth-aauth-protocol], PS-to-AS Token Request); the PS is the only caller of an AS token endpoint ([@!I-D.hardt-oauth-aauth-protocol], PS-AS Federation), so the AS always has one. Where the request also carries a `subagent_token`, that token's `sub` is the agent the auth token is bound to and is the identifier the issuer records; the other agent token's `sub` is its parent, and an issuer that distinguishes them SHOULD record both.

## Auth Token Delivery {#r3-auth-token-delivery}

In four-party access the PS verifies the AS's auth token before returning it to the agent ([@!I-D.hardt-oauth-aauth-protocol], Auth Token Delivery). When the token carries R3 claims, the PS also verifies that its `r3_uri` and `r3_s256` equal those of the resource token the PS sent, and that every operation in `r3_granted` and `r3_per_call` appears in the `operations` of that R3 document. An OData entity set entry appears there when the document's entry for that entity set covers every method the token's entry covers (#odata-vocabulary). An auth token that fails either check fails delivery verification, and the PS returns `as_unreachable` ([@!I-D.hardt-oauth-aauth-protocol], Token Endpoint Error Codes).

## Caching

The issuer is not required to retain R3 documents beyond their immediate use in token issuance. Its audit log records `r3_uri` and `r3_s256`, which identify the document. Checking the document later needs its bytes (#content-addressing).

# Auth Token Extensions

R3 extends the auth token defined in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) (a JWT with `typ: aa-auth+jwt`) with claims for audit provenance and vocabulary-based grants. The resource can enforce authorization directly from these claims.

The base claims are those of Auth Token Structure in AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]) and are not restated here. The issuer is the AS in four-party access and the PS in three-party access (#r3-processing). An auth token carries no agent identifier; `cnf` binds it to one key, and the resource enforces against `sub` and the R3 claims below.

R3 extension claims:
- **`r3_uri`** (REQUIRED for R3): The URI of the R3 document that was in effect at approval time.
- **`r3_s256`** (REQUIRED for R3): The SHA-256 hash of that R3 document.
- **`r3_granted`** (REQUIRED for R3): Operations the issuer fully authorized. The resource serves these immediately.
- **`r3_per_call`** (OPTIONAL): Operations authorized in principle but requiring per-call approval based on the specific parameters the agent provides.

```json
{
  "typ": "aa-auth+jwt",
  "alg": "Ed25519",
  "kid": "as-key-1"
}
```

```json
{
  "iss": "https://as.example.com",
  "dwk": "aauth-access.json",
  "aud": "https://calendar.example.com",
  "jti": "at-9d4c1e",
  "ps": "https://ps.example",
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "cnf": { "jwk": { "kty": "OKP", "crv": "Ed25519",
                    "x": "NzbLsXh8uDCcd...", "alg": "Ed25519" } },
  "r3_uri": "https://calendar.example.com/r3/a1b2c3d4",
  "r3_s256": "aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789abcd",
  "r3_granted": {
    "vocabulary": "urn:aauth:vocabulary:mcp",
    "operations": [
      { "tool": "list_calendar_events" },
      { "tool": "modify_calendar_event" }
    ]
  },
  "r3_per_call": {
    "vocabulary": "urn:aauth:vocabulary:mcp",
    "operations": [
      { "tool": "create_calendar_event" }
    ]
  },
  "iat": 1741824000,
  "exp": 1741824900
}
```

**`r3_uri`** and **`r3_s256`** provide audit provenance: a record of which R3 document was in effect at approval time, verifiable for as long as that document's bytes can be obtained (#content-addressing).

**`r3_granted`** and **`r3_per_call`** use the same vocabulary-specific operation format as the R3 document's `operations` field and the agent's `r3_operations` request:

- **`vocabulary`** (REQUIRED). The vocabulary URI.
- **`operations`** (REQUIRED). An array of operations using the vocabulary-specific structure. The issuer MAY narrow the grant to fewer operations than defined in the R3 document, and for an OData entity set to a subset of the methods the R3 document's entry covers (#odata-vocabulary).

The distinction: `r3_granted` operations are fully authorized and the resource serves them. `r3_per_call` operations require the resource to challenge when the agent actually calls. On the challenge the resource builds a **per-call proposal** (#per-call-proposals) — a content-addressed document carrying the specific parameters of the call — and the issuer evaluates those concrete parameters before issuing a per-call auth token.

## Resource Enforcement {#resource-enforcement}

The resource matches each incoming API call against the auth token claims:

1. **Match in `r3_granted`**: serve the request.
2. **Match in `r3_per_call`**: build a per-call proposal (#per-call-proposals) and return `AAuth-Requirement` with a resource token referencing it. The issuer evaluates the specific call against the proposed parameters.
3. **No match**: reject the request.

No token introspection or R3 document fetch is needed at enforcement time. The resource uses the vocabulary it already understands.

When `r3_operations` was not used (the agent received the resource token in a challenge rather than from the authorization endpoint), the issuer populates `r3_granted` and `r3_per_call` based on the operations defined in the R3 document and its own policy. The issuer decides which operations to grant outright and which to make per-call.

# Per-Call Proposals {#per-call-proposals}

An `r3_per_call` operation is authorized in principle but not for any specific call: the consequences depend on the concrete parameters the agent supplies (who the email is addressed to, how large the payment is, which record is deleted). When the agent invokes such an operation, the resource challenges the call and the issuer re-evaluates it against those parameters before issuing a per-call auth token.

A **per-call proposal** is the document that carries the specifics of that one pending call. It is an R3 document scoped to a single invocation: same structure, same content-addressing (#content-addressing), and the same AS/PS-only fetch restriction as a class R3 document. Reusing content-addressing keeps tokens small — they carry only the `r3_uri`/`r3_s256` reference, never the parameters — and binds the eventual approval to the exact call that was proposed.

## Proposal Document {#proposal-document}

In addition to the R3 document fields (#r3-document), a per-call proposal carries:

**`operations`** (REQUIRED). The single `r3_per_call` operation being invoked, in the resource's vocabulary.

**`parameters`** (REQUIRED). The concrete parameters of the call, machine-readable, for the issuer to evaluate and the resource to bind. A large or sensitive value MAY be represented by a digest object in place of the inline value:

- `s256` (REQUIRED). `BASE64URL(SHA-256(value-bytes))` of the parameter value as it will be presented at call time.
- `excerpt` (OPTIONAL). A short, human-readable excerpt of the value for display.
- `media_type` (OPTIONAL). The media type of the value.

**`result`** (OPTIONAL). What the resource holds, present only when the resource has already run the operation and is seeking approval to release the result to the agent (#release-gating). Its absence means the call has not run and the approval is for execution.

Its members are resource-defined. They describe the result in terms the issuer can evaluate and the PS can act on — how many records came back, which categories of data they hold — and they are what a later request from the same agent is judged against (#release-gating). The result itself is not carried, and the prose a person reads belongs in `display`, as it does for any other proposal.

**`display`** (RECOMMENDED). Per-call human context for the user's approval decision. In addition to the structured fields defined in (#r3-document), a proposal's `display` MAY include a `detail` Markdown string. The following sections are RECOMMENDED as a convention (not normative requirements): `## Action`, `## To` / `## Recipient`, `## Details`, `## Content` (excerpt), `## Irreversible`.

```json
{
  "vocabulary": "urn:aauth:vocabulary:mcp",
  "operations": [ { "tool": "send_email" } ],
  "parameters": {
    "to": "mom@example.com",
    "subject": "Dinner Sunday?",
    "body": { "s256": "aBcD…", "excerpt": "Hi Mom, are you free…", "media_type": "text/plain" }
  },
  "display": {
    "summary": "Send an email as you",
    "detail": "## Action\nSend an email\n\n## To\nmom@example.com\n\n## Details\nSubject: Dinner Sunday?\n\n## Content\nHi Mom, are you free…"
  }
}
```

## Flow {#per-call-flow}

1. **Per-call challenge.** The agent invokes an `r3_per_call` operation. The resource builds the proposal, persists it keyed by its `r3_s256`, and returns `AAuth-Requirement` with a resource token whose `r3_uri`/`r3_s256` reference the proposal — either as a `401` the agent retries, or as a `202 Accepted` deferred delivery that holds the invocation ([@!I-D.hardt-oauth-aauth-protocol], Deferred Delivery). A resource that can hold the invocation SHOULD use `202`: the parameters never leave its hands, so the verification in step 3 disappears and the agent never reconstructs the call. The token carries only the reference, not the parameters.
2. **Approval.** The agent sends the resource token to its PS as for any challenge, with the auth token it presented on the call as `presented_token` ([@!I-D.hardt-oauth-aauth-protocol], Auth Token Request). The issuer fetches the proposal and evaluates `parameters` per policy; the PS renders `display` for user consent. On approval, the per-call auth token the issuer returns echoes the proposal's `r3_uri`/`r3_s256` and lists the now-approved operation in `r3_granted`. It expires no later than the auth token presented on the call ([@!I-D.hardt-oauth-aauth-protocol], Auth Token Structure).
3. **Enforced completion.** Under `202`, the resource executes the held call when a valid per-call auth token arrives at the pending URL; there are no parameters to verify, because the agent never re-sends the call. Under `401`, the agent retries the actual call with the per-call auth token, and the resource recovers the proposal from its store via `r3_s256` and MUST verify that the agent's actual parameters match the approved proposal: inline parameter values MUST be compared structurally (JSON value equality — member order and insignificant whitespace do not affect the result), and for any parameter represented as a digest the resource MUST verify that `BASE64URL(SHA-256(presented-value))` equals the stored `s256`, so the agent MUST present those values byte-identically. If anything differs, the resource MUST reject the call. An approval to email one recipient cannot be replayed against another.
4. **Single use.** The grant is consumed by the call it approved, on either delivery. A resource MUST NOT execute more than one invocation under one per-call auth token: under `202`, completion consumes the pending record; under `401`, the resource MUST mark the stored proposal consumed when it executes the call. A repeated presentation of the same per-call auth token is answered from the retained result, keyed by the auth token's `jti`, per the Deferred Delivery rules of AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]). Under `202`, the pending URL answers from that record, not with `410 Gone`, until the retention ends ([@!I-D.hardt-oauth-aauth-protocol], Pending URL Security).

A per-call approval can take longer than the auth token the agent presented on the call has left to live, and the per-call auth token cannot outlive it (step 2). If that auth token expires before the person approves, the PS answers `expired_presented_token` ([@!I-D.hardt-oauth-aauth-protocol], Token Endpoint Error Codes). The agent then refreshes top down ([@!I-D.hardt-oauth-aauth-protocol], Expiry and the Refresh Margin) and resubmits the call, which the resource challenges again against the agent's new auth token. The PS SHOULD apply the approval it already recorded rather than ask the person again ([@!I-D.hardt-oauth-aauth-protocol], Resource Token Structure). Under `202` delivery, the held invocation is re-requested: the agent sends the call again rather than polling the original pending URL.

## Large and Sensitive Payloads {#large-and-sensitive-payloads}

Representing a parameter as a digest keeps large or sensitive payloads out of every token and away from the PS: only the `s256` and a short `excerpt` appear in the proposal. The full bytes travel directly from the agent to the resource at call time, where the resource verifies them against the digest. This is also a privacy control — the resource chooses what the PS (and through it, the user-facing surface) sees versus what stays between the agent and the resource.

Whether the AS or PS additionally *machine-evaluates* `parameters` (for example, auto-denying a payment over a threshold) or treats the proposal as display-for-human-consent only is deployment policy. The parameters are present in the proposal either way, so machine policy can be layered on without a format change.

## Approving Release Rather Than Execution {#release-gating}

For an operation with no side effects, nothing irreversible has happened when the resource runs it. What needs authorization is not the execution but the release of the result to the agent. A resource holding the invocation under the `202` deferred delivery is already choosing when the call runs; holding it after execution rather than before is invisible on the wire, and the agent's flow is unchanged. The `access_mode` remains `per-call`. This is a different thing for the resource to put in the proposal, not a different mode.

Two things follow from executing first.

The proposal can describe the actual result rather than infer consequence from the parameters. The resource already knows what the agent cannot — whether the table holds ten records or ten million — and executing generalizes that from what the target is to what this call returns. How many rows came back, which categories of field are present, and whether the result contains material the resource considers sensitive are not derivable from the query text. The person is told what will actually be disclosed.

There is no drift. The result is fixed at the moment of execution, so the approval covers bytes that already exist. Under `401` the comparison in step 3 of the flow (#per-call-flow) has nothing to compare, and the parameter-substitution concern that step exists to address does not arise.

When the resource has executed the operation before seeking approval, `display` MUST state that the operation has run and that what is being approved is release of its result. Approving execution and approving disclosure of a computed result are different decisions, and a person who approves believing they are gating execution has been misled about what their approval controls.

A resource MUST NOT execute before approval where the execution is itself the audited, metered, or billed event. Where running the operation is what an access-logging regime records, what a rate limit or meter counts, or what triggers a call to another party, the execution has consequences of its own and the approval MUST precede it. The test is whether anything outside the result changes when the call runs.

The resource decides what of the result it puts in the proposal and what it releases. It may have its own reason to withhold or redact — the result contains personal data, or material the resource has determined this person or this agent should not receive — and the per-call proposal is where it says so, through what it puts in `result` and `display` and what it then releases. The PS and the AS see only what the resource chose to put in the proposal. This is the privacy control already stated for parameter digests (#large-and-sensitive-payloads), applied on the output side, and it is why the release decision belongs to the resource rather than being derivable by the issuer from the parameters.

```json
{
  "vocabulary": "urn:aauth:vocabulary:openapi",
  "operations": [ { "operationId": "runQuery" } ],
  "parameters": { "query": "SELECT * FROM employees WHERE department = 'Engineering'" },
  "result": {
    "records": 214,
    "contains": ["national_id", "compensation", "home_address"]
  },
  "display": {
    "summary": "Release the result of a query over employee records",
    "data_accessed": "214 employee records, including national identifiers, compensation, and home addresses",
    "detail": "## Action\nThis query has already run. What you are approving is release of its result to the agent.\n\n## Details\n214 rows. The query selected every column, so the result carries national identifiers, compensation, and home addresses, none of which the query text names."
  }
}
```

What `result` says also outlives the release decision. A person approving release learns what the agent is about to hold, and so does the PS: an agent granted a result carrying national identifiers is an agent that now holds them, and the PS evaluates its next token request in that knowledge. A PS MAY approve release into a mission and refuse the agent's subsequent request to send the same data to another resource. The PS is the only party positioned to make that judgment — it sees every request the agent makes across resources, where each resource sees only its own — and `result` is what gives it something to judge. This document defines no vocabulary for the members a resource states and requires no PS to act on them. The decision is governance, made against the mission ([@!I-D.hardt-oauth-aauth-protocol]), not enforcement at the resource.

A call whose execution is metered or billed is not a candidate for release gating: the rule above requires approval to precede it. Where a resource meters something other than execution and the person declines release, whether that call draws down a budget is the resource's metering policy, as it is for a failed call (AAuth Budgets [@?I-D.hardt-aauth-budgets], Failed Calls); whatever it meters, its record and counters MUST reflect.

# Security Considerations

## R3 Document Access Restriction {#r3-document-access-restriction}

A party fetching `r3_uri` MUST sign the request with an HTTP Message Signature as a server in its own right, under the `jwks_uri` scheme with `id` set to its `issuer` ([@!I-D.hardt-oauth-aauth-protocol], Keying Material). The resource MUST verify the signature and MUST reject any request whose signer, identified by `id`, is not a party entitled to that document. Two parties are:

- the AS named in the `aud` of a resource token carrying that `r3_uri`; and
- the PS named in the `ps` claim of that resource token: the issuer of the person token the resource verified before issuing it, or on a step-up or per-call challenge the `ps` of the auth token it verified ([@!I-D.hardt-oauth-aauth-protocol], Resource Token Structure).

In three-party access these are the same party — `aud` is the PS. In four-party access both fetch, and for different reasons: the AS reads `operations` to evaluate policy, the PS reads `display` to render consent (#r3-processing). Any other signer MUST be rejected.

Agent opacity — the agent carries the hash of a document it cannot read — depends entirely on this restriction. A resource that does not require the signature, or that accepts signatures from other keys, lets an agent follow the `r3_uri` in its resource token and read the document. Implementations SHOULD verify the restriction during deployment testing.

## Hash Verification

A party that fetches an R3 document MUST verify `r3_s256` against it before using it. Failure to verify allows a resource to serve different content than what was hashed in the resource token.

## Audit Log Integrity

The issuer MUST write audit log entries atomically with token issuance. An auth token issued without a corresponding audit log entry creates an undetectable gap in the observability record. Implementations SHOULD use transactional writes or equivalent mechanisms.

## Operation Validation

For all vocabularies, the resource MUST validate declared operations against its authoritative definition (MCP tool list, OpenAPI spec, `.proto` file, GraphQL schema, AsyncAPI spec, WSDL document, or OData `$metadata`) before issuing a resource token.

## Operation Access Annotations Are Not Authorization {#annotations-not-authorization}

An operation access annotation (#operation-access-annotations) is published in a document any agent can fetch, and it is a statement of expectation, not a grant. A resource MUST NOT treat the presence of an annotation as evidence of anything about the caller, and MUST enforce every request against the credential actually presented and the claims it carries. An agent that has read an annotation has learned only what the resource expects to ask for.

The converse also holds. Annotations reveal which of a resource's operations are gated and which are metered. That is the information the mechanism exists to publish, and a resource unwilling to disclose its authorization posture per operation omits the annotations and challenges at runtime instead.

## Grant Enforcement

Resources MUST enforce `r3_granted` and `r3_per_call` claims in auth tokens. Operations in `r3_granted` define fully authorized access. Operations in `r3_per_call` MUST trigger an `AAuth-Requirement` before being served. The resource MUST reject API calls that do not match an operation in either claim.

# IANA Considerations

## JWT Claims Registration

This document requests registration of the following JWT claims in the IANA JSON Web Token Claims registry:

| Claim Name | Claim Description | Change Controller | Reference |
|---|---|---|---|
| `r3_uri` | R3 document URI | IETF | This document |
| `r3_s256` | R3 document SHA-256 hash | IETF | This document |
| `r3_granted` | Fully authorized operations in vocabulary format | IETF | This document |
| `r3_per_call` | Operations authorized in principle, requiring approval of each call | IETF | This document |

## AAuth Access Mode Value Registration

This document requests registration of the following value in the AAuth Access Mode Value Registry established by AAuth Protocol ([@!I-D.hardt-oauth-aauth-protocol]):

| Value | Description | Reference |
|-------|-------------|-----------|
| `per-call` | The resource authorizes each invocation individually against that call's parameters | This document |

## R3 Vocabulary Registry

This specification establishes the AAuth R3 Vocabulary Registry. The initial contents are:

| Vocabulary URI | Interface Type | Reference |
|----------------|---------------|-----------|
| `urn:aauth:vocabulary:mcp` | MCP server | This document |
| `urn:aauth:vocabulary:openapi` | HTTP/REST | This document |
| `urn:aauth:vocabulary:grpc` | gRPC | This document |
| `urn:aauth:vocabulary:graphql` | GraphQL | This document |
| `urn:aauth:vocabulary:asyncapi` | Event-driven | This document |
| `urn:aauth:vocabulary:wsdl` | SOAP/WSDL | This document |
| `urn:aauth:vocabulary:odata` | OData | This document |

New values may be registered following the Specification Required policy ([@!RFC8126], Section 4.6).

### Designated Expert Instructions

Registration requests for the AAuth R3 Vocabulary Registry are evaluated by a designated expert appointed by the IESG. Registration requests should be sent to IANA, which will forward them to the designated expert. The expert is expected to respond within two weeks. Denials should include an explanation and, if applicable, suggestions for how the request could be revised to be successful.

A registration request must include the proposed vocabulary URI, the interface type it describes, and a reference to the specification defining it. The designated expert should verify that:

- The vocabulary URI follows the `urn:aauth:vocabulary:<name>` pattern, where `<name>` is a lowercase token using only lowercase letters, digits, and hyphen, and is not confusingly similar to an existing entry.
- The referenced specification is stable and freely available, and defines how operation identifiers are derived from the interface description in sufficient detail that independent implementations produce the same identifiers for the same interface.
- The vocabulary covers an interface type not already served by an existing entry, or provides clear justification for an alternative vocabulary for an existing interface type.

# Implementation Status

*Note: This section is to be removed before publishing as an RFC.*

This section records the status of known implementations of the protocol defined by this specification at the time of posting of this Internet-Draft, and is based on a proposal described in [@RFC7942]. The description of implementations in this section is intended to assist the IETF in its decision processes in progressing drafts to RFCs.

There are currently no known implementations.

# Document History

*Note: This section is to be removed before publishing as an RFC.*

Everything under `draft-hardt-aauth-r3-00` is a change to the editor's copy, made while the design was being explored against implementations in progress. Earlier entries were logged under `-01` and `-02` before it was settled that the whole of this work becomes the first submission; they are one list here, which is `draft-hardt-aauth-r3-00`. Readers wanting the detail behind any entry will find it in the repository's history and pull requests.

- draft-hardt-aauth-r3-01
  - Each standard vocabulary cites its format as a normative reference and names the revision its identifiers come from: MCP 2025-06-18, OpenAPI 3.2.1, gRPC over HTTP2 as of gRPC 1.84.0 with proto3 service definitions, GraphQL September 2025, AsyncAPI 3.0.0, WSDL 1.1, and OData CSDL 4.01. Issue #249.
  - An AsyncAPI operation is identified by its key in the root `operations` object. `action` stays OPTIONAL and, when present, MUST equal the `action` of that operation in the resource's AsyncAPI document, which states it from the resource's perspective. Issue #246.
  - Every OpenAPI operation offered through R3 MUST have an `operationId`, unique across the document, and the rule covers operations under `webhooks` and `callbacks`. An operation without one is not offered through R3. A resource SHOULD NOT change an advertised `operationId`; a changed one names a different operation, which existing grants do not cover. Issue #255.
  - Verifying an audit record later needs the R3 document's bytes, from a retained copy or from an `r3_uri` whose bytes never change. The audit claims no longer call the record permanent. Issue #247.
  - Declared the OData annotation terms in vocabulary `dev.aauth.R3.V1`, alias `AAuth`: `AccessMode` is an `Edm.String` and `Budget` an `Edm.Boolean` defaulting to `true`, both applying to entity sets and bound actions and functions. Issue #248.
  - A GraphQL entry names a root operation type and a root field (`type` and `field`), validated against the schema, in place of the operation name, which is defined in the agent's executable document and not in the schema. An operation the agent executes matches a grant only when every root field it selects does. Issue #243.
  - The WSDL vocabulary covers WSDL 1.1 only, and only documents in which each offered operation's identifier, `operation` with `service` where given, identifies exactly one operation. A resource cannot use the vocabulary for a document with overloaded operations or with same-named operations it cannot tell apart, and MUST NOT advertise it for one. Issue #244.
  - OData: an entity set entry without `methods` covers every method the resource supports for that entity set, and narrowing in `r3_granted` or `r3_per_call` means a subset of the methods the R3 document's entry covers. A bound action is identified by its namespace-qualified name and `binding`, its binding parameter type, and a bound function also by `parameters`, its non-binding parameter names, so an entry selects one overload. The `EntitySet/Name` form is removed. Issue #245.
- draft-hardt-aauth-r3-00
  - Aligned with AAuth Protocol -11 as published. A party fetching an R3 document signs as a server under the `jwks_uri` scheme, and the entitled PS is the resource token's `ps`, which on a per-call challenge comes from the auth token the request carried, not a person token. The PS renders `display` as resource-asserted content per Consent Presentation. Issuer Processing verifies the resource token and its `presented_token` per Resource Token Verification, and no longer provides for an AS reached other than by a PS-to-AS token request, since the PS is the only caller. A per-call auth token expires no later than the auth token presented on the call, and under `202` its retained result is the pending URL's exception to `410 Gone`. The access-mode ladder rests on a resource verifying a person token or an auth token before issuing a resource token. A runtime requirement may arrive on a `202` as well as a `401`. The JWT claim registrations name a change controller.
  - A person token or auth token satisfies an `agent-token` operation only where the resource does not decide on the agent identifier. Where it does, the resource answers `requirement=agent-token`, and the agent presents its agent token for that call.
  - A per-call approval that outlasts the presented auth token: the PS answers `expired_presented_token`, the agent refreshes top down and resubmits the call, and the PS SHOULD apply the approval it already recorded. Under `202` delivery the held invocation is re-requested.
  - `r3_operations` MAY be sent in place of `scope` at the authorization endpoint.
  - R3 Processing, Issuer Processing (was AS Processing), Auth Token Extensions, and Per-Call Proposals name the auth token's issuer: the PS in three-party access, the AS in four-party access.
  - `session-token` stays out of annotations for a stated reason: R3 grants travel in auth tokens, and a session token is the resource's own credential and carries none.
  - Added Auth Token Delivery: in four-party access the PS verifies that the AS's auth token carries the resource token's `r3_uri` and `r3_s256`, and that `r3_granted` and `r3_per_call` fall within the R3 document's `operations`. A failure is `as_unreachable`.
  - Consistency pass against AAuth Protocol -11. The base-claim recitals in Resource Token Extensions and Auth Token Extensions are replaced by pointers to the protocol, since they had drifted twice; they also called the issuer an "Auth server", which is not a term. The access-mode ladder no longer rests on every request carrying an agent token, which -11 removed. The authorization endpoint example presents a person token. The single-use rule points at the protocol's Deferred Delivery rule for the retained result instead of restating it.
  - Resource token recital: `presented_jti` is the `jti` of the token the request carried, the person token or, on a per-call challenge, the auth token, and `ps` and `sub` are copied from that token. Follows AAuth Protocol -11, issue #152 there.
  - Rewrote Why Not RAR and the Comparison with RAR table. The argument led with directionality — RAR client-declared, R3 resource-declared — which is no longer the live counterposition: OAuth Transaction Authorization Challenge ([@?I-D.rosomakho-oauth-txn-challenge]) has the protected resource sign `authorization_details` in a challenge from which the AS derives the granted authorization details. The comparison is now against resource-declared RAR, and rests on content addressing, agent opacity, and carriage by reference. The complementary position is kept and restated.
  - Added Approving Release Rather Than Execution: for an operation with no side effects, a resource MAY run the call and seek approval to release the result rather than to execute. No wire change — `access_mode` stays `per-call` and the `202` deferred delivery already holds the invocation. The proposal then describes the actual result rather than inferring consequence from parameters, and there is nothing for the `401` comparison step to compare.
  - Added the OPTIONAL `result` member to the proposal document. Its presence signals that the resource has run the operation and is seeking approval to release the result; its resource-defined members describe what the result holds, which is what the PS judges the agent's next request against. The result itself is not carried, and no digest of it: the resource would be hashing bytes only it holds, which no reader of the proposal ever obtains to check it against.
  - `display` MUST state that the operation has run where the resource executed before seeking approval, and a resource MUST NOT execute before approval where execution is itself the audited, metered, or billed event. Also stated that the resource decides what of the result it puts in the proposal and what it releases — the same privacy control as for parameter digests, applied on the output side.
  - Budget accounting for a call executed but not released: a metered or billed execution is not a candidate for release gating, since approval MUST precede it; otherwise whether a declined release draws down a budget is the resource's metering policy, as for a failed call in AAuth Budgets ([@?I-D.hardt-aauth-budgets]).
  - Brought the base-claim recitals in Resource Token Extensions and Auth Token Extensions up to AAuth Protocol -11. The `agent` claim is gone from both tokens: a resource token now carries `ps`, `sub`, and `presented_jti`, and an auth token carries `ps` and a REQUIRED directed `sub`, with `mission_s256` OPTIONAL. The examples were updated to match, including the auth token's `sub`, which showed an email address where the value is an opaque directed identifier.
  - AS Processing required the AS to log "the agent identifier" against a resource token that no longer carries one. The step now names identifiers the AS actually holds — `ps`, `sub`, and `agent_jkt` from the resource token — and says where the agent identifier does come from: the `sub` of the `agent_token` the PS is REQUIRED to send on the PS-to-AS token request, or of the `subagent_token` where one is present. An AS reached any other way has no agent token and MUST NOT infer an agent identity.
  - R3 Document Access Restriction identified the entitled PS by the `ps` claim of the agent token. Under -11 an agent presents a person token in place of its agent token at the authorization endpoint, so the resource may never see an agent token, and that claim is OPTIONAL in any case. The entitled PS is now the issuer of the person token the resource verified, which is the REQUIRED `ps` claim of the resource token the resource itself issued.
  - Added operation access annotations: a resource states, on the operation in its own vocabulary, which credential the operation requires and whether it consumes budget. The vocabulary is where they go because it is the only description of the resource's operations an agent can read — R3 documents are PS- and AS-only. Annotations are sparse against the resource-wide `access_mode`, replace it rather than intersect with it, and stay advisory: the runtime `AAuth-Requirement` remains authoritative. Encodings defined for MCP, OpenAPI, AsyncAPI, and OData; none for gRPC, GraphQL, or WSDL, whose discovery mechanisms do not carry annotations to a generic caller.
  - Added the `access_mode` value `per-call`, for a resource or an operation that authorizes each invocation individually against its parameters, and registered it in the AAuth Access Mode Value Registry.
  - Renamed the auth token claim `r3_conditional` to `r3_per_call`, matching the `per-call` access mode. "Conditional" did not say what the condition was.
  - Removed the `version` field. R3 documents are content-addressed, so a revision is a different document at a different hash; `version` named nothing the hash did not, and nothing prevented two different documents carrying the same value.
  - Per-call grants are single-use on either delivery, with completion answered idempotently from the retained result. The `401` retry gained the comparison semantics it lacked — structural equality for inline parameters, digest equality for `s256` parameters — and a resource that can hold the invocation SHOULD use the `202` deferred delivery AAuth Protocol defines, under which nothing is re-sent and nothing is compared. Addresses issue #92.
  - Renamed `person_token_jti` to `presented_jti`, following AAuth Protocol.
  - Added per-call proposals: an `r3_conditional` operation is challenged at call time, and the resource builds a content-addressed proposal carrying the concrete parameters, which the AS evaluates and the resource binds on retry. A parameter MAY be carried as a digest so large or sensitive values stay between the agent and the resource.
  - Added the OPTIONAL `account` field, carrying the `account` value the authorization endpoint request named. `display` SHOULD name the account in terms the person recognises, the value itself being an identifier in the resource's namespace that may be opaque.
  - Content addressing hashes the bytes as served; canonicalization removed.
  - A resource MUST compose a single R3 document when the requested operations span more than one of its internal definitions.
  - Added operation identifier scope rules, and what a resource aggregating multiple backend services behind one resource identifier MUST do.
  - Aligned with the AAuth Protocol: `issuer` in resource metadata, and `dwk` values `aauth-access.json` and `aauth-person.json` in auth tokens.
  - Initial draft.

# Acknowledgments

The author would like to thank reviewers for their feedback, and Ben McAdams for a pull request correcting this document's reference to the AAuth Protocol specification.

{backmatter}

# Design Rationale

## Why Not RAR

OAuth 2.0 Rich Authorization Requests ([@RFC9396]) defines `authorization_details` as a structured description of the access being authorized. RAR is a natural reference point for this work, and R3 deliberately does not use or profile it.

The difference is not directionality. RAR does not require that the client author `authorization_details`, and OAuth Transaction Authorization Challenge ([@?I-D.rosomakho-oauth-txn-challenge]) has the resource author them: the protected resource returns a signed challenge whose `authorization_details` describe the operation it will not perform without approval, the AS validates the challenge and obtains that approval, and the access token it issues carries granted authorization details derived from the challenge. That is resource-declared authorization detail, expressed in RAR. Three properties of R3 survive that comparison.

**Content addressing.** An R3 document is identified by the hash of the bytes the resource served (#content-addressing). The `r3_uri` and `r3_s256` in an auth token name the exact document that was in effect at approval time, and a later reader holding those bytes, retained or served unchanged at `r3_uri`, verifies the hash, so the audit record is checkable rather than asserted. A challenge carries its `authorization_details` inline — in the challenge, and again in the token — and nothing versions or addresses them. Two grants over the same operation are two independent copies with no identity relating them, and there is nothing to re-fetch.

**Agent opacity.** The agent relaying a transaction authorization challenge can read it: the challenge is a signed JWT the client is required to validate, its `reason` is intended for display, and its `reason_uri` is dereferenceable by the client. An R3 agent carries the hash of a document the resource will refuse to serve it (#r3-document-access-restriction). What the access does, what data it touches, and what cannot be undone reach the PS and the AS and never the agent.

**By-reference size.** R3 parameters never enter a token. A large or sensitive value is carried as a digest with an optional excerpt (#large-and-sensitive-payloads), so the bytes travel directly from the agent to the resource and the proposal the PS renders holds only what the resource chose to put there. Inline `authorization_details` puts every value in the challenge and in the token, which bounds how much of a call can be described and leaves the resource no way to describe a value without disclosing it.

RAR and R3 remain complementary. RAR is the OAuth-native way to express structured authorization detail, whichever party authors it, and a deployment already carrying `authorization_details` end to end has a working vocabulary for the operation being authorized. R3 addresses what an inline structure cannot provide: a fixed identity for the semantics that were approved, a description the agent cannot read, and parameters carried by digest.

# Vocabulary Summary

| Vocabulary URI | Interface Type | Operation Identifier | Discovery Mechanism |
|----------------|---------------|---------------------|---------------------|
| `urn:aauth:vocabulary:mcp` | MCP server | Tool name | MCP tool discovery |
| `urn:aauth:vocabulary:openapi` | HTTP/REST | `operationId` | OpenAPI spec URL |
| `urn:aauth:vocabulary:grpc` | gRPC | `package.Service/Method` | Server reflection or `.proto` URL |
| `urn:aauth:vocabulary:graphql` | GraphQL | Root operation type and root field | GraphQL introspection |
| `urn:aauth:vocabulary:asyncapi` | Event-driven | Key in `operations` | AsyncAPI spec URL |
| `urn:aauth:vocabulary:wsdl` | SOAP/WSDL | Operation name, with service name where given | WSDL document URL |
| `urn:aauth:vocabulary:odata` | OData | Entity set, or bound operation's qualified name and binding type, with non-binding parameter names for a function | `$metadata` URL |

# Comparison with RAR

| Property | RAR ([@RFC9396]) | R3 |
|----------|---------------|----|
| Who declares | Client, or the resource in a challenge | Resource |
| Carriage | Inline, in the challenge and the token | Content-addressed document |
| Agent visibility | Reads what it relays | Carries a hash it cannot resolve |
| Versioning | None | URI plus hash |
| Audit trail | Inline copy | `r3_uri` and `r3_s256`, checkable against a retained copy or unchanged bytes at `r3_uri` |
| Large values | Inline | Digest with optional excerpt |
| Human display | `reason` in a challenge | `display` section |
| Irreversibility | Not specified | `display.irreversible` |
