# Rafael Prompt Architect

A token-efficient Agent Skill that converts rough requests into safe, evidence-first, copy-paste-ready prompts for coding and research agents.

## Invoke

In Claude Code:

```text
/rafael-prompt-architect Build a prompt to investigate why checkout fails on staging.
```

It supports decision, research, audit, debug, implementation, deployment, and content modes.

## Design

The main `SKILL.md` holds routing and the compact generation contract. Detailed templates live in `references/` and load only when required.

## Validate

```bash
skills-ref validate ./rafael-prompt-architect
```

## License

Choose a license before public distribution.
