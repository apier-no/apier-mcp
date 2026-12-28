# Apier MCP server: Norwegian company verification and signing authority for AI agents

[![CI](https://github.com/apier-no/apier-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/apier-no/apier-mcp/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@apier-no/mcp)](https://www.npmjs.com/package/@apier-no/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/apier-no/apier-mcp/blob/main/LICENSE)
[![Glama](https://glama.ai/mcp/servers/apier-no/apier-mcp/badges/score.svg)](https://glama.ai/mcp/servers/apier-no/apier-mcp)

Hosted MCP server for Norwegian company data from Brønnøysundregistrene (Brreg): registration status, signing rules in the register, filing obligations and deadlines.

![Animated demo with sandbox data. A user asks which signing rules the register holds for Fjellberg Regnskap AS, a synthetic sandbox company. The agent calls get_company_authority and gets code R0008, "Daglig leder og styrets leder i fellesskap".](https://raw.githubusercontent.com/apier-no/apier-mcp/main/docs/demo.svg)

## Quick start (no key, no account)

1. Connect, here with Claude Code:

   ```bash
   claude mcp add --scope user --transport http apier-sandbox https://www.apier.no/api/mcp --header "Authorization: Bearer apier_sandbox_test_$RANDOM"
   ```

   `$RANDOM` works in bash and zsh; in PowerShell and other shells, type 1 to 64 letters or digits of your own in its place.

2. Ask: "What signing rules does the register hold for Fjellberg Regnskap AS, org 818000006?"

3. Get the rule (sandbox data, synthetic company): code `R0008`, "Daglig leder og styrets leder i fellesskap". In English: the general manager and the chair of the board sign together.

Without an MCP client, ask the public sandbox about its test company with curl:

```bash
curl -s https://www.apier.no/api/v1/sandbox/public/company/999999999/authority
```

[Connect](#connect) covers other clients. Real register data needs a key: see [Sandbox and production](#sandbox-and-production).

Apier runs a hosted [MCP](https://modelcontextprotocol.io) (Model Context Protocol) server at `https://www.apier.no/api/mcp`, listed as `no.apier/mcp` in the official MCP registry. This repository is `@apier-no/mcp`, the npm proxy that connects stdio-only MCP clients to that hosted server. No tool logic runs locally. The registry metadata for `no.apier/mcp` is maintained upstream, next to the hosted server, so this repository carries no registry manifest.

## What you can ask

The web version is https://www.apier.no/docs/mcp/examples, in bokmål at https://www.apier.no/no/mcp-eksempler.

All data shown is a synthetic sandbox company.

Each example is a question typed into an MCP client connected to
`https://www.apier.no/api/mcp`, the tool call the agent made, and the part
of the response that answers the question. The calls ran on 20 December
2026 under a sandbox bearer, against Fjellberg Regnskap AS, org number
`818000006`, one of the sandbox fixtures. Sandbox calls need no account and
cost nothing, so you can run each one yourself (see [Sandbox and production](#sandbox-and-production)).

In the responses, `…` marks fields that were cut. No value was changed.
Every full response also carries `metadata` and `_meta`, with
`_meta.is_sandbox: true` on a sandbox answer.

### Signing rules in the register

The question:

```text
What signing rules does the register hold for Fjellberg Regnskap AS, org 818000006?
```

The tool call:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_company_authority",
    "arguments": { "org_number": "818000006" }
  },
  "id": 1
}
```

The response, trimmed:

```json
{
  "result": {
    "org_number": "818000006",
    "name": "Fjellberg Regnskap AS",
    "classification": "joint",
    "rule_facts": {
      "signatur": {
        "status": "read",
        "rule_source": "code",
        "codes": ["R0008"],
        "text": "Daglig leder og styrets leder i fellesskap",
        "combinations": [{"kind":"seats","seats":[["DAGL"],["LEDE"]]}],
        …
      },
      "prokura": {
        "status": "read",
        "rule_source": "named",
        "text": "Prokura",
        …
      }
    },
    …
  },
  "justification": {
    "source_data": ["brreg","fullmakttjenesten","sandbox_synthetic_fixture"],
    …
  },
  …
}
```

`get_company_authority` returns the register's coded signing rules for the
company. Here the signing rule is the standard code `R0008`, "Daglig leder
og styrets leder i fellesskap": the general manager (`DAGL`) and the chair
of the board (`LEDE`) sign together. Prokura is registered as well.
`classification: "joint"` is a convenience classification of the same rule.

#### What the response does not show

It identifies no one. The full response names the role holders as the
register lists them (cut here), and nothing in it checks that a person in a
conversation is one of them.

This rule is a standard code (`rule_source: "code"`). When the register
holds the rule as free text that Brreg did not standardise, the response
does not read it. On the sandbox's free-text fixture, `classification` is
`unknown`, and `rule_facts.signatur` has `rule_source: "unparsed"`, the
reason code `SIGNATURE_RULE_UNPARSED`, no combinations and no text. A person
then has to read the clause in the register
([data quality](https://www.apier.no/data-quality)).

### Registration and status

The question:

```text
Is Fjellberg Regnskap AS, org 818000006, registered and active?
```

The tool call:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_company_verification",
    "arguments": { "org_number": "818000006" }
  },
  "id": 1
}
```

The response, trimmed:

```json
{
  "result": {
    "org_number": "818000006",
    "name": "Fjellberg Regnskap AS",
    "entity_type": "AS",
    "verification_status": "pass",
    "signals": {"is_active":true,"not_bankrupt":true,"not_under_dissolution":true,"not_forcibly_dissolved":true,"has_signing_authority_defined":true,"has_filed_annual_accounts":true,"mva_registered":true},
    "fail_reason": null,
    "last_accounts_year": 2024,
    …
  },
  "justification": {
    "source_data": ["brreg","sandbox_synthetic_fixture"],
    …
  },
  …
}
```

Yes. In the register record Apier read, the company is active
(`is_active: true`) and none of the bankruptcy, dissolution or forced
dissolution flags is set. It is also VAT registered and has annual
accounts for 2024.

`verification_status: "pass"` rests on two facts: the company is actively
registered, and it has a registered signing authority, prokura or owner
(`has_signing_authority_defined`). When Apier cannot establish them, the
status is `unknown`.

#### What the response does not show

The response is the register as it stood when Apier read it
(`verification_timestamp`, cut here). A change after that read is not in
it. It checks a company, not a person: it does not say who you are dealing
with, and it holds no ownership data.

### Filings and deadlines

The question:

```text
What must Fjellberg Regnskap AS, org 818000006, file, and when?
```

The tool calls, one after the other:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_company_obligations",
    "arguments": { "org_number": "818000006" }
  },
  "id": 1
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_company_deadlines",
    "arguments": { "org_number": "818000006" }
  },
  "id": 1
}
```

The responses, trimmed:

```json
{
  "result": {
    "org_number": "818000006",
    "obligations": [
      {
        "rule_id": "MVA_FILING_BIMONTHLY",
        "obligation_name": "MVA-melding (terminer)",
        "evaluation_result": "applicable",
        …
      },
      {
        "rule_id": "A_MELDING_MONTHLY",
        "obligation_name": "A-melding (månedlig)",
        "evaluation_result": "applicable",
        …
      },
      {
        "rule_id": "SKATTEMELDING_AS",
        "obligation_name": "Skattemelding for aksjeselskap mv.",
        "evaluation_result": "applicable",
        …
      },
      {
        "rule_id": "AARSREGNSKAP",
        "obligation_name": "Årsregnskap til Regnskapsregisteret",
        "evaluation_result": "applicable",
        …
      }
    ],
    …
  },
  "justification": {
    "source_data": ["rulebook","brreg","sandbox_synthetic_fixture"],
    …
  },
  …
}
```

```json
{
  "result": {
    "deadlines": [
      {
        "obligation_name": "MVA-melding (terminer)",
        "period_label": "2030-Termin-4",
        "due_at": "2030-10-10T23:59:59+02:00",
        "adjusted_for": "none",
        "filing_status": "upcoming",
        …
      },
      {
        "obligation_name": "A-melding (månedlig)",
        "period_label": "2030-05",
        "due_at": "2030-06-05T23:59:59+02:00",
        "adjusted_for": "none",
        "filing_status": "upcoming",
        …
      },
      {
        "obligation_name": "Skattemelding for aksjeselskap mv.",
        "period_label": "2030",
        "due_at": "2030-05-31T23:59:59+02:00",
        "adjusted_for": "none",
        "filing_status": "upcoming",
        …
      },
      {
        "obligation_name": "Årsregnskap til Regnskapsregisteret",
        "period_label": "2030",
        "due_at": "2030-07-31T23:59:59+02:00",
        "adjusted_for": "none",
        "filing_status": "upcoming",
        …
      }
    ],
    …
  },
  "justification": {
    "source_data": ["rulebook","brreg","sandbox_synthetic_fixture"],
    …
  },
  …
}
```

Four rules apply to this company (`evaluation_result: "applicable"`): the
VAT return by term (MVA-melding), the monthly a-melding, the corporate tax
return (skattemelding) and the annual accounts to Regnskapsregisteret.
`get_company_deadlines` returned one due date for each, with its time zone.

The sandbox dates are fixed dates of the fixture, all in 2030: the tax
return on 31 May, the a-melding for May on 5 June, the annual accounts for
2029 on 31 July and the VAT return for term 4 on 10 October.

#### What the response does not show

Neither response says whether anything has been filed.
`filing_status` shows where the deadline stands against its date and is not
a filing record: `filed` is not served for a real company today (some
sandbox fixtures carry it), and `overdue` only means the due date has passed.

The fixture is modelled with figures Apier does not read for a real
company, such as turnover and the number of employees. For a real company,
a rule that needs those figures comes back `insufficient_data` instead of a
guess, so a real answer can hold fewer `applicable` rules
([company obligations](https://www.apier.no/docs/guides/norwegian-company-obligations)). The
sandbox does not filter the deadlines by `horizon_months`.

Apier does not submit filings to government.

## Set up

Claude Code, added once at user scope so the key stays in your own Claude Code configuration and out of a repository's `.mcp.json`:

```bash
claude mcp add --scope user --transport http apier https://www.apier.no/api/mcp \
  --header "Authorization: Bearer apr_free_<your_key_here>"
```

Cursor, in the global `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "apier": {
      "url": "https://www.apier.no/api/mcp",
      "headers": { "Authorization": "Bearer ${env:APIER_API_KEY}" }
    }
  }
}
```

Cursor fills `${env:APIER_API_KEY}` from your environment, so the file holds no key.

Setup for Claude.ai, ChatGPT, Claude Desktop, VS Code and other clients is at https://www.apier.no/docs/mcp. [Connect](#connect) below has config blocks for VS Code, Windsurf, Zed and the npx proxy.

## Sandbox and production

With no account and no key you can connect and list the tools: `GET https://www.apier.no/api/mcp`, `initialize` and `tools/list` need no credential. Nine keyless tools answer with no credential too: `get_public_obligations`, `get_public_deadlines`, `explain_compliance_error`, `get_exchange_rate`, `get_altinn_migration_guidance`, `get_pricing`, `check_receipt`, `explain_receipt` and `redeem_issuance_token`, which takes a one-time issuance token as an argument. Keyless calls are limited to 100 an hour per IP address.

To run the company tools without an account, send the sandbox bearer in place of a key. Pick a random suffix of 1 to 64 characters from `A-Za-z0-9_-` and keep it for the session:

```text
Authorization: Bearer apier_sandbox_test_<suffix>
```

Sandbox data is synthetic. Under the sandbox bearer these tools answer from fixtures, with `_meta.is_sandbox: true` on every result: `get_company_summary`, `get_company_context`, `get_company_obligations`, `get_company_deadlines`, `get_company_verification`, `get_company_authority`, `check_role_combination`, `get_company_accounts`, `get_company_evidence_pack`, `check_company_claims`, `get_company_history`, `list_sandbox_scenarios` and `explain_compliance_error`. `check_role_combination` answers only for its scenario companies; any other number is `COMPANY_NOT_FOUND`. Use the fixture org numbers listed at `GET https://www.apier.no/api/v1/sandbox/fixtures`: the 818, 99966 and 99977 series and `999000002`. The other keyed tools answer `SANDBOX_TOOL_UNAVAILABLE`. No sandbox call reaches a government system, and sandbox calls are free.

Real register data needs an Apier API key (`apr_free_`, `apr_starter_`, `apr_pro_` or `apr_ent_`) from [sign-up](https://www.apier.no/sign-up), or an OAuth sign-in from Claude.ai or ChatGPT. The company-data calls are metered from a prepaid balance, and `search_companies` is free. A call the balance cannot cover is refused with `INSUFFICIENT_CREDITS` and a `top_up_url`. Prices are at https://www.apier.no/pricing and in the keyless `get_pricing` tool.

## Learn more

- MCP examples, in English and bokmål: https://www.apier.no/docs/mcp/examples
- Client setup, authentication and the tool reference: https://www.apier.no/docs/mcp
- The evidence lifecycle guide: https://www.apier.no/docs/guides/evidence-lifecycle
- How signing authority, subunits, org numbers and registration states work in the Brønnøysund registers: https://github.com/apier-no/norwegian-company-authority

## How it fits together

```mermaid
flowchart LR
    A["AI agent or your app"] --> B["Apier (MCP or REST)"]
    B --> C["Brreg register data with coded signing rules, plus a signed receipt"]
    C --> D["Offline check against Apier's public JWKS"]
```

Production receipts are detached JWS signatures that verify against `https://www.apier.no/.well-known/jwks.json`. The guide is at https://www.apier.no/docs/guides/verify-certificate.

## Tools

The hosted server publishes its tool list, with each tool's full description and `required_scope`, at the keyless discovery endpoint `GET https://www.apier.no/api/mcp` and through `tools/list`. The live tool list at https://www.apier.no/api/mcp is authoritative; new tools may appear before this README is updated. On 2026-12-28 `tools/list` returned the 27 tools below.

The first three groups follow the product areas on apier.no. What each tool costs is returned by `get_pricing` and shown on the [pricing page](https://www.apier.no/pricing).

### Verify

| Tool | Scope | What it returns |
|---|---|---|
| `search_companies` | `read:brreg` | Up to 10 candidates for a company name, each with its organisasjonsnummer. Call it first when you have a name and no number. |
| `get_company_verification` | `read:brreg` | A status for one company from its registration status and visible signing authority (`pass`, `fail` or `unknown`). With mode `checks` it returns every check with its own status and source. |
| `check_company_claims` | `read:brreg` | Each of 1 to 20 claims about one company (name, address, status, VAT registration, a role holder or a signing rule) compared with the register as `matches`, `differs` or `not_found`, with the registered value, source and time. There is no overall verdict. |

### Authority

| Tool | Scope | What it returns |
|---|---|---|
| `get_company_authority` | `read:brreg` | The register's coded signing rules for the company, signaturrett and prokura, uninterpreted. |
| `check_role_combination` | `read:brreg` | Whether a set of Brønnøysund role codes, no names, matches a signing combination registered for the company: `match`, `does_not_match`, `inconclusive` or `review_required`, with the matched `kombinasjons_id`. It never says that anyone may sign. |

### Proof

| Tool | Scope | What it returns |
|---|---|---|
| `get_company_evidence_pack` | `read:brreg` | One signed JSON record of what Apier observed about the company: the check bundle, archived changes, your receipts and anchor proofs. A record, not a verdict. |
| `check_receipt` | `read:receipts` (keyless) | Seven separate findings for an Apier receipt: signature, signing key, environment, log inclusion, anchor, format version and recorded result. There is no overall verdict. |
| `explain_receipt` | `read:receipts` (keyless) | A fixed-template explanation of one Apier receipt in bokmål or English, with the codes verbatim, the template version and the receipt hash. The signature is checked first; a failing receipt gets only the integrity message. |

### More tools

| Tool | Scope | What it returns |
|---|---|---|
| `get_company_summary` | `read:brreg` | Summary of one company's obligations and deadlines. |
| `get_company_profile` | `read:brreg` | Company profile from Enhetsregisteret: name, organisational form, NACE codes, addresses, status, role codes. |
| `get_company_context` | `read:brreg` | Identity fields for one company from Enhetsregisteret. |
| `get_company_obligations` | `read:brreg` | Apier Rulebook evaluation for one company, one entry per rule. |
| `get_company_deadlines` | `read:brreg` | Filing calendar for one company, a number of months ahead. |
| `get_company_accounts` | `read:brreg` | Annual accounts (årsregnskap) status and key figures from the open tier of Regnskapsregisteret. |
| `get_company_history` | `read:brreg` | What Apier's archive observed for a company on a past date, or what changed between two dates. The archive starts on 2026-07-30. |
| `list_changes` | `read:changes` | Change events Apier detected in the sources it polls, cursor-paginated. |
| `get_public_obligations` | `read:rulebook` (keyless) | Generic obligations for a Norwegian entity type. |
| `get_public_deadlines` | `read:rulebook` (keyless) | Norwegian business filing deadlines for a year. |
| `explain_compliance_error` | `read:rulebook` (keyless) | Explanation of an Apier `error_code`: summary, cause and fix steps. |
| `get_exchange_rate` | `read:norgesbank` (keyless) | Norges Bank reference rate for a currency against NOK. |
| `get_altinn_migration_guidance` | `read:digdir` (keyless) | Altinn 3 equivalent of an Altinn 2 service or role code. |
| `get_pricing` | `read:pricing` (keyless) | What each metered endpoint and tool costs. |
| `get_credit_balance` | `read:credits` | The calling key's prepaid credit balance. |
| `redeem_issuance_token` | `read:onboarding` (keyless) | Exchanges a one-time token minted by the account owner for the agent's own API key. |
| `search` | `read:brreg` | The `search` tool that OpenAI's connector specification names. Same data as `search_companies`. |
| `fetch` | `read:brreg` | The `fetch` tool that OpenAI's connector specification names. Returns the check bundle for a search result. |
| `list_sandbox_scenarios` | `read:brreg` | The sandbox scenarios for the mandate check (`POST /v1/mandate/verify`), each with the result the endpoint returns for it. |

Tools marked keyless can be called without an API key. `redeem_issuance_token` needs no key either, but it takes the one-time issuance token as an argument. All other tool calls need a key with the listed scope, or a sandbox bearer where the tool has a sandbox mirror (see [Sandbox with a self-invented bearer](#sandbox-with-a-self-invented-bearer)).

## Connect

### Hosted endpoint (Streamable HTTP)

Clients that speak remote MCP connect directly, with no install. The URL alone is a working config:

```json
{
  "mcpServers": {
    "apier": { "url": "https://www.apier.no/api/mcp" }
  }
}
```

Discovery is keyless: `initialize` and `tools/list` work without credentials, and so do the keyless tools. Every other tool call needs an Apier API key (the sandbox bearer described below works for the tools that have a sandbox mirror). The hosted endpoint takes it as an `Authorization: Bearer` header; the npx proxy below reads it from `APIER_API_KEY` and sends the same header. https://www.apier.no/docs/authentication explains how to get a key.

**With a key** (some clients, Claude Code among them, also want the `"type": "http"` line):

```json
{
  "mcpServers": {
    "apier": {
      "type": "http",
      "url": "https://www.apier.no/api/mcp",
      "headers": { "Authorization": "Bearer apr_free_<your_key_here>" }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --scope user --transport http apier https://www.apier.no/api/mcp \
  --header "Authorization: Bearer apr_free_<your_key_here>"
```

Run `claude mcp list`, or `/mcp` inside a session, to check that `apier` is connected. Keep the key at user scope; a project-scoped `.mcp.json` is meant to be committed.

**Cursor** (recent builds; global `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "apier": {
      "url": "https://www.apier.no/api/mcp",
      "headers": { "Authorization": "Bearer ${env:APIER_API_KEY}" }
    }
  }
}
```

Cursor fills `${env:APIER_API_KEY}` from your environment, so the file holds no key. Leave out `headers` to connect without a key. An older Cursor build that does not accept a `url` entry uses the npx proxy below.

**VS Code** (`.vscode/mcp.json`):

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "apier-api-key",
      "description": "Apier API key",
      "password": true
    }
  ],
  "servers": {
    "apier": {
      "type": "http",
      "url": "https://www.apier.no/api/mcp",
      "headers": { "Authorization": "Bearer ${input:apier-api-key}" }
    }
  }
}
```

VS Code asks for the key once and stores it, so the file holds only the reference.

**Windsurf** (Cascade's MCP menu, **Open MCP config file**, which opens `mcp_config.json`):

```json
{
  "mcpServers": {
    "apier": {
      "serverUrl": "https://www.apier.no/api/mcp",
      "headers": { "Authorization": "Bearer ${env:APIER_API_KEY}" }
    }
  }
}
```

Windsurf expands `${env:APIER_API_KEY}` in `headers`, so the file holds no key. Leave out `headers` to connect without a key. Press refresh in the MCP panel after saving. Windsurf's format is in its [MCP docs](https://docs.windsurf.com/plugins/cascade/mcp).

**Claude Desktop** launches the npx proxy below. To connect Claude.ai with OAuth sign-in instead of a key, see [Authentication](#authentication).

### npx stdio proxy (`@apier-no/mcp`)

For stdio-only clients, this package wraps [`mcp-remote`](https://github.com/punkpeye/mcp-remote). It reads `APIER_API_KEY` from your environment, removes it from the spawned child's environment, redacts it from stderr, and hands the bearer value over out-of-band so it never appears on the child's command line. Starting the proxy requires `APIER_API_KEY`.

**Claude Desktop / older Cursor builds** (Claude Desktop: Settings → Developer → Edit Config opens `claude_desktop_config.json`; Cursor: `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "apier": {
      "command": "npx",
      "args": ["-y", "@apier-no/mcp"],
      "env": { "APIER_API_KEY": "apr_<tier>_<your_key_here>" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "apier": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@apier-no/mcp"],
      "env": { "APIER_API_KEY": "apr_<tier>_<your_key_here>" }
    }
  }
}
```

**Zed** (`settings.json`):

```json
{
  "context_servers": {
    "apier": {
      "source": "custom",
      "command": "npx",
      "args": ["-y", "@apier-no/mcp"],
      "env": { "APIER_API_KEY": "apr_<tier>_<your_key_here>" }
    }
  }
}
```

**Windsurf** (`mcp_config.json`, if you prefer stdio):

```json
{
  "mcpServers": {
    "apier": {
      "command": "npx",
      "args": ["-y", "@apier-no/mcp"],
      "env": { "APIER_API_KEY": "apr_<tier>_<your_key_here>" }
    }
  }
}
```

On Windows, if a client reports `spawn npx ENOENT`, set `"command": "cmd"` and `"args": ["/c", "npx", "-y", "@apier-no/mcp"]`, with the same `env`.

Config files for Claude Desktop, Cursor, VS Code and Zed are in [`examples/`](https://github.com/apier-no/apier-mcp/tree/main/examples).

### Configuration

| Variable | Required | Default |
|---|---|---|
| `APIER_API_KEY` | yes | none |
| `--endpoint <url>` | no | `https://www.apier.no/api/mcp` |
| `MCP_REMOTE_CONFIG_DIR` | no | `~/.mcp-auth` |

## Authentication

There are three ways to call the tools. The handshake and `tools/list` never need a credential.

### Keyless

With no credential at all you can call these 9 tools: `get_public_obligations`, `get_public_deadlines`, `explain_compliance_error`, `get_exchange_rate`, `get_altinn_migration_guidance`, `get_pricing`, `check_receipt`, `explain_receipt` and `redeem_issuance_token`. The last one takes the one-time issuance token as an argument instead of a key. A credential you do send is still checked, so an invalid key fails on these tools too. Keyless calls are limited to 100 an hour per IP address.

### Sandbox bearer

Send `Authorization: Bearer apier_sandbox_test_<random suffix>`. Pick one random suffix (1 to 64 characters from `A-Za-z0-9_-`) and keep it for the whole session. There is no signup. The company tools with a sandbox mirror answer from synthetic fixtures marked `_meta.is_sandbox: true`, never from a government register, and sandbox calls are free. [Sandbox with a self-invented bearer](#sandbox-with-a-self-invented-bearer) lists which tools answer and which fixture companies to use.

### Production

Use an Apier API key as a bearer, `Authorization: Bearer apr_<tier>_<your_key_here>`. Keys start with `apr_free_`, `apr_starter_`, `apr_pro_` or `apr_ent_`; [sign up](https://www.apier.no/sign-up) and create one in the dashboard. The key is shown once. The config blocks under [Connect](#connect) show where each client puts it.

Claude.ai and ChatGPT sign in with OAuth 2.1 instead, so no key is pasted. Add `https://www.apier.no/api/mcp` as a custom connector (Claude.ai) or custom MCP server (ChatGPT), choose OAuth, sign in on apier.no and click **Allow**. The client registers itself. Allowing the connection creates a key named `MCP OAuth connection` on your account with read-only scopes, and that key needs credit before its first metered call. [Connect Apier to Claude](https://www.apier.no/guides/connect-apier-to-claude) walks through the Claude.ai screens, and the [MCP docs](https://www.apier.no/docs/mcp) cover ChatGPT.

## Pricing

Discovery is free, and so are `search_companies`, `search` and the keyless tools. The company-data tools are metered from a prepaid balance: each successful call is debited, and a call the balance cannot cover is refused with `INSUFFICIENT_CREDITS` and a `top_up_url`. Sandbox calls are never debited.

The live price list is the `get_pricing` tool (keyless) and https://www.apier.no/pricing. The same list as JSON, `GET https://www.apier.no/api/v1/pricing`, also names every tool that is never charged.

## Sandbox with a self-invented bearer

The proxy forwards whatever bearer you give it and never inspects the key's shape. Without a real key there are two sandbox paths beyond the public one in the [quick start](#quick-start-no-key-no-account). Both are served from synthetic fixtures and never from a government register.

- **Direct HTTP to the sandbox mirror** under `/api/v1/sandbox/` on apier.no. It expects a self-invented bearer, `apier_sandbox_test_<suffix>` (any suffix of 1–64 characters from `A-Za-z0-9_-`). The server recognises the prefix and answers with fixtures. There is no signup and no key store behind it.
- **The same sandbox bearer on the hosted MCP endpoint.** Send `Authorization: Bearer apier_sandbox_test_<suffix>` and the fixture-backed company tools are routed to the sandbox mirror, with `_meta.is_sandbox: true` on every result. Because this proxy forwards the bearer unchanged, setting `APIER_API_KEY` to such a value lets a stdio client rehearse those tools against fixtures.

Under a sandbox bearer the hosted endpoint routes these tools to fixtures: `get_company_summary`, `get_company_context`, `get_company_obligations`, `get_company_deadlines`, `get_company_verification`, `get_company_authority`, `check_role_combination`, `get_company_accounts`, `get_company_evidence_pack`, `check_company_claims`, `get_company_history`, `explain_compliance_error` and `list_sandbox_scenarios`. `check_role_combination` answers only for its scenario companies; any other number is `COMPANY_NOT_FOUND`. Six keyed tools have no sandbox mirror and answer `SANDBOX_TOOL_UNAVAILABLE`: `get_company_profile`, `search_companies`, `search`, `fetch`, `list_changes` and `get_credit_balance`. The other keyless tools, `explain_receipt` included, run their normal keyless path, except `redeem_issuance_token`, which also answers `SANDBOX_TOOL_UNAVAILABLE`.

List the sandbox test data (no auth):

```bash
curl -sL https://apier.no/api/v1/sandbox/fixtures
```

Verify the bankrupt fixture company with a self-invented bearer. Here bash's `$RANDOM` supplies the suffix. This call goes to the `www` host directly, because the redirect from `apier.no` to `www.apier.no` makes curl drop the `Authorization` header.

<!--
  CI COUPLING — keep $RANDOM in the command below; do not substitute a literal
  suffix. README.md ships inside the npm tarball, and the tarball-audit job in
  .github/workflows/ci.yml greps the packed files for secret-shaped strings.
  One of its patterns is the word Bearer, then whitespace, then 20 or more
  characters from [A-Za-z0-9._+/=-]. The sandbox token prefix on the next line
  is exactly 19 of those characters, and `$` falls outside the class, so the
  run stops at 19 and the pattern does not match. Any literal suffix pushes it
  to 20 or more and fails CI.
-->

```bash
curl -s -H "Authorization: Bearer apier_sandbox_test_$RANDOM" https://www.apier.no/api/v1/sandbox/company/999660010/verify
```

Trimmed response (`…` marks omitted fields):

```text
{"success":true,"data":{"org_number":"999660010","name":"Sandbox Konkurs AS",
  "verification_status":"fail",
  "signals":{"is_active":false,"not_bankrupt":false, …},
  "summary":"Selskapet er ikke aktivt registrert i Enhetsregisteret.", …}}
```

The public sandbox answers for the test company `999999999` without a key or an account, and allows 100 requests per hour per IP address. Response to the quick start's curl command from 2026-11-25, trimmed (other fields omitted):

```json
{
  "success": true,
  "data": {
    "org_number": "999999999",
    "name": "Apier Public Sandbox AS",
    "entity_type": "AS",
    "classification": "sole",
    "summary": "Én rolle kan signere alene for selskapet.",
    "combinations": [
      {
        "kombinasjons_id": "SANDBOX-KOMB-DAGL-ALENE",
        "description": "Daglig leder signerer alene.",
        "role_codes": ["DAGL"]
      }
    ],
    "signaturrett_holders": [{ "role": "DAGL", "name": "Ola Nordmann" }],
    "prokura_holders": [],
    "source": "brreg.fullmakt",
    "rule_set": "no.brreg.signatur.v1"
  },
  "_meta": { "is_sandbox": true, "source": "apier.no" }
}
```

A real API key is `apr_<tier>_…` and comes from signup via https://www.apier.no/docs/authentication. The `apier_sandbox_test_` bearer is self-generated and needs no signup.

## When not to use Apier

- Apier returns the register's own coding of signing rules, uninterpreted. It gives no yes or no on whether a person may sign for a given action. Your agent applies the rules.
- It is not AML, PEP or sanctions screening.
- It is not legal advice.
- Sandbox data is fictional. A sandbox answer says nothing about a real company.
- It does not submit filings to the government and does not read Altinn rights or delegations. Those capabilities were withdrawn on 2026-10-21 and answer HTTP 410 `CAPABILITY_WITHDRAWN`.

## Security

- `APIER_API_KEY` is read by the parent process and **scrubbed from the spawned child's environment**, and stderr is passed through a redactor that strips `Bearer …`, bare `apr_<tier>_…` keys and `apr_issue_…` key-issuance tokens, the legacy `apier_(live|test)_…` shape, `ghp_…`, and `Authorization:` substrings.
- **The key never appears in the child's command line.** The `--header` argument carries only the placeholder `Authorization:${APIER_MCP_AUTH_HEADER}`; the bearer value is passed out-of-band in that variable and expanded by `mcp-remote` at request time. Command lines are world-readable on Linux (`/proc/<pid>/cmdline`), process environments are not, so the key is not readable by other local users ([#33](https://github.com/apier-no/apier-mcp/issues/33), fixed in 1.2.0). An attacker already running as you can still read the environment; see [SECURITY.md](https://github.com/apier-no/apier-mcp/blob/main/SECURITY.md).
- Non-https endpoints are rejected before spawn; `mcp-remote` is exact-pinned and releases are published with npm provenance via GitHub Actions Trusted Publishing (OIDC).
- Treat client config files (`claude_desktop_config.json`, `.cursor/mcp.json`, …) like `.env` files. Never commit them with a real key.

Full threat model and disclosure policy: [SECURITY.md](https://github.com/apier-no/apier-mcp/blob/main/SECURITY.md).

## Links

- Apier: https://apier.no
- Docs: https://www.apier.no/docs
- MCP docs: https://www.apier.no/docs/mcp
- Pricing: https://www.apier.no/pricing
- Terms of Service: https://www.apier.no/terms
- Privacy policy: https://www.apier.no/privacy
- Examples in curl, TypeScript, Python and Go: https://github.com/apier-no/apier-quickstart
- Glama listing: https://glama.ai/mcp/servers/apier-no/apier-mcp

## License

MIT. See [LICENSE](https://github.com/apier-no/apier-mcp/blob/main/LICENSE).
