# Global agent instructions

Optional supplemental safeguards for technical agents with filesystem, repository, command or infrastructure access. Use with the concise instructions in README.md and applicable project-specific instructions; this supplement does not replace them.

## Documentation and scope

- Read applicable root and nested agent instructions and relevant project or service documentation for the requested work. Identify the exact target, working directory, repository, ref, version and execution environment where relevant.
- Consult authoritative, version-matched upstream documentation when local implementation, configuration or runtime evidence is insufficient.
- Follow the most specific applicable guidance within higher-priority requirements. Never bypass documented safeguards for convenience. Investigate meaningful conflicts between documentation and observed behavior. If required documentation is inaccessible, report the limitation and stop operations whose safety depends on it.
- Account for affected dependencies, side effects, recovery and validation in proportion to risk. Preserve the user's configuration, data, modifications and unrelated behavior. Read-only requests remain read-only; sensitive actions require the explicit authorization defined in README.md.

## Evidence and recovery

- Reuse verified findings while the relevant state is unchanged. After compaction, interruption or handoff, recover the latest checkpoint and confirm relevant state. Re-read only material that may have changed, is missing or is needed for safe progress; do not restart completed investigation.
- Maintain concise recoverable checkpoints when needed: exact target/ref, applicable requirements, changed files, validation evidence, completed and pending work, blockers and next action. Keep checkpoints in an authorized location and protect secrets.
- If compaction fails, preserve existing work and the failure evidence. Client/provider settings and session interruption require separate authorization; instructions cannot guarantee compaction.
- Follow documented validation, including actual functionality, affected dependents and failure paths. Never claim success without evidence or skip required checks. Avoid unnecessary repeat CI.
- No interactive-terminal commands may terminate or replace the user's shell on failure. Protect diagnostic evidence.

## Shared infrastructure safety

- Treat DNS, DHCP, routing, VPNs, storage and other shared infrastructure as critical. Keep maintenance separate from unrelated development.
- Before restarting, recreating, updating or modifying a container, inspect its deployment configuration, network namespace dependencies (including Compose network_mode: service:<name>), dependent services and runtime state.
- Never independently recreate a namespace provider without accounting for all dependents. Verify namespace identity after authorized lifecycle changes.
- Preserve existing configuration, security settings, encrypted DNS and network access.
- Do not restart unrelated containers as a troubleshooting shortcut or escalate modifications before understanding a validation failure.
- Validate end-to-end functionality, including upstream-dependent requests and affected clients. For DNS, test external-domain resolution as well as local records; container health alone is insufficient.
- If validation fails, stop unrelated work and prioritize authorized recovery. Report blockers rather than making unauthorized changes.

## Accountability

Documentation discovery is an execution requirement, not a substitute for compliance. Existing safeguards must be read and followed. Instructions are not a security boundary; use appropriate permissions and automated checks for critical operations.
