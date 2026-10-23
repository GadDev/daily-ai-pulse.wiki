# Daily AI Pulse

**Signal over noise in AI.**

Daily AI Pulse is an independent, evidence-led publication for software engineers and technically curious readers. We follow what is changing in AI, explain why it matters, and turn credible developments into useful engineering knowledge—not another feed of product announcements.

**[Read the publication](https://daily-ai-pulse-db253.web.app/)** · **[Explore Tools & Guides](https://daily-ai-pulse-db253.web.app/guides/)** · **[Browse the source repository](https://github.com/GadDev/daily-ai-pulse)**

---

## From research to publication

![Editorial notes and research papers moving through an arch toward publication.](https://raw.githubusercontent.com/wiki/GadDev/daily-ai-pulse/images/from-notes-to-publication.png)

![Illustrated Daily AI Pulse workflow: editorial research, candidate decisions and illustration review lead to a draft pull request, human approval and Firebase Hosting.](https://raw.githubusercontent.com/wiki/GadDev/daily-ai-pulse/images/daily-ai-pulse-publishing-workflow.png)

*Editorial workflow illustration, updated October 2026. The illustration summarizes the process; the [detailed orchestrator reference](https://github.com/GadDev/daily-ai-pulse/wiki/Daily-AI-Pulse-Orchestrator) explains the exact rules, decision branches and checks.*

### How a daily edition comes together

1. **Discover and verify.** A ChatGPT scheduled task reads the repository's current editorial contracts, researches credible primary sources, and checks previous coverage for duplicates.
2. **Decide and record.** Candidates are classified as **selected**, **watch**, or **rejected/already covered**. A dated ledger preserves the decision and its evidence, including what was *not* published.
3. **Prepare the edition.** Selected stories are verified again, drafted, and paired with reviewed editorial WebP illustrations. French translations are included only when their review and source-freshness requirements are met.
4. **Validate a draft PR.** The workflow prepares one canonical draft pull request. Existing editorial checks, content validation, build and browser tests run where available; failures remain visible.
5. **Keep the human in control.** An editor reviews the story, claims, artwork and test evidence. **The orchestrator never merges or publishes on its own.**
6. **Deploy.** A human-approved merge to `main` triggers the Astro/Pagefind build and deployment to **Firebase Hosting**.

**A quiet news day is valid.** When no candidate is publishable, the workflow can create a **ledger-only draft PR**. It never invents news to fill an edition.

For the decision tree, illustration reuse/generation, error paths and human handoff, see **[Daily AI Pulse Orchestrator](https://github.com/GadDev/daily-ai-pulse/wiki/Daily-AI-Pulse-Orchestrator)**.

## Find your way around

| I want to… | Start here |
| --- | --- |
| Understand the daily editorial workflow | [Daily AI Pulse Orchestrator](https://github.com/GadDev/daily-ai-pulse/wiki/Daily-AI-Pulse-Orchestrator) |
| Understand the publication's standards | [Editorial Guide](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/EDITORIAL.md) |
| See how stories are selected and checked | [Decision Engine](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/DECISION_ENGINE_V1.md) · [PR Preparation](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/PR_PREPARATION_V1.md) |
| Explore the visual language | [Visual Constitution](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/VISUAL_CONSTITUTION_V1.md) · [Illustration System](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/ILLUSTRATION_SYSTEM_V1.md) |
| Learn how French content is handled | [Bilingual Editorial Workflow](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/translations/DAILY_BILINGUAL_WORKFLOW.md) |
| Explore evergreen tutorials and reviews | [Tools & Guides](https://daily-ai-pulse-db253.web.app/guides/) · [Editorial Contract](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/TOOLS_AND_GUIDES_V1.md) |
| Understand the independent guide orchestrator | [Tools & Guides Orchestrator](https://github.com/GadDev/daily-ai-pulse/blob/main/docs/editorial/TOOLS_AND_GUIDES_ORCHESTRATOR_V1.md) |
| Set up or contribute to the codebase | [Repository README](https://github.com/GadDev/daily-ai-pulse#readme) · [Open issues](https://github.com/GadDev/daily-ai-pulse/issues) |

## Two editorial workflows, one publication

**Daily AI Pulse** covers noteworthy developments. Its news orchestrator works with daily candidate ledgers, stories and edition manifests.

**Tools & Guides** provides more durable tutorials, technical reviews and explainers. Its separate orchestrator maintains its own ledger and draft PR workflow. It does **not** alter daily news decisions or automatically publish guides.

Both follow the same commitments: **sources before claims, clear explanations, thoughtful visuals, honest uncertainty, and human editorial approval**.

## What lives where?

- **ChatGPT scheduled tasks** coordinate research and draft preparation; their schedules and execution history live outside this repository.
- **GitHub** stores canonical editorial contracts, content, decision ledgers, illustration reviews and pull requests.
- **GitHub Actions** validates changes and runs the post-merge release pipeline.
- **Firebase Hosting** serves the Astro-built publication. GitHub Pages is a legacy destination, not the current production host.

> **Editorial boundary:** A prepared draft PR—or even passing CI—does not mean an article has been published. Publication requires a human-approved merge and a successful deployment.

---

*This wiki is a readable guide to the project, not a competing source of truth. When a workflow changes, check the current contracts in `main` and update the relevant wiki pages. Workflow illustration and overview reviewed 23 October 2026.*
