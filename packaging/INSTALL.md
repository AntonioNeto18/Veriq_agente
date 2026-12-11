# Installation guide

This package is an **Agent Skill**: a folder with a `SKILL.md` file and a small Python script.
Your AI assistant reads the instructions and runs the script to analyse OpenAPI/Swagger files.

Everything runs locally on your machine (or in your assistant's sandbox).
**The skill never calls your API.** It only reads the spec file and writes output files.

In the steps below, `<skill-name>` is the name of the folder inside the zip:
`openapi-explainer` or `openapi-test-suite-pro`.

---

## 1. Requirements

- **Python 3.10 or newer**
- The Python packages **`pyyaml`** and **`jsonschema`**
- An AI assistant that can **run commands or code** (Claude Code, Claude.ai with code execution,
  or another coding agent)

Install the packages once:

```bash
pip install pyyaml jsonschema
```

On Windows, if `pip` is not found, try `py -m pip install pyyaml jsonschema`.

You do **not** need an API key, an account or an internet connection to analyse a spec.

---

## 2. Install the skill

### Claude Code

1. Unzip the file.
2. Move the `<skill-name>` folder to one of these locations:

   | Location | Available in |
   |---|---|
   | `~/.claude/skills/<skill-name>/` | all your projects |
   | `<your-project>/.claude/skills/<skill-name>/` | only that project (and teammates who use the repo) |

   On Windows, `~` is your user folder, for example `C:\Users\<you>\.claude\skills\`.
3. Check that the file `SKILL.md` sits directly inside the folder:
   `~/.claude/skills/<skill-name>/SKILL.md`
4. Start a new Claude Code session. Claude finds the skill automatically.

### Claude.ai (web and desktop app)

1. Open **Settings → Capabilities** and turn on **code execution / file creation**.
2. In the **Skills** section, choose **Upload skill** and select the `.zip` file as you downloaded it.
   Do not unzip it first.
3. Turn the skill on.
4. In a chat, upload your OpenAPI file and ask your question.

Skills on Claude.ai depend on your plan and settings. If you do not see the Skills section,
check Anthropic's help center for your plan.

### Other AI coding agents

The skill uses the open `SKILL.md` format, which a growing number of coding agents support.

- **If your agent supports skills:** copy the `<skill-name>` folder into its skills directory.
  Each agent documents where that is.
- **If it does not:** put the folder anywhere (for example in your project) and tell the agent:

  > Read `path/to/<skill-name>/SKILL.md` and follow its instructions for this task.

The agent must be able to run Python commands for the skill to work.

---

## 3. Check that it works

From your project folder, run:

```bash
python <path-to-skill>/scripts/veriq.py path/to/your-spec.yaml summary
```

You should see JSON that starts with `"status": "ok"`.

You can also simply ask your assistant:

> Use the OpenAPI skill to summarise `specs/my-api.yaml`.

---

## 4. Example requests

Both editions:

- "List all endpoints in `openapi.yaml`."
- "Which endpoints require authentication?"
- "Explain how to call `POST /users`."
- "Does this spec have broken or external `$ref`s?"

**openapi-test-suite-pro** only:

- "Which positive and negative tests should I write for `POST /users`?"
- "Generate a Postman collection with only the public endpoints."
- "Generate a Postman collection for the `users` tag, with test scenarios."

Postman collections are saved to `./output/` by default. Import the file in Postman with
**File → Import**, then fill in the `baseUrl` variable and any credential variables.
Credentials are always left empty: the skill never invents tokens, passwords or keys.

---

## 5. Good to know

- **The spec file must be inside the folder you are working in.** For safety, the script refuses
  files outside the current directory. To use another folder, set the environment variable
  `VERIQ_SPEC_DIR` to that folder.
- **Change where collections are saved** with the `VERIQ_OUTPUT_DIR` environment variable.
- **Size limit:** spec files up to 10 MB by default. Change it with `VERIQ_MAX_SPEC_MB`.
- **External `$ref`s** (links to other files or URLs) are never downloaded. They are reported as
  a limitation.
- **Authentication results describe the spec, not the server.** "No authentication declared"
  does not prove an endpoint is public in production.
- **Test plans are suggestions.** Nothing is executed. Scenarios marked `hypothesis` are not
  backed by the contract and should be reviewed.

---

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `Missing Python packages: ...` | Run `pip install pyyaml jsonschema` in the same Python your assistant uses. |
| `python` not found (Windows) | Use `py` instead of `python`, or install Python from python.org and tick "Add to PATH". |
| The file is refused as outside the allowed folder | Run from the folder that contains the spec, or set `VERIQ_SPEC_DIR`. |
| Claude Code does not use the skill | Check that `SKILL.md` is directly inside `~/.claude/skills/<skill-name>/`, then start a new session. You can also ask explicitly: "use the openapi skill". |
| Claude.ai cannot install packages | The sandbox may block network access. Allow it in your settings, or ask Claude to check which packages are already installed. |
| `"status": "error"` with a parsing message | The spec itself has a syntax or structure problem. The message says where. |
