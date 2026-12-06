# AAuth

> **AAuth is now developed by the [OpenID Foundation AAuth Working Group](https://github.com/openid/aauth).** Each specification has its own repository there, with its own issues and editor's copy. Join the [OpenID Foundation AAuth mailing list](https://lists.openid.net/mailman/listinfo/openid-specs-aauth).

AAuth gives every agent its own cryptographic identity and signs every request it makes, so no credential is a bearer token and nothing needs pre-registration. A person server represents the person the agent acts for, and access servers apply resource policy across trust domains. Each party adopts independently.

## Specifications

| Specification | Scope | Repository | Editor's copy |
|---|---|---|---|
| AAuth Protocol 1.0 | Agent, person, resource, and auth tokens; five access modes; missions; PS–AS federation | [openid/aauth-protocol](https://github.com/openid/aauth-protocol) | [html](https://openid.github.io/aauth-protocol/main.html) |
| OpenID Signature Keys 1.0 | The `Signature-Key` header and key discovery that AAuth signs with | [openid/signature-keys](https://github.com/openid/signature-keys) | [html](https://openid.github.io/signature-keys/main.html) |
| AAuth Rich Resource Requests (R3) 1.0 | Authorization in the vocabularies agents already use | [openid/aauth-r3](https://github.com/openid/aauth-r3) | [html](https://openid.github.io/aauth-r3/main.html) |
| AAuth Budgets 1.0 | Spending ceilings for metered resources | [openid/aauth-budgets](https://github.com/openid/aauth-budgets) | [html](https://openid.github.io/aauth-budgets/main.html) |
| AAuth Events 1.0 | Event delivery to agents through their agent provider | [openid/aauth-events](https://github.com/openid/aauth-events) | [html](https://openid.github.io/aauth-events/main.html) |
| AAuth Supervision 1.0 | The PS–SS interface where a supervision server decides on the person's behalf | [openid/aauth-supervision](https://github.com/openid/aauth-supervision) | [html](https://openid.github.io/aauth-supervision/main.html) |

The Internet-Drafts these were contributed from now point to those repositories on the datatracker.

### Stays here

[AAuth Bootstrap](https://datatracker.ietf.org/doc/draft-hardt-aauth-bootstrap/) ([editor's copy](https://dickhardt.github.io/AAuth/draft-hardt-aauth-bootstrap.html)) is informational: how an agent provider enrolls agents and issues agent tokens. The working group has not adopted it, so it is maintained in this repository.

Also here:

- [Updating from -10 to -11](upgrade-10-to-11/) and [Updating from -11 to -12](upgrade-11-to-12/), per-role checklists for implementations of the contributed drafts.
- The [Interoperability Demo Profile](interop-demo-profile.md): the minimum live pieces needed to show interoperability.

## Get Involved

- Issues: in the repository for each specification above. Working group matters: [openid/aauth](https://github.com/openid/aauth).
- [aauth.dev](https://www.aauth.dev): explainers, diagrams, and the AAuth Explorer
- Slack: [AAuth community](https://www.aauth.dev/slack) for implementations

## Implementations

The list of implementations is at [openid/aauth resources.md](https://github.com/openid/aauth/blob/main/resources.md#implementations). To add one, open a pull request against that file.

## Building

`make` builds each `draft-*.md` into HTML and text.

---

Author: Dick Hardt (dick.hardt@gmail.com). Founding sponsor: [Geffen Posner](https://www.linkedin.com/in/geffenpo/).
