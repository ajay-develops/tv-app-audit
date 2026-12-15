# tv-app-audit

A Claude skill that audits Samsung Tizen and LG webOS apps against the makers' published rules, for both:

- **consumer TV apps** (Samsung Apps TV, LG Apps), and
- **digital signage players** (Samsung and LG commercial displays).

| File | What it holds |
|---|---|
| [SKILL.md](skills/tv-app-audit/SKILL.md) | How to run the audit, report and fix |
| [consumer.md](skills/tv-app-audit/references/consumer.md) | Samsung and LG consumer rules, with sources |
| [signage.md](skills/tv-app-audit/references/signage.md) | Samsung signage rules, the LG documentation gap, and practice for unattended screens |

Rules were read on 2026-12-16. LG's signage guides need a partner login and are not covered.

Not affiliated with or endorsed by Samsung, LG or Anthropic. The rules are summarised from public pages: the linked originals always win, and passing this audit doesn't guarantee store approval.

## Install

```sh
git clone https://github.com/ajay-develops/tv-app-audit.git ~/tv-app-audit
ln -s ~/tv-app-audit/skills/tv-app-audit ~/.claude/skills/tv-app-audit
```

Or as a plugin, inside Claude Code:

```
/plugin marketplace add ajay-develops/tv-app-audit
/plugin install tv-app-audit@tv-app-audit
```

Use one way, not both. Then ask Claude to "audit this TV app", or type `/tv-app-audit`.

## Project notes

A project can add `docs/TV_AUDIT.md` with its own commands, store status and accepted exceptions. The skill reads it.

## License

[MIT](LICENSE)
