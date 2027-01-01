<img src="prqt-logo.svg" alt="PRQT" width="160">

# PRQT: Pull Request Quality Tracker

### _Your agents write the code. PRQT keeps it honest._

**Know a pull request is good before you merge it.**

PRQT checks every pull request against the standards your team sets, whether a person or an AI agent wrote it. The results appear as checks on GitHub, where you already review.

Ensuring seamless code quality, test validation and security checks for the agentic development era.

## What it checks

- **Coverage:** are the lines you changed tested, and did overall coverage drop?
- **Quality:** does the change add new issues or overly complex code?
- **Security:** does it bring in risky code, exposed secrets or vulnerable packages?
- **Tests:** what ran, what failed and what's flaky?
- **Agentic Readiness:** is your codebase in best health for AI-led development?

Every repository gets grades from A to F, so you can see where to improve next.

## Built for people and their agents

Connect Claude Code, Codex and other agents to PRQT over MCP. They can see what's holding a pull request back, fix it automatically and check again.

## Built for your convenience

- Works with your existing code linters and their config files. Nothing locks you into PRQT.
- Complements and bolsters your current Git-based workflow.
- Respects your privacy and intellectual property of your codebases:
  - No tracking.
  - No analytics.
  - No upsell.
  - **No source code is ever stored or saved by PRQT.**
- Cloud-based code analysis runners, or self-host your own runners on your infrastructure. Your choice.
- Self-hosted analysis runners can run behind a firewall, no open ports required. They only make outgoing secure connections to PRQT.

## Connect your tools, via PRQT

Connect your codebase to various tools, to trigger certain actions or processes via PRQT.

- **Messages:** send a chat notification via Slack, Telegram, Discord, Telegram and others based on certain triggers (e.g. 'critical' security issue appearing)
- **Issues:** will log an issue to your projects' backlog in Jira, Trello, Linear and GitHub, with supporting information.
- **Software Factories:** will pass full context of a quality/security/coverage/test issue or drop in standards, then pass to your software factory of choice for an AI agent to pickup
- **Metrics:** allow you to expose stats, metrics and grades from your codebase to Prometheus/Grafana

## Languages

PHP, JavaScript, TypeScript, Python, Rust, Swift, Kotlin, Java, C#, C, C++ and Bash.

With more to come.

## Join the private beta

PRQT is in private beta for teams on GitHub. GitLab and BitBucket available soon.

Drop us a line at [quality@prqt.dev](mailto:quality@prqt.dev) if you're interested.
