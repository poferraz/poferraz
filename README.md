# Paulo Ferraz

I build AI tools, agent skills, and local guardrails for people who want useful results without becoming developers. I choose the problem, define what a trustworthy result looks like, and review what gets published. I use AI assistants to help write and test the code.

## Decisions behind my projects

- **max-agent.** Always-on instruction files quietly burn context and cache budget before real work starts. I bounded the always-on prefix to 423 tokens, moved specialized rules and read-only subagents to load on demand, compiled deterministic 4-event safety hooks under the 32 KB limit, and tied claims to a 47-source provenance registry with 198 unit tests. [Live showcase](https://poferraz.github.io/max-agent/) · [Source registry](https://github.com/poferraz/max-agent/blob/main/SOURCES.md)
- **Career Ops.** Pasting a résumé into a blank chat usually produces polished clichés. I structured the skill to run an interview first to surface real work, route across 10 focused playbooks, and score drafts against a 50-point anti-slop gate with T1–T3 evidence tiers—all locally in plain Markdown with no paid APIs. [Website](https://career-skill.vercel.app/) · [Evidence tiers](https://github.com/poferraz/career-ops/blob/main/docs/trust-tiers.md)
- **Make Prompt Better.** Some rewrites dropped the user’s deadline or priority. I kept those details as explicit requirements, added tests for the examples that had lost them, and published an interactive study reporting where historical experiments helped and where they regressed. [Interactive study](https://make-prompt-better.vercel.app/) · [The correction and its tests](https://github.com/poferraz/make-prompt-better/pull/22)
- **AllowAgent.** I replaced the original developer console with a customer dashboard. Someone reviewing a proposed payment can see the recipient, proposed amount, spending rule, and next action together, while optional connection credentials stay in memory for the current session only. [The dashboard change](https://github.com/poferraz/allowagent-mcp/commit/45b7ce1d5e53685923b5e414edf749e11ea04e52)
- **Treeways.** Early versions generated trail previews from Vancouver’s public tree inventory. I decided to publish walking routes only after editorial review, approved the first three trails, and made the guide state clearly what city data cannot confirm—including bloom dates and edibility. [Explore Treeways](https://treeways.vercel.app/) · [Treeways and my role](https://github.com/poferraz/treeways#my-role)

## More projects

| Project | What you can use it for | Access |
| --- | --- | --- |
| [Burnrate](https://github.com/poferraz/burnrate) | Route Google Antigravity tasks across models, effort tiers, and read-only Flash subagents so 5-hour and weekly quotas last longer. | Antigravity plugin |
| [Doublecheck](https://github.com/poferraz/doublecheck) | Run local security and architecture code reviews that separate confirmed findings, unresolved candidates, and incomplete coverage. | [npm](https://www.npmjs.com/package/@poferraz/doublecheck) |
| [vibe-fence](https://github.com/poferraz/vibe-fence) | Check coding-agent actions and staged Git changes locally for risky patterns, with plain-language explanations and zero runtime dependencies. | [npm](https://www.npmjs.com/package/vibe-fence) |
| [Systematic Innovation](https://github.com/poferraz/systematic-innovation) | Use a portable agent skill to generate causally distinct options under real constraints, and inspect its evaluation reports. | Agent skill |
| [GitStars Map](https://github.com/poferraz/github-stars-visualizer) | Explore your starred GitHub repositories in a local, Windows 95-style interactive map. | Web app |
