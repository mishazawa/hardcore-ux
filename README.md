# hardcore-ux

An agent skill for UX decisions: how an app behaves, not how it looks.

It walks the agent through the core task, every state of every screen, hostile edge cases and a fixed set of rules (speed, forgiveness, navigation, input, errors, consistency, access), then cuts steps and writes a decision log. Palettes, fonts and visual trends are deliberately out of scope.

Use it to design a new flow or audit an existing UI (code, screenshots or a running app).

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for most agents:

```sh
npx skills add mishazawa/hardcore-ux
```

Manually, copy the skill folder into your agent's skills directory:

```sh
# Claude Code
cp -r skills/hardcore-ux ~/.claude/skills/

# Codex and other agents that read ~/.agents/skills
cp -r skills/hardcore-ux ~/.agents/skills/
```

For the Claude app, zip `skills/hardcore-ux` and upload it as a skill.

## Use

Ask for it by name, or just ask a UX question:

- "Use hardcore-ux to design the checkout flow"
- "Audit the settings screen in `src/settings/` for friction"
- "Should deleting a project ask for confirmation or offer undo?"

## License

MIT
