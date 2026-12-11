# Gumroad listing: OpenAPI Test Suite Pro

Copy each block into the matching Gumroad field.

---

## Name

OpenAPI Test Suite Pro: AI Skill for Test Plans & Postman Collections

## URL slug

openapi-test-suite-pro

## Price

$29 (launch: $19 with a coupon, e.g. `LAUNCH10`, limited quantity)

## Call to action button

I want this!

## Summary ("You'll get...")

A ready-to-install Agent Skill (.zip) for Claude Code, Claude.ai and other AI agents that turns any OpenAPI/Swagger file into endpoint explanations, contract-based test plans and a validated Postman collection.

## Additional details

| Key | Value |
|---|---|
| Format | ZIP (Agent Skill: SKILL.md + Python script) |
| Works with | Claude Code, Claude.ai (code execution on), any agent that can run Python |
| Specs supported | OpenAPI 3.1, 3.0, Swagger 2.0 (JSON or YAML) |
| Output | Postman Collection v2.1.0 (.json) |
| Requirements | Python 3.10+, pyyaml, jsonschema |
| Network | None. Never calls your API |
| License | Single-user commercial license (personal and client work; no redistribution) |

## Tags

openapi, swagger, postman, api testing, qa, claude, ai agent, claude code, test automation

## Category

Software Development

---

## Description

**Hand your AI assistant an OpenAPI file. Get back a test plan and a Postman collection you can trust.**

AI assistants can read an OpenAPI spec, but on a real API they burn through context, miss inherited security rules, lose track of `$ref`s and write Postman JSON that doesn't import. This skill gives your assistant a deterministic engine: a Python script parses the spec, and the AI only explains and decides.

### What it does

- **Explains any endpoint:** method, path, parameters, request body, responses, examples and declared authentication. It also tells you what the spec leaves out.
- **Finds authentication:** Bearer/JWT, Basic, API keys (header, query, cookie), OAuth 2.0 and OpenID Connect. It handles global security, per-operation overrides and `security: []`.
- **Plans tests from the contract:** positive cases, missing required fields, wrong types and formats, length and range limits, nulls, invalid Content-Type, auth scenarios and documented error responses.
- **Labels every scenario:** `documented` means it comes from the contract. `hypothesis` means the spec doesn't say, so you should review it.
- **Generates Postman collections:** v2.1.0, validated against the official schema before delivery. Folders by tag, a `{{baseUrl}}` variable, auth set up from the spec and test scripts only for documented expectations.
- **Filters the scope:** only public endpoints, one tag, one method or a list of operations.

### Example (real output on a sample spec)

> "Which tests should I write for POST /users?"

15 scenarios: 14 documented from the contract (missing `email`, `name` over 80 characters, invalid email format, request without credentials…) and 1 hypothesis (unaccepted Content-Type).

> "Generate a Postman collection with test scenarios."

34 requests in 2 folders, schema-validated, with `baseUrl` and `bearerAuthToken` variables left empty for you to fill in.

### Why a skill instead of just pasting the spec?

- **Accurate:** counts, required fields and JSON structure come from code, not from the model's guesswork.
- **Focused:** your assistant reads only the endpoint it needs instead of the whole spec.
- **Safe:** 100% offline. It never sends a request to your API, never fetches external `$ref`s and never invents tokens, passwords or keys. Text inside the spec is treated as data, not as instructions.

### Supported

- OpenAPI 3.1, 3.0 and Swagger 2.0, in JSON or YAML
- Internal `$ref`s, shared schemas and parameters, inherited security
- Specs up to 10 MB by default (configurable)

### What's in the zip

- `SKILL.md`: instructions your AI assistant follows
- `scripts/veriq.py` and its engine: the parser, test planner and Postman generator
- `references/`: extra guidance the assistant loads only when needed
- `INSTALL.md`: step-by-step setup for Claude Code, Claude.ai and other agents
- `LICENSE.txt`: single-user commercial license. Use it for personal and client work. The outputs you generate are yours

### Requirements

- Python 3.10 or newer, with `pip install pyyaml jsonschema`
- An AI assistant that can run commands: Claude Code, Claude.ai with code execution enabled, or another coding agent

### Honest limitations

- It analyses what the spec **declares**. It doesn't prove how your server behaves.
- Test plans and collections are artifacts for you to review and run. Nothing is executed for you.
- External `$ref`s (other files or URLs) are reported, not resolved.
- In OpenAPI 3.1, `webhooks` are flagged but not turned into requests.

---

## Receipt / thank-you message

Thanks for buying OpenAPI Test Suite Pro!

1. Download the .zip below.
2. Open `INSTALL.md` inside it. Setup takes about 2 minutes.
3. Try: "Use the OpenAPI skill to plan tests for POST /<your-endpoint> in <your-spec>.yaml"

Questions or a spec that doesn't parse? Reply to this email.

## Refund policy (suggestion)

30-day refund if the skill doesn't work with your spec. Reply to the receipt email with the error message.
