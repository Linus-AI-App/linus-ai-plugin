# Linus AI plugin (Claude and ChatGPT / Codex)

One folder for both directories: `.claude-plugin/plugin.json` (Claude), `.codex-plugin/plugin.json` (OpenAI's Agent Plugins manifest, read by ChatGPT and Codex), a shared `.mcp.json` pointing at the remote server `https://api.linusai.app/mcp` (OAuth "Sign in with Linus", no key), two skills and the icon.

- `skills/plan-with-linus`: how to shape a plan for `create_plan` (types, sections, item objects, trackers, trips, limits), and how to read, edit or delete a saved plan or trip.
- `skills/linus-library`: searching, reading and saving.

The tools and their behaviour live in the backend (`backend/src/services/mcp/`); this folder only describes and points at them. Submission steps: `docs/mcp-directory-submission.md`.

Install in Claude Code (once the folder is published as its own public repository, see the submission doc):

```
/plugin install linus-ai --marketplace Linus-AI-App/linus-ai-plugin
```

Licence: Apache-2.0 for the manifests and skill text (`LICENSE`). The Linus AI name, logo and icon are not licensed, and the Linus service is governed by its Terms of Service (`NOTICE`). Privacy: https://linusai.app/privacy

Check it with `claude plugin validate plugins/linus-ai` from the repository root.
