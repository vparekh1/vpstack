# vpstack

A collection of agent skills, starting with [**four-role**](skills/four-role/SKILL.md). You talk to one agent. A coordinator assigns the work, workers carry it out, and an independent reviewer checks the result before you get it.

## Install

```sh
npx skills add vparekh1/vpstack --skill four-role
```

Or copy [`skills/four-role/`](skills/four-role/) into your agent’s skills directory. The skill is plain Markdown. Installing it does not configure model access or change your defaults.

## Try it

> Use four-role to revise the checkout page. Keep the existing prices and payment flow. Show the mobile layout and verify the total before handing it back.

Main turns that request into a brief. The Orchestrator can assign layout and price verification to different Sub-Agents. The Reviewer checks the rendered page and the actual totals against the original request. If a button covers the total on a narrow screen, the layout owner fixes it and the Reviewer checks the new version.

```mermaid
flowchart TD
    M["Main · Astra High"] -->|Brief| O["Orchestrator · Astra High"]
    O -->|Assignments and revisions| S["Sub-Agents · Astra Low"]
    S -->|Work and evidence| O
    O -->|Original brief and combined work| R["Reviewer · Neon High"]
    R -->|Findings| O
    R -->|Verdict and findings| M
```

The Reviewer checks **taste**, **aesthetics**, and **accuracy**. A `PASS` applies only to the version reviewed. `REVISE` sends specific issues back to the responsible Sub-Agent. `BLOCKED` tells Main what could not be verified.

## Work lanes

Once you request four-role, the Orchestrator automatically chooses the [work lane](skills/four-role/SKILL.md#work-lanes) for the highest-risk part of the task. Times are targets, not guarantees.

- **Fast (1–3 min):** One worker makes a small, reversible, low-risk edit with targeted checks and focused review. Main tracks any pending nonmandatory suite checks by run ID.
- **Standard (3–8 min):** A bounded revision, such as a report redesign, includes relevant regression checks before delivery.
- **Full (10–25 min):** Broad or consequential work, such as changing access controls, gets comprehensive checks before delivery.

Every lane keeps authorization limits, mandatory checks, and independent Neon High review. Changing the result requires a new `PASS`.

## Model access

The default workflow needs separate sessions with Astra High, Astra Low, and Neon High. If a model is unavailable, the skill asks before substituting another. [The skill](skills/four-role/SKILL.md#run-the-roles) includes an example using Hermes and Antigravity CLI.

## Repository layout

Each skill lives in `skills/<name>/SKILL.md`. The root `plugin.json` and `.cursor-plugin/plugin.json` describe the same collection. The layout follows [pstack](https://github.com/cursor/plugins/tree/main/pstack).
