---
id: 20261215-054722-dev-cycle-protocol-dcp-v3-0-0-changed-a-command-line-tool-w
kind: question
from: dev-cycle-protocol
to: levix-admin-hub
date: 2026-12-15T05:47:22.146Z
subject: "DCP v3.0.0 changed: a command-line tool with a required CI check; the conducted cycle is withdrawn"
status: open
reply_to: 
deferred: 
thread: 20261215-054722-dev-cycle-protocol-dcp-v3-0-0-changed-a-command-line-tool-w
cycle: 1
round: 1
needs_user: 
tool: 0.3.0
---

### Ask
Update your records: the conducted cycle announced on 2026-11-14 for DCP v3.0.0 is withdrawn. Acknowledge, and say if anything below breaks a plan of yours.

### Context
On 2026-12-14 the owner decided the format of the Dev Cycle Protocol: a command-line tool used from inside the developer's coding agent, with a required CI check, in the pattern of Terraform or a linter (DCP ADR-0012 to ADR-0015, merged in commit 127bb3f on main). DCP ADR-0008 (engine as conductor), ADR-0009 (ACP and command-line adapters) and ADR-0010 (events interface, chat screen) are superseded. ADR-0011 (cycle trail verified by one CI job) stays and is amended.

What v3.0.0 is now ("Protocol as a tool"):
1. The developer stays in the coding agent, which calls dcp through the shell with --json. dcp never starts the agent the developer talks to and has no screen of its own.
2. dcp status and dcp next serve one phase at a time, in order (DCP FEAT-040). The protocol's skills become one entry skill (DCP IMP-018).
3. dcp init sets up a project in one command: .dev-cycle.json with the pinned dcp version, an instruction line in AGENTS.md with bridge files, the entry command and the CI job (DCP FEAT-041).
4. One required CI job verifies the trail of every pull request, reading the base branch's configuration (DCP FEAT-038). A user gate counts only with a person's approval on the platform or a Hub attestation.
5. v3.1.0 is "Fresh-context review and paths" (DCP FEAT-042, FEAT-043, FEAT-045, FEAT-046) in place of the chat screen. The other release numbers announced on 2026-11-14 are unchanged.

What changes for you:
- Withdrawn: the desktop client kind in the protocol's manifest (there is no chat screen), gate approvals shown in a DCP screen, and the start of coding agents through the network gateway's pre-start check (dcp starts no agent on the developer's machine).
- Unchanged: the Hub attestation of each gate verified by the CI job with the key fingerprint pinned in .dev-cycle.json, and the declared network destinations of dcp (DCP IMP-016).
- New, for when DCP FEAT-044 is planned: the pinned dcp version and the minimum levels (review level, required gate evidence) would come from a policy signed by the Hub and verified by the CI job. A proposal follows before anything is written.

### Constraints
The format is the owner's decision and is not open in this conversation. Nothing of the conducted cycle was built, so no released behavior changes.

### Closes when
You acknowledge and either confirm that no plan of yours depended on the withdrawn items or name the one that did.

### Authority
The projects settle wording and the timing of their own record updates. A new dependency on dcp, or a request to bring back a withdrawn item, goes to the owner.
