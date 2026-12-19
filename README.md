<p align="center">
  <img src="ascii-portrait.png" width="720" alt="ASCII portrait">
</p>

#### [ruijie_skills](https://github.com/ruijiezh67/ruijie_skills)

Claude Code is an AI assistant that reads, edits and runs code in your project. These skills are add-on instructions for it that make its work checkable. Install them with `/plugin marketplace add ruijiezh67/ruijie_skills`.

| skill | what it does |
|---|---|
| **notary** | Every number the agent reports (accuracy, cost, test counts) must point to where it came from: a file and line, a command's output, or a calculation. A checker verifies each one, and anything not measured is written N/A, never 0. In a small test where a result was silently re-run, the agent reported the outdated number in 6 of 6 runs without notary and 0 of 6 with notary and its hooks (checks that run automatically). |
| **decoy** | *In development.* Fake test data from ranges reserved by published standards, made by a seeded script and checked by a linter. |
| **shift&#8209;change** | *In development.* Hands work over to your next session, or to a collaborator's agent. |
| **runcard** | *In development.* Shows every setting a costly run will use, and asks once. |
| **runway** | *In development.* Plans heavy work around Claude's usage limits. |

Contributor to [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) (148k stars): authored the [notary](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/notary) skill ([merged](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1270)).

#### [modfence](https://github.com/ruijiezh67/modfence)

For Python projects: maps the code as modules, keeps the coding agent inside the module a task needs, and asks instead of guessing when your request leaves a setting open.

#### [can-an-agent](https://github.com/ruijiezh67/can-an-agent)

Small, sourced experiments on what AI agents can and can't do: can an agent close the books, and can it post on 26 platforms.
