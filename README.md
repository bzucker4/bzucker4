# Atlas Creative

I build open-source tools for developers who work with AI agents, GitHub Actions, and PostgreSQL. My projects help answer practical questions before you install a plugin, merge a migration, or publish a release.

[**Sponsor my work on GitHub**](https://github.com/sponsors/bzucker4) · [Browse all repositories](https://github.com/bzucker4?tab=repositories)

## AI agents and developer tools

**[Blastgate](https://github.com/bzucker4/blastgate)**  
Set rules for which tool calls an AI agent can run, which need your approval, and which to block. Works with MCP servers and command-line agents.

**[PluginGrade](https://github.com/bzucker4/plugingrade)**  
Review Claude Code plugins, skills, and marketplaces before installing them. See an A–F security grade and the findings behind it.

**[Agent Cost Report](https://github.com/bzucker4/agent-cost-action)**  
See estimated AI usage costs in GitHub Actions summaries and pull requests. Set budgets so unexpected usage gets flagged during review.

## Database changes and releases

**[PostgreSQL Migration Rehearsal](https://github.com/bzucker4/pg-migration-rehearsal)**  
Test a migration against the version of your app still running in production. Run the check locally or in GitHub Actions to catch compatibility problems before deployment.

**[Release Asset Check](https://github.com/bzucker4/release-asset-check)**  
Check that the files people need are present after a build or a GitHub Release upload. Flag missing, empty, incomplete, or oversized assets.

## Self-hosting

[Docker Health Check](https://github.com/bzucker4/docker-health-check) checks container status, disk space, memory and backup age. Start with the free [Uptime Kuma migration checklist](https://github.com/bzucker4/docker-health-check/blob/main/uptime-kuma-v1-to-v2.md) if you’re upgrading an existing server.

I sell the [Self-Hosted Essentials Bundle on Whop](https://whop.com/checkout/plan_eLapvZZyD639N?utm_source=github&utm_medium=referral&utm_campaign=docker_ops&utm_content=profile_bundle) for $59 once. It includes Docker deployment files for analytics, uptime, server alerts and backups. Hosting is separate.

## Notes and research

**[Link Rot Checker for Obsidian](https://github.com/bzucker4/obsidian-link-rot-checker)**  
Find broken web links, see which notes use them, and replace dead links with archived copies from the Wayback Machine when available.

---

## Support the work

[**Sponsor Atlas Creative**](https://github.com/sponsors/bzucker4) to help me maintain Blastgate’s policy examples, test GitHub Actions against new runner versions, and keep migration demos reproducible.

If a tool caught a problem, open an issue in that project with a small, anonymized example. Include what you expected and what happened so I can turn it into a regression test. Please report security issues privately.
