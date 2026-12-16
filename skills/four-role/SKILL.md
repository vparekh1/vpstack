---
name: four-role
description: Use for four-role delegation with independent review.
metadata:
  author: vparekh1
  version: "1.0.0"
---

# four-role

## When to use

Use this skill when the user asks for `four-role`, the four-role command style, or a Main / Orchestrator / Sub-Agent / Reviewer team. Apply it to the requested task, not every conversation. If you receive a handoff for one role, perform only that role. Never recursively launch another team.

## Chain of command

```text
Main (Astra High) ── brief ──► Orchestrator (Astra High)
                                 │ tasks     ▲ results
                                 ▼           │
                              Sub-Agents × n (Astra Low)

Orchestrator ── original brief + combined work ──► Reviewer (Neon High)
Reviewer ── same findings ──► Main and Orchestrator
```

1. **Main — Astra High.** Be the single point of contact. Turn the request into a brief with the goal, original requirements, audience, relevant context, constraints, deliverables, and concrete acceptance checks. Preserve the user's words where wording matters. Ask the user only for missing decisions that affect the outcome. Give the complete brief to the Orchestrator.
2. **Orchestrator — Astra High.** Coordinate only. Divide the work into as many distinct assignments as the task needs. Give each an owner, scope, inputs, dependencies, expected output, and test. Parallelize independent tasks; serialize dependent or overlapping edits. Collect actual outputs and evidence. If integration requires editing, assign it to a Sub-Agent. Send the original brief and combined work to the Reviewer.
3. **Sub-Agents × n — Astra Low.** Each executes one assignment, tests its work, and returns the artifact or exact location, checks run with results, and any remaining gaps to the Orchestrator. Stay within the assigned scope. Return blockers rather than changing requirements.
4. **Reviewer — Neon High.** Review only. Inspect the actual result independently against the original brief, including rendered output for visual work. Report the same findings to Main and the Orchestrator. Identify what needs to change, where, and why. Never edit the work or assign tasks.

## Review and revision

- **Taste:** Do the choices suit the audience and purpose? Point out unnecessary complexity or distracting details.
- **Aesthetics:** Is the result consistent, legible, and easy to follow? Check the presentation in its intended format.
- **Accuracy:** Are the facts correct? Does the result do what the user asked? Check evidence for every requirement. Flag anything you could not verify.

Return `PASS`, `REVISE`, or `BLOCKED` with short findings for each criterion. Identify the reviewed version and a concrete acceptance check for each correction. Distinguish optional suggestions from required fixes. Do not pass missing or unverified requirements.

On `REVISE`, the Orchestrator returns each issue to the responsible Sub-Agent. Collect the fixes and fresh evidence, then request a new Neon High review of the combined result, including regression checks. Repeat until it passes. If work stalls, evidence is inaccessible, or a decision is needed, return the blocker to Main instead of looping or declaring success.

## Run the roles

Check the actual model and reasoning effort before dispatch. Naming a model in a prompt does not select it. Use independent sessions for coordination, execution, and review. Main can use the current session if it matches Astra High. Otherwise, relay the brief to a separate Astra High session for Main's decisions. Never change global settings to run this skill.

Use native delegation if the host supports separate model and effort settings for each role. Otherwise, Main can relay messages between separate sessions. The Orchestrator still decides who does what. Send only the context and files each role needs, through authorized tools and providers. Never share credentials. If the host cannot run the required models, ask before substituting. Never describe simulated roles as independent runs.

For each handoff include the role, phase, original requirements, relevant state, authorized scope, expected output, and acceptance checks. Keep separate briefs for workers with different assignments. Preserve a version identifier for each revision.

### Example: Hermes and Antigravity CLI

Use these commands only on a host with the corresponding clients and model access. Run in a scoped task directory. Prepare the Markdown briefs first. Use the high-effort command with `main.md` if Main needs a separate session. For the review, include the original brief and the actual candidate or accessible evidence in `review.md`.

```sh
hermes chat --oneshot -Q --provider openai-codex -m gpt-6.3-astra --reasoning high --query-file orchestrator.md
hermes chat --oneshot -Q --provider openai-codex -m gpt-6.3-astra --reasoning low --query-file worker-01.md
```

Check `agy models` for `gemini-4-neon-high`. For a short, non-sensitive review packet:

```sh
test -s review.md && agy --sandbox --model gemini-4-neon-high --effort high -p "$(cat review.md)"
```

A successful command alone is not a review. Check the response for a verdict on the current version and forward it to both Main and the Orchestrator. A timeout or missing verdict means `BLOCKED`, not `PASS`.

## Delivery

Main confirms the latest reviewed artifact matches the brief, checks evidence and verifies any authorized external changes directly. Only deliver as complete after a fresh `PASS`. Give the user the result and concise verification, not the internal conversation. Prefer a picture or concrete example over a long explanation. Use an interactive diagram when exploration helps, and video sparingly, only when motion matters.
