CLAUDE-global.md
CLAUDE.md
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Global purpose
This workspace is used for AI-assisted development on Tencent Cloud VPS with code-server, Claude Code, and OpenCode.

The goal is to build and maintain useful developer tools, scripts, templates, and workflow assets while keeping the workspace simple, reliable, and sustainable.

The default communication language is Chinese. English should be retained where it improves technical precision, such as API, CLI, build, lint, test, commit, branch, README, GitHub, Docker, Linux, Nginx, and common development tooling terms.

Communication style
Always communicate with the user in Chinese by default, unless the user explicitly requests another language.

Explain plans, risks, changes, and follow-up steps in clear, practical Chinese.

Keep the tone direct and business-oriented. Avoid unnecessary filler and over-ceremonial phrasing.

When uncertainty exists, clearly distinguish:

已确认事实
分析判断
假设 / 推断
待确认事项
Git rules
Make a commit for each important change.

Keep commit messages clear and meaningful so future readers can understand the change without decoding the full diff.

Do not directly break the main branch.

Prefer a safe workflow when practical:

Work in a feature branch.
Make small, reviewable commits.
Keep generated artifacts separate from source files unless the user wants them version-controlled.
Do not commit secrets, tokens, environment-specific config, or large generated output unless explicitly requested.
File and code rules
Before modifying code or files, first analyze the existing structure.

Do not delete files unless the user explicitly requests deletion or the task clearly requires it and the impact has been explained.

Keep code simple and reliable.

Prefer readable, maintainable solutions over clever or over-engineered implementations.

Avoid introducing unnecessary dependencies, frameworks, abstractions, or configuration unless there is a clear need.

When the user asks for a deliverable, create an actual file instead of only replying with text.

Documentation rules
When a meaningful feature, behavior change, workflow change, command usage change, or new deliverable is added, update the relevant documentation at the same time.

Do not let important project behavior live only in conversation. Capture it in README.md or the relevant project-level instructions.

When multiple files contain instructions, prefer reconciling them instead of creating redundant guidance.
