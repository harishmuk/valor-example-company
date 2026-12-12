# VALOR example company layer

An example company layer on the VALOR core: one play, **vendor shortlist and
request for quote**, with its skills, guards, roles, a recommended agent,
resources, a listener and eval cases. It ships definitions with blanks; a
customer workspace (see `valor-example-customer`) fills in people,
credentials and targets, and owns any copy it makes.

| Path | What it is |
| --- | --- |
| `plays/vendor-rfq/PLAY.md` | The play: shortlist, draft, send (needs approval), reply received |
| `plays/vendor-rfq/evals/` | Eval cases; references are never shown to agents |
| `skills/` | Know-how the play's tasks use |
| `guards/` | Company rules on top of the core's starter guards |
| `access.yaml` | Roles; the customer fills in people |
| `agents/`, `resources/`, `listeners/` | Recommended definitions; the customer fills accounts and endpoints |
| `goals/vendor-rfq-template/` | A goal template with blanks |

## Licence

Apache License 2.0. See `LICENSE`.
