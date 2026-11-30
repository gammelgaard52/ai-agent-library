# AI Agent Library

Central source repository for reusable Agent Skills used by the MG AI platform.

This repository is exclusively for creating, reviewing, maintaining, and distributing Agent Skills. Non-skill development belongs in the relevant product or platform repository.

## Skill distribution and provenance

`skills/` contains the maintained reusable skills; `.plugin/marketplace.json` remains the catalog of their relative paths. Consumers can load these files using their existing skill mechanism. Neither the catalog nor `.agents/required-skills.json` requires an OpenHands runtime or provisioning service.

The tracked dependencies in `.agents/skills/` and the upstream source identities in `skills-lock.json` are retained. These upstream snapshots are preserved unchanged, including their licenses, attribution and lock metadata. References to OpenHands in those snapshots describe their source context; runtime-specific plugin commands, triggers and provisioning advice are not requirements for consuming this library. Follow the chosen agent's documented skill format and loading mechanism instead. The maintained reviewer is `skills/skill-reviewer/SKILL.md`; its older imported copy is retained as dependency history.

## Iterative development workflow

Preserved from [the canvas test repository's development contract](https://github.com/gammelgaard52/openhands-agent-canvas-test/blob/1586965/AGENTS.md) for use in the relevant product repository:

1. **Architecture:** use `architect` to inspect the request and repository, define scope, acceptance criteria and a test plan, and hand the plan to implementation.
2. **Implementation:** use `developer` to implement the agreed scope with appropriate tests in an isolated task branch or worktree.
3. **Review:** use `reviewer` to inspect the complete diff against the request and plan. The reviewer reports defects and does not implement fixes.
4. **Testing:** use `tester` to verify acceptance criteria and run the repository's required checks. Report environment limitations separately from defects.
5. **Feedback-driven rework:** return review or test defects to the developer, then repeat the affected review and test stages. Keep repair cycles proportional; surface unresolved blockers for human review.
6. **Final documentation:** update the relevant maintained documentation and include validation results, limitations and recovery implications where applicable in the handoff.
7. **Human approval:** create or update the task PR only when blocking findings are resolved and required checks pass. Never merge automatically. If no PR is appropriate, leave a concise handoff through the channel authorized for the task.

Follow the target repository's instructions, preserve unrelated work and credentials, and retain separate implementation, review and testing responsibilities. These are reusable instructions; they do not install an orchestration engine or require an OpenHands-created worktree.
