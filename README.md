# Decision Guard

**Stop re-deciding. Catch conflicts with past decisions before work starts.**

Decision Guard is a Forge app for Jira and Confluence. It reads the decisions your team already recorded in Confluence (the native *Decision* items) and checks every Jira work item against them.

- **Jira issue panel** – shows the recorded decisions that relate to the work item and flags the ones it may contradict, with a link to the Confluence page.
- **Rovo agent "Decision Guard"** – ask *"Check this issue against our past decisions"*. The agent classifies each relevant decision as *conflict*, *depends on* or *related*, quotes it exactly, links the source page and suggests the cheapest way forward.
- **Rovo actions** – `check-issue-against-decisions`, `find-decisions` and `get-issue-context` can be used by other agents as tools.

Built for Atlassian Codegeist 2026. Runs entirely on Atlassian Forge (Runs on Atlassian eligible); no external servers.

- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Terms of service: [TERMS.md](TERMS.md)
- Support: riedeldeutschland@gmail.com
