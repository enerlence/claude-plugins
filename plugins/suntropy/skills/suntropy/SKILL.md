---
name: suntropy
description: Use when the user wants to work with their Suntropy account - create or look up a solar (PV) study, estimate an installation for a customer, add a battery to a study, generate the PDF proposal, search the device catalogue, or manage panels, inverters, batteries, kits, study states or projects - and the Suntropy API tools are available (search_api, describe_operation, call_api_read, call_api_query, call_api_write, call_api_delete). Not for live monitoring of existing plants, which is Suntropy Connect Monitoring.
---

# Suntropy

The `suntropy` MCP server gives access to the public API (v2) of the user's Suntropy account: studies, inventory, templates, PDF documents, projects, calculations, LeadGen and automations. Every figure about the account comes from the API, not from memory.

## The tools

| Tool | What for |
|---|---|
| `search_api` | Find an operation: `METHOD /v2/path — summary [permission]`. Search in English (`create kit`, `pdf`), or filter by `scope` (`inventory`, `studies:read`). Free. |
| `describe_operation` | Parameters, body and response of one operation, and which tool calls it. Large schemas come collapsed: open a branch with `part` and `schema_path`. Free. |
| `call_api_read` | `GET` operations: lists, details, reference data and files. |
| `call_api_query` | Searches and reports by `POST` with a `:read` permission: `…/search`, `…/projection`, analytics. |
| `call_api_write` ✎ | Operations that create, change, send or calculate something. |
| `call_api_delete` ✎ | `DELETE` and `batch-delete`. |

## Search → describe → call

1. **Search** the operation, unless one of the files below already names it.
2. **Describe** it before the first call in the conversation. The contract is the source of truth: if it differs from these files, the contract wins.
3. **Call** it with a concrete path (`/v2/studies/solar/6b0f…`), `query` as an object and `body` as JSON.

`describe_operation` says in `tool` which one calls the operation. If `call_api_query` is not in the list of tools, the connection still has the previous list: `call_api_read` makes those searches too.

Pick the file that fits the task:

| File | Open it when… |
|---|---|
| [solar-study.md](./solar-study.md) | creating a solar study or an estimate, finding a study and reading its figures, or adding a battery to it. |
| [pdf-proposal.md](./pdf-proposal.md) | the user wants the PDF of a study, or a link to share it. |
| [inventory.md](./inventory.md) | adding devices from the catalogue, creating kits, changing prices, archiving or deleting. |
| [projects-and-customers.md](./projects-and-customers.md) | looking up a customer's studies, moving a study to another state, or working with projects. |

## Balance

Each successful `call_api_*` call spends a little of the account's Suntropy balance; `search_api`, `describe_operation` and failed calls do not. Prices are in https://docs.suntropy.ai/usage.
- Filter and use `limit` instead of downloading everything, and reuse what is already in the conversation.
- Before a long series of calls (say, more than 20), tell the user how many it takes.
- `PAYMENT_REQUIRED` means there is no balance: give the user the billing link in the message. Retrying does not help.

## Large responses and files

Responses over about 100 KB, and every file, come back as `download_url` with a short `preview`. The link opens **without signing in** and expires in one hour, so it is for the user, not for publishing.
- A complete solar study always comes this way, because it carries hourly curves. To read its figures, [solar-study.md](./solar-study.md) § Reading a study has smaller operations.
- For lists, repeat the call with a smaller `limit` or a filter (`response_size_hints` in `describe_operation`).

## Creating, changing and deleting

- **Say what will be created or changed, with its key values, and get the user's agreement** when they have not already given it. Everything is signed with the name of the person who connected Claude.
- **Deletions cannot be undone.** Read the item first, show its name and id, and confirm that exact list with the user. Kits can be archived instead, and devices deactivated with `active: false`.
- **Some operations reach other people**: saving an estimate with `email`, notifications, automations, LeadGen campaigns, calls to HubSpot or Odoo, and exporting studies, which may arrive by email instead of as a file. Confirm the recipient and the content first.
- **After a timeout in a write, look for the result before repeating it.** The API has no idempotency key: a repeated `POST` creates a second item.
- `POST` creates and never updates; `PATCH` changes only the fields sent; `PUT` replaces.

## Errors

| Code | Meaning |
|---|---|
| `INSUFFICIENT_SCOPE` | The user did not grant that permission when connecting. They can reconnect Suntropy and tick it. |
| `WRONG_TOOL` | The operation belongs to another `call_api_*` tool; the message says which. |
| `UNKNOWN_OPERATION` | That path does not exist: search again. |
| `RATE_LIMITED` | Wait the seconds in the message. |
| `UNKNOWN_FIELD`, `INVALID_BODY`, `READ_ONLY_FIELD` | The body does not match the contract: describe the operation and correct it. |

## Units

Panel peak power is in **W**; inverter power and kit peak power in **kW**; battery capacity in **kWh**; panel dimensions in mm. An inverter saved with `nominalPower: 5000` is a 5 MW inverter. The panel height field is spelled `heigth`.

## How to answer

- The result first, then the detail: name, id and the figures that matter, without narrating the calls.
- Say which figures are an estimate, and which assumptions the user did not give (tariff, orientation, consumption pattern).
- Answer in the user's language. In Spanish, solar panels are «paneles», never «placas».
