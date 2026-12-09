> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/resume-hiring-manager)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/resume-hiring-manager/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🎤 resume-hiring-manager

**A mock interview with a hiring manager built from your resume, scored, with a hire or no-hire verdict. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/resume-hiring-manager)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/resume-hiring-manager?style=social)](https://github.com/milad-ahmd/resume-hiring-manager)
![Category](https://img.shields.io/badge/category-Career-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/resume-hiring-manager/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- resume-hiring-manager
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/resume-hiring-manager /tmp/resume-hiring-manager
mkdir -p ~/.claude/skills && cp -r /tmp/resume-hiring-manager/skills/resume-hiring-manager ~/.claude/skills/
```

**Per project:** copy `skills/resume-hiring-manager` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/resume-hiring-manager/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Interview me for this role
Run a mock interview based on my resume
```

The full workflow, rules and output format are in [`SKILL.md`](skills/resume-hiring-manager/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
