# FAQ

**Which agents work with cmds?**
Claude Code, Codex and the Antigravity CLI get notifications, usage and limits in the sidebar; any agent that runs in a terminal works in a cmds pane. See [AI agents](https://github.com/nntokyo/cmds/blob/master/docs/guide/ai-agents.md).

**Do I have to set up the MCP server?**
No. cmds registers `cmds mcp` with Claude Code (each Claude account), Codex and the Antigravity CLI by itself; Settings › Agents turns that off. Agents in cmds terminals then open pages in browser panes, show files, run commands in panes beside theirs and more.

**What is the skill catalog?** (next release)
Step-by-step guides cmds' MCP server gives agents (checking pages, running dev servers and tests, showing results, signing in safely, …). Turn them on or off in Settings › Skills; the recommended ones are on from the start. Nothing to install. See [Skill catalog](https://github.com/nntokyo/cmds/blob/master/docs/guide/ai-agents.md#skill-catalog).

**Can agents read my saved passwords?**
No. Browser-pane passwords are kept in your login Keychain; agents cannot read them through the CLI, the API or MCP. An agent may ask to sign in with `browser_sign_in`: you allow it in cmds, pick the account and confirm with Touch ID, and cmds fills the form; the agent never gets the password. Passwords never go to the iPhone either.

**How do updates work?**
cmds checks cmds.n-n.tokyo once a day and installs a downloaded update when it quits; cmds › Check for Updates… installs it now. Your workspaces, panes and sign-ins are kept.

**What does the iPhone / iPad companion do?**
It pairs with your Mac and shows the workspaces and what each agent is doing, notifies you when one needs you, lets you answer, run schedules and ask the Mac's assistant by voice. See [iPhone and iPad](https://github.com/nntokyo/cmds/blob/master/docs/guide/iphone.md).

**Where do I report a bug or ask for a feature?**
In the [issues](https://github.com/nntokyo/cmds/issues).
