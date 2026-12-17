# Changelog

## 0.9.69 — 2026-12-17

- Preserve active sprint continuity in the embedded private relay guide and regression tests.
- Resolve private database addresses from pinned deployment identities without weakening target guards.

## 0.9.68 — 2026-11-13

- Preserve executor-owned start, completion, timeout/interruption and process-result evidence independently of protected stdout/stderr availability.
- Retain typed operation status in private relay failure and withheld-result envelopes without relaxing existing output protection.
- Add a bounded, closed-schema, forward-only maintenance disposition contract; reject arbitrary text and historical-file substitution, and distinguish incomplete evidence from successful repair.

## 0.9.67 — 2026-10-21

- Preserve bounded, sanitized MCP failure messages and command output in private control results while retaining failed status and request correlation.
- Report unavailable process-start, exit-code and timeout evidence as unknown; distinguish observed validation and transport failures without reconstructing discarded historical output.
- Keep command allowlists, project authorization, authentication, output guards and deployment safeguards unchanged.

## 0.9.66 — 2026-09-20

- Harden the sealed Override PR97 native-proof preflight after the 0.9.65 Windows retry exposed a fixed dependency discovery failure before Unreal execution.
- Reuse Workbench's established trusted Git discovery, prefer PowerShell 7 from fixed/allowlisted locations, and fall back to the standard Windows PowerShell executable when PowerShell 7 is absent; keep all caller inputs sealed.
- Report semantic fixed-dependency failures for the project-associated Unreal editor, bundled Python, Build.bat and RunUAT.bat, with Windows regression coverage for Git/PowerShell discovery. This release does not itself constitute Override native, packaged-runtime or visual acceptance.

## 0.9.65 — 2026-09-19

- Fix the sealed Override PR97 Windows proof preflight so legitimate ancestor reparse points/junctions in cache, profile, system or installation paths do not fail solely because EvalSymlinks changes the textual path.
- Preserve the existing security boundary: repository, source SHA, map, Unreal association/version and recipes remain sealed; Workbench-owned workspace leaves and executable/file leaves must still be non-aliased regular objects.
- Add Windows regression coverage for safe files/directories beneath an aliased parent. This release does not itself constitute Override Unreal, packaged-runtime or visual acceptance.

## 0.9.64 — 2026-09-14

- Add one sealed Override PR97 native proof operation for reviewed source bde855d7511ef45dbc9ec8aff67ebb92df25a579, using the existing authenticated host bridge and committed-ops path.
- Preserve full LFS materialisation, runtime staging, Editor compile, RAINLINE automation, Win64 packaging and packaged ZeroDay proof under the fixed Unreal Engine 5.8.1 project association. No arbitrary executable, command, script or filesystem target is accepted.
- Advertise the fixed handler on the Windows client, reject unsupported or conflicting hosts before queuing, and retain per-job logs and hashed evidence in isolated Workbench storage. Source tests and cross-builds do not constitute Unreal or visual acceptance.

## 0.9.63 — 2026-09-13

- Add a bounded Rin field-outfit review-capture operation that renders a fixed front, three-quarter and back contact sheet from an isolated exact-hash copy of the current five-file wardrobe candidate.
- Keep the protected Hardline Override worktree immutable by revalidating exact branch, HEAD, file hashes and before/after dirty-state digest around the render.
- Return only a deliberately small review JPEG plus bounded metadata, with no caller-selected paths, scripts, executables, cameras or acceptance values.
- Keep visual and animation acceptance unassessed and AAA acceptance false; the review capture is evidence for iteration, not asset approval or adoption.

## 0.9.62 — 2026-09-10

- Add a sealed exact-hash Rin field-outfit recovery stage that copies only five previously inventoried candidates out of the protected Hardline worktree while proving its branch, HEAD, selected bytes and before/after dirty-state digest remain unchanged.
- Inspect the staged integrated outfit through Blender's library index from factory startup with auto-exec disabled, without opening the scene directly, resolving linked scene content, rendering, or accepting caller-selected paths, scripts, executables or arguments.
- Return only bounded candidate-relative subtree metadata and Blender datablock names/semantic flags; local repository/cache paths stay private and visual, animation and AAA acceptance remain explicitly unassessed/false.
- Preserve the outbound-only typed Windows host boundary with no generic Windows command or generic Unreal project execution surface.

## 0.9.61 — 2026-09-10

- Promote the privacy-safe record-local Unreal startup diagnostics that already completed native Windows smoke acceptance on the reviewed preview.
- Add the sealed canonical Rin body export for the exact Sprint 0 Override source and pinned exporter while keeping visual and animation acceptance explicitly not assessed.
- Add a sealed read-only Rin wardrobe inventory for the protected Override Hardline worktree beneath F:\Repos, returning only bounded candidate metadata and hashes without copying or mutating the worktree.
- Keep Windows host execution outbound-only and typed, with no generic shell, caller-selected path, repository, branch, executable or argv surface.

## 0.9.60 — 2026-09-02

- Make OpenClaw explicit-owner-request-only: normal Development and machine work use direct Workbench controls, and direct-capability failures never authorize autonomous OpenClaw fallback.
- Preserve authorised Development continuity across ordinary CI/tool latency and interrupted durable tasks so keepalive prompts such as continue are not semantic authorization boundaries.
- Restore the Sprint 1 operational telemetry live demonstration under the corrected routing boundary and keep exact-head telemetry, runner, build, UI and operations acceptance gates green.

## 0.9.59 — 2026-08-23

- Make Operations an operational control surface with canonical live progress, runtime, activity-age, worker, priority and queue telemetry visible directly in active job rows.
- Accept real deterministic worker progress events for defensible percentages and use truthful workflow-stage progress whenever percentage completion cannot be calculated.
- Keep Operations live through the existing Engine event path, with automatic elapsed/activity-age updates, real Waiting and Needs You transitions, and scheduler-backed priority controls.

## 0.9.58 — 2026-08-23

- Connect the Operations dashboard to canonical live Workbench execution state with automatic lane, worker, project and recent-outcome updates.
- Route Server Operations through the scheduler so queue priority and lane capacity control real execution order.
- Show meaningful Running stages without fabricated percentages and expose Waiting, Needs You, failure and completion details live.
- Fix Windows Operations theming and visibility regressions and add deterministic end-to-end live workload acceptance coverage.

## 0.9.57 — 2026-08-22

- Operations dashboard is now a live operational surface that updates as work moves through queued, running, waiting, Needs You, completed and failed states.
- Operations lanes expose all jobs with selectable drill-down details, compact recent outcomes, deterministic progress when available, and explicit indeterminate progress otherwise.
- Queued local jobs can be reprioritised from Operations, and the scheduler respects the resulting durable priority order.
- Waiting and Needs You items now show actionable reasons, automatic retry or check behaviour, and direct task routing where available.
- Dashboard lane totals, project activity and worker assignments now derive from one canonical live operations set with invariant coverage and production acceptance tests.

## 0.9.56 — 2026-08-22

- Add a bounded, path-free Workbench desktop identity to the existing outbound Windows heartbeat so Sprint review can independently verify the running version and release-equivalent SHA-256 without widening Windows command authority.

## 0.9.55 — 2026-08-21

- Correct Operations execution semantics so completed or failed relay history cannot inflate live Running counts merely because the surrounding ChatGPT project session remains active.
- Keep ChatGPT project/session presence visible as separately labelled Session active context while recent relay operation history preserves its actual Completed, Failed, Waiting, Queued or Working state.
- Add semantic regressions for active-session terminal events, genuine remote execution states, and the observed 100-terminal-events false-running failure shape.

## 0.9.54 — 2026-08-21

- Fix the Operations board so runner-authoritative active ChatGPT sessions populate execution lanes even when their latest individual relay operation has already completed.
- Keep completed autonomous delegate_task work inactive so the dashboard does not resurrect genuinely finished workers.
- Add regressions covering active safe-hands sessions and completed autonomous tasks.

## 0.9.53 — 2026-08-21

- Fix the Operations dashboard live inventory by reading a bounded current relay view instead of archiving the private relay's complete historical transport on every refresh.
- Keep every genuinely pending relay request visible while including recent request/result pairs and excluding old completed history, so dashboard cost no longer grows with repository age.
- Add regression coverage proving pending Windows work and recent relay activity survive the bounded inventory selection.

## 0.9.52 — 2026-08-20

- Feed the Operations dashboard from the privacy-safe cluster relay activity inventory as well as the Windows-local task store so real Workbench work no longer renders as an empty board.
- Keep pending private-relay requests visible before an outbox result exists and preserve non-project server and Windows controls instead of discarding them from dashboard inventory.
- Keep project auto-registration strictly filtered to current runner inventory while allowing the operations board itself to show valid projectless machine work.
- Render dashboard priorities in the same Critical, High, Normal, Low order used by the scheduler.

## 0.9.51 — 2026-08-20

- Replace the old activity-first Dashboard with a six-lane operations board covering server operations, CI/builds, Windows workstation jobs, AI workers, waiting dependencies and genuine human-attention gates.
- Add durable scheduler-owned queued-to-routing dispatch with lane capacity, persisted Critical/High/Normal/Low priority and priority-then-FIFO queue positions instead of immediately launching every delegated task.
- Add truthful measured, stage-based and indeterminate work progress metadata plus executor, dependency and elapsed-time context for operations-board work items.
- Preserve unattended CI continuation after Workbench appends its own dependency result to an authenticated private-relay continuation intent while arbitrary post-proof content remains rejected.

## 0.9.50 — 2026-08-20

- Add an explicit authenticated private-relay continuation lane so ChatGPT can hand the remaining development workflow to Workbench before a wait and leave Workbench responsible for resuming it.
- HMAC-seal private-relay continuation intents with the local loopback MCP credential; direct ChatGPT development delegation remains blocked and forged or tampered continuation intents are rejected.
- Carry durable GitHub Actions dependency waits through to automatic task requeue and execution, so terminal CI can resume the same development task without the user typing continue.

## 0.9.49 — 2026-08-20

- Force headless Blender smoke renders to configure Cycles GPU rendering explicitly instead of relying on GUI preferences that are bypassed by factory startup.
- Select OptiX and enable non-CPU Cycles devices so Windows render jobs can use the NVIDIA GPU automatically.

## 0.9.48 — 2026-08-20

- Restore durable private Git relay operations so long-running Workbench machine tasks survive the originating chat and resume through the private relay until a genuine human-attention gate is reached.
- Route authenticated private relay operations through the existing hidden delegate_task compatibility path while preserving the workbench:operations marker, keeping ordinary direct ChatGPT implicit OpenClaw delegation blocked.
- Carry forward the Workbench 0.9.47 Unreal Engine 5.8 five-minute startup proof and privacy-safe initialization-phase classifications without deploying the older 0.9.47 relay that lacks this persistence repair.

## 0.9.47 — 2026-08-20

- Extend the bounded Unreal Engine 5.8 smoke initialization window from 90 seconds to five minutes after live 0.9.46 proofs showed normal startup no longer crashes but exceeds the old bound.
- Classify timeout progress into a small privacy-safe vocabulary from bounded local Unreal output so raw logs, Windows paths and project details never cross the host bridge.
- Preserve the Workbench-owned disposable project and typed authority boundary: callers still cannot supply projects, executables, scripts, commandlets, Python, arbitrary arguments, environment variables or URLs.

## 0.9.46 — 2026-08-20

- Use a normal bounded UnrealEditor-Cmd startup for the disposable Unreal smoke after the live 0.9.45 proof classified the failure as a TNotNull assertion with a Windows stack-overflow process status.
- Remove initialization-altering performance and cache flags from the smoke so Unreal Engine 5.8 can perform its normal first-start setup before the fixed Quit command.
- Preserve the typed security boundary: the project remains Workbench-owned and disposable, Python stays disabled, and callers still cannot supply projects, executables, scripts, commandlets, arbitrary arguments, environment variables or URLs.

## 0.9.45 — 2026-08-20

- Add privacy-preserving diagnostics for the bounded Unreal Engine smoke after the live 0.9.44 Windows proof reached Unreal 5.8.1 but still exited nonzero.
- Enable fixed Unreal -stdout capture locally and classify failures into a small safe vocabulary plus the integer process exit code; raw Unreal stdout, stderr, Windows paths and project details never cross the host bridge.
- Preserve the Workbench-owned disposable project and existing typed boundary: callers still cannot supply project paths, executables, scripts, commandlets, Python or arbitrary arguments, and generic Unreal host jobs remain version-only.

## 0.9.44 — 2026-08-20

- Correct the bounded Unreal Engine 5.8.1 smoke again by replacing the abnormal global -help startup path with a fixed -ExecCmds=Quit launch against the Workbench-owned disposable project.
- Keep Unreal callers unable to supply project paths, executables, scripts, commandlets or arguments; the generic Windows host-job path remains version-only.
- Retain unattended, null-RHI, no-Python, no-shader-compile and cache-write suppression while preserving disposable workspace cleanup.

## 0.9.43 — 2026-08-20

- Correct the bounded Windows Unreal smoke for Unreal Engine 5.8.1 by launching a fresh Workbench-owned disposable content-only .uproject instead of the invalid no-project editor startup path.
- Keep Unreal smoke callers unable to supply project paths, scripts, commandlets, executables or arguments; the Windows agent creates and validates the fixed WorkbenchSmoke.uproject itself.
- Remove the per-job Unreal smoke workspace after execution while retaining unattended, null-RHI, no-Python, no-shader-compile and cache-write suppression flags.

## 0.9.42 — 2026-08-20

- Keep the bounded Unreal Engine Windows bridge introduced in 0.9.41, including validated local version discovery and the fixed engine-only headless smoke operation.
- Fix private relay maintenance updates so the installer probes Git transport through PID-scoped temporary refs instead of racing the live relay daemon for the shared remote-tracking branch.
- Use --no-write-fetch-head and a dry-run probe branch while preserving the existing private-transport, credential and outbound-only safety boundaries.

## 0.9.41 — 2026-08-20

- Add bounded Windows Unreal Engine detection by validating UnrealEditor-Cmd.exe in the canonical Engine/Binaries/Win64 layout and reading the adjacent Build.version metadata.
- Add a dedicated engine-only Unreal headless smoke operation using fixed unattended/null-RHI/help arguments with Python, project loading, shader compilation and cache writes disabled.
- Keep the generic Windows host-job path version-only and preserve the outbound-only bridge boundary; arbitrary Unreal projects, scripts, commandlets, builds, cooks and renders remain disabled until lower-risk live proof succeeds.

## 0.9.40 — 2026-08-20

- Fix the Windows verified-updater handoff so, after explicit user approval, the updater gracefully closes the running Workbench process, waits for its single-instance mutex and MCP listener to exit, installs the verified replacement, and relaunches the new Workbench instance without requiring a manual close/reopen.
- Keep Workbench-Updater.exe itself current by refreshing the separately shipped updater from the same official checksummed release channel after Workbench starts; arbitrary executable names and unverified replacements remain refused.
- Successful future updates exit the updater immediately after relaunch so the new Workbench can refresh the updater binary without another modal confirmation; upgrading from 0.9.39 may require the old manual close/reopen behavior one final time because 0.9.39 still contains the previous updater.

## 0.9.39 — 2026-08-20

- Stop ChatGPT-originated machine operations from implicitly creating OpenClaw operator tasks; bounded ChatGPT machine work must use direct Workbench controls.
- On supervised startup recovery, retire non-terminal legacy chatgpt-mcp operations tasks as cancelled instead of resurrecting their OpenClaw sessions after every Workbench restart.
- Preserve manual/local OpenClaw operator workflows from other origins, and retain the bounded Windows Blender smoke-render capability introduced in 0.9.38.

## 0.9.38 — 2026-08-20

- Add the first bounded Windows Blender headless-render operation after the live 0.9.37 version bridge proved Blender 5.1.2 on the connected host.
- Keep the render tranche fixed to Blender's factory startup scene with auto-exec disabled, PNG frame 1 output under Workbench-owned cache state, and no caller-supplied executable, argv, scene, path, script or Python.
- Verify the produced file as a bounded regular PNG and return only filename, byte count and SHA-256 metadata; arbitrary .blend rendering and generic Windows commands remain disabled.

## 0.9.37 — 2026-08-20

- Fix the Windows Blender version probe so a validated bounded Blender version line is accepted even when unrelated diagnostics exceed their capture buffer.
- Keep the existing 8 KiB per-stream output limits and continue to fail closed when no valid Blender version is captured.
- Preserve the outbound-only typed Windows host bridge boundary; rendering and generic Windows commands remain disabled until the corrected version probe is live-proven.

## 0.9.36 — 2026-08-20

- Add an outbound-only Windows host bridge that reuses the configured Workbench Runner SSH channel, opens no inbound Windows listener, and requires no external AI/model credit.
- Add durable typed host jobs plus strict host-json poll/complete RPC and private-relay actions to discover Windows hosts, request a Blender version probe, and inspect the resulting host job.
- Keep the first local-tool tranche fail-closed to exact blender.exe --version execution with bounded output and a second Windows-side allowlist check; generic Windows commands and rendering remain disabled until the bridge is live-proven.

## 0.9.35 — 2026-08-19

- Add private-relay inspect_machine_batch for one-to-eight ordered read-only machine inspections, reusing the exact existing InspectMachine safety policy with independent per-item failures and bounded output.
- Keep mutations deliberately unbatched: mutation-shaped read items are rejected before execution while later safe reads continue, and no run_machine_command_batch action is exposed.

## 0.9.34 — 2026-08-19

- Index completed private-relay control results once per poll instead of spawning one Git existence subprocess for every historical control request.
- Preserve existing maintenance priority, per-request fault isolation, and bounded controls-per-poll behavior while making relay cost scale with current pending work rather than accumulated multi-chat history.

## 0.9.33 — 2026-08-19

- Publish machine-readable built-in Workbench, cluster, and namespace health operations in the private relay capability manifest so fresh project chats can discover the right zero-credit diagnostic directly.
- Document run_operations_script and the exact-current-main-commit recipe in the private ChatGPT bootstrap guide, keeping direct Workbench execution primary and OpenClaw optional.

## 0.9.32 — 2026-08-19

- Allow reviewed scripts/ops/*.sh operations to target an exact full commit currently advertised by the registered project's credential-free github.com origin without moving or updating the long-lived checkout.
- Fetch exact origin commits into disposable Git state, execute from a detached worktree with literal argv only, and preserve commit plus script SHA-256 evidence while retaining existing secret, path and symlink boundaries.

## 0.9.31 — 2026-08-19

- Combine zero-credit committed operations-script execution with private-relay fault isolation for concurrent ChatGPT project use.
- Publish private control results one request at a time, prioritize and acknowledge Workbench maintenance before restart, bound each poll, and convert oversized individual results into isolated failed outboxes instead of wedging other conversations.
- Increase self-update restart grace to 30 seconds so the acknowledgement can be pushed under Git contention before the private relay restarts.

## 0.9.30 — 2026-08-19

- Add a zero-external-model-credit committed operations script path for reviewed multi-step Bash deployment and runbook scripts.
- Allow only Git-tracked regular .sh files beneath scripts/ops/, executed from a disposable detached worktree at the exact HEAD commit with literal argv rather than bash -c or arbitrary shell source.
- Return exact Git commit and script SHA-256 evidence, keep dirty checkout edits out of execution, bound runtime/output, reject symlink/untracked/traversal/secret-like input, and expose the action through the private Workbench relay for personal-plan writes.

## 0.9.29 — 2026-08-19

- Make Workbench transport plan-aware so project chats use the private Git relay as the preferred write/mutation path whenever full custom MCP write actions are unavailable.
- Publish machine-readable preferred write transport, MCP role, zero-external-model-credit and fresh-chat bootstrap metadata in WORKBENCH_CAPABILITIES.json.
- Update shared integration and ChatGPT skills so Secure MCP Tunnel remains optional for personal-plan writes while full-MCP-capable workspaces can use the same Workbench tools directly.

## 0.9.28 — 2026-08-19

- Make direct Kubernetes access work on the K3s control host while preserving the existing root-owned kubeconfig boundary.
- After Workbench validates an allowlisted kubectl program-plus-argv request, retry only the specific K3s kubeconfig permission failure through the cluster's existing non-interactive sudo -n k3s kubectl path.
- Keep sudo completely outside the public Workbench command surface and add regression proof that generic kubectl failures never trigger elevation and that the validated argv is preserved exactly.

## 0.9.27 — 2026-08-19

- Make routine host and cluster operations a direct Workbench execution path owned by ChatGPT, with no OpenClaw, Claude, Codex, Work-credit or other external AI-worker requirement.
- Add separate inspect_machine and run_machine_command tools using structured program-plus-argv execution with no shell, bounded time/output, explicit MCP authority annotations and matching private-relay controls.
- Harden direct machine access with executable/subcommand allowlists, credential and alternate-target blocking, Kubernetes Secret protection, bounded logging/watch behavior, destructive primitive refusal and secret-like output withholding.
- Keep repository run_safe_command isolated from deployment authority and demote OpenClaw to optional autonomous fallback capacity only when the direct structured command surface cannot express the remaining machine-side outcome.
- Fix Secure MCP Tunnel client installation to resolve OpenAI's current stable release metadata, download the published versioned archive from the persistent public artifact bucket, verify SHA-256 checksums and reject placeholder tunnel IDs before network work.

## 0.9.26 — 2026-08-19

- Allow OpenClaw quota/context-capacity failures reported through WorkerUnavailable to continue through Workbench's model fallback chain while preserving genuine worker-local unavailability as authoritative.
- Add the shared ChatGPT Workbench integration package so ordinary project chats can use one reusable MCP connection for bounded repository hands and supervised machine-side operations.
- Update Secure MCP Tunnel installation to the current named-profile flow, keep runtime credentials in local file references, and automatically refresh obsolete tunnel-client binaries.
- Add POSIX and Windows personal plugin packagers that inject the workspace-specific plugin_asdk_app binding only on the user's machine, with CI coverage for both packaging paths.

## 0.9.25 — 2026-08-19

- Treat OpenClaw model context overflow and prompt-too-large failures as model-route capacity problems so Workbench can fail over instead of cooling and repeating the same unusable route.
- When an OpenAI/Codex operations route is exhausted or too small for the job context, prefer an available Claude model in the same job-scoped OpenClaw conversation before falling back to local Ollama.
- Add end-to-end regression coverage proving context overflow can move to Claude Sonnet, preserve the same Workbench job conversation and reach verified completion without human nudging.

## 0.9.24 — 2026-08-19

- Give every durable Workbench machine-operation job its own fresh OpenClaw conversation, reuse that conversation across supervised continuation, retries, attention resumes and model failover, and best-effort archive it after verified completion.
- When an OpenAI/Codex operations route reaches a genuine usage, quota, rate-limit or capacity ceiling, prefer an available Claude model (Sonnet first) in the same job conversation before falling back to local Ollama.
- Keep project chats independent of OpenClaw state: different Workbench jobs get different conversations and never inherit the long-lived interactive main session's stale bindings or history.

## 0.9.23 — 2026-08-18

- Expose private read-only get_task and list_tasks controls so ChatGPT can diagnose unusually long supervised machine operations without asking the human to watch or intervene.
- Keep task diagnostics strictly non-mutating: they accept no project scope, cannot cancel/resume/schedule work, and their results remain protected by the private relay secret-like result guard.
- Publish the diagnostic controls in Workbench capabilities and the canonical ChatGPT bootstrap so fresh chats can use them as troubleshooting/status tools while ChatGPT remains the developer.

## 0.9.22 — 2026-08-18

- Keep machine-side operations available when OpenClaw's primary cloud model reaches a usage, quota, rate-limit or capacity ceiling by retrying through a suitable local Ollama model when one is available.
- Prefer an explicitly configured WORKBENCH_OPENCLAW_OPERATION_FALLBACK_MODEL, otherwise detect the OpenClaw host's local Ollama inventory and prefer Qwen Coder-class models without exposing credentials or model files.
- Preserve strict failure boundaries: authentication, genuine human attention and explicit worker-local unavailability are never hidden by model fallback, and ChatGPT remains the owner of source code, Git/GitHub and CI.

## 0.9.21 — 2026-08-18

- Add an app-first await_operation bridge so ChatGPT can hand off machine-side work and let Workbench own the bounded wait instead of polling or asking the human to keep watching.
- Keep durable operations running across wait expiry, return immediately for completion/failure/attention, and reject development tasks so OpenClaw cannot become a second coding path.
- Mark machine-side delegation as permission-worthy open-world work while preserving ChatGPT ownership of source code, Git/GitHub, pull requests, CI and GitHub Actions.

## 0.9.20 — 2026-08-18

- Target the canonical main OpenClaw agent explicitly for scripted machine-side operations instead of relying on an interactive session target.
- Fix the real end-to-end bridge failure where OpenClaw required --to, --session-id or --agent before accepting Workbench operations.
- Preserve ChatGPT ownership of source code, Git/GitHub, pull requests, CI and GitHub Actions; OpenClaw remains machine-side operations only.

## 0.9.19 — 2026-08-18

- Allow machine-side operations to run even when the canonical repository has unrelated local edits by using a disposable worktree pinned to committed HEAD.
- Keep uncommitted user edits out of the OpenClaw workspace while preserving the existing rejection/discard boundary for any source changes OpenClaw attempts.
- Keep autonomous coding workspaces fail-closed on dirty repositories; the relaxed isolation path applies only to machine operations.

## 0.9.18 — 2026-08-18

- Make machine-operation failures self-diagnosing for ChatGPT by surfacing bounded non-secret OpenClaw failure output instead of generic worker-failed messages.
- Keep operations routing isolated to OpenClaw or the Workbench runner so machine-side work cannot fall through to coding workers.
- Preserve ChatGPT ownership of source code, Git/GitHub, pull requests, CI and GitHub Actions while improving the OpenClaw bridge.

## 0.9.17 — 2026-08-18

- Make supervised OpenClaw machine operations runnable from the Workbench systemd service environment by restoring bounded user-level executable and Node interpreter directories to PATH.
- Support common npm, pnpm, NVM, FNM, Volta, Bun and local-bin OpenClaw installations without depending on an interactive shell PATH.
- Preserve the ownership boundary: ChatGPT owns code, Git/GitHub, pull requests, CI and GitHub Actions; OpenClaw remains machine-side operations only.

## 0.9.16 — 2026-08-18

- Fix the supervised OpenClaw operations handoff to use the current scripted `openclaw agent --message` CLI contract.
- Remove the invalid browser-only `--headless` flag that caused machine-side operations to fail immediately after reaching OpenClaw.
- Preserve the strict ownership boundary: ChatGPT owns code, Git/GitHub, pull requests, CI and GitHub Actions; OpenClaw remains the machine-side operator only.

## 0.9.15 — 2026-08-18

- Repair the machine-operations handoff by discovering OpenClaw from common user-level install locations when systemd does not inherit the interactive shell PATH.
- Keep ChatGPT as the developer while making OpenClaw available to Workbench only as the machine-side operations harness.
- Add regression coverage for service-safe OpenClaw discovery and provider scanning.

## 0.9.14 — 2026-08-18

- Make ChatGPT own the software-development loop: source code, Git/GitHub, pull requests, CI, GitHub Actions and release orchestration stay with ChatGPT.
- Restrict Workbench/OpenClaw handoff to machine-side operations ChatGPT cannot execute itself, including shell, systemd, Docker, Kubernetes, Helm, runner-host repair and deployment/runtime operations.
- Automatically re-engage OpenClaw when a machine operation stops with progress rather than verified completion, while rejecting source/IaC/GitHub/CI work and preserving genuine human approval boundaries.

## 0.9.13 — 2026-08-18

- Show the active workload by recency, keep the full bounded active set, and explicitly indicate when additional active tasks are hidden from the compact dashboard panel.
- Retry temporary GitHub DNS and network failures during update discovery and report a non-destructive update-check-unavailable warning when the current installation has not changed.

## 0.9.12 — 2026-08-18

- Compute ChatGPT active-session state on the runner clock and return it explicitly to the desktop, eliminating desktop clock/skew from active-task visibility.
- Keep Recent activity and Active tasks consistent by showing runner-active ChatGPT events as Working while preserving persisted autonomous task state.

## 0.9.11 — 2026-08-18

- Keep ordinary ChatGPT Workbench sessions visible as active across unattended work blocks instead of expiring after 45 minutes.
- Use persisted autonomous task state for delegated work so completed jobs do not remain falsely active while long-running jobs stay visible.

## 0.9.10 — 2026-08-18

- Add reversible terminal task-history archiving without deleting durable task records or rewriting execution chronology.
- Hide archived work from the default Work task list, Dashboard totals, recent activity, provider activity and project summaries so filed-away history does not bury live work.
- Add explicit Show archived and Archive/Restore controls on the production Work page, with archived rows clearly labelled when revealed.
- Fail closed when archiving active work: queued, routing, running, retry, dependency and human-attention tasks cannot be hidden.
- Keep archived completed reviews out of the global Review & Publish shortcut until the task is explicitly restored.

## 0.9.9 — 2026-08-18

- Add a one-click Copy ChatGPT bootstrap action to production Settings so fresh conversations can discover and use the private Workbench relay without the user reconstructing setup instructions.
- Keep the ChatGPT bootstrap credential-free and separate from Copy MCP connection, whose clipboard payload can contain a local bearer credential.
- Tell fresh ChatGPT conversations to read WORKBENCH_CAPABILITIES.json and WORKBENCH_CHATGPT.md, keep ChatGPT as the primary brain/coder, prefer safe hands, protect scarce Codex/Work and leave metered fallback opt-in.
- Emit literal <id> relay protocol paths in WORKBENCH_CAPABILITIES.json instead of JSON HTML escapes while preserving valid machine-readable JSON.
- Verify the production Settings control is created, owner-drawn, page-scoped and wired to the safe bootstrap clipboard action.

## 0.9.8 — 2026-08-18

- Redact implicit runner host filesystem paths from private ChatGPT control results while preserving opaque project refs and useful source, memory and context output.
- Publish WORKBENCH_CAPABILITIES.json beside the private relay guide so fresh ChatGPT conversations can discover the current Workbench protocol deterministically.
- Keep the human-readable ChatGPT bootstrap aligned with machine-readable capabilities and exact multi-root runner project references.
- Pin Workbench GitHub Actions to immutable commit SHAs and enforce that supply-chain contract in repository tests.
- Retain the 0.9.7 multi-root cluster project discovery path across conventional src and projects roots with fail-closed duplicate-name scoping.

## 0.9.7 — 2026-08-17

- Expanded cluster repository discovery and execution across multiple authorised runner roots while preserving legacy WORKBENCH_RUNNER_ROOT and adding WORKBENCH_RUNNER_ROOTS for explicit multi-root hosts.
- Recognised conventional ~/src and ~/projects roots by default when present, and removed the old MCP/relay systemd installer pin that forced live services back to ~/src.
- Kept unique repositories on backwards-compatible runner://name references while duplicate directory names fail closed and receive stable opaque runner://rN/name refs without exposing host paths.
- Preserved scoped runner refs as distinct desktop project identities and kept absolute-path and symlink containment checks fail-closed across every authorised root.
- Extended the private ChatGPT safe-hands and autonomous relay paths to accept exact discovered runner refs, and updated the self-describing guide to tell ChatGPT to reuse those refs instead of guessing duplicate repositories.
- Added cross-platform tests for multi-root resolution/discovery, stable optional-root slot numbering, scoped registry identity, relay resolution, symlink escape, and installer contracts; exact-head Windows build, Linux runner/MCP/relay, and UI-responsiveness gates passed before merge.

## 0.9.6 — 2026-08-17

- Pinned ChatGPT's PRIMARY role outside the scrollable Settings worker inventory so asynchronous runner/model refreshes can never make Workbench look autonomous-worker-first again.
- Made the private Git relay self-describing with a canonical non-secret WORKBENCH_CHATGPT.md bootstrap that ordinary ChatGPT conversations can read to use safe repository eyes/hands, memory/context, autonomous escalation and genuine-attention flows without manual prompt shuttling.
- Made fresh/open-chat bootstrap deterministic by directing connected ChatGPT sessions to repository-search the private workbench-relay repository instead of depending on private code-search indexing.
- Dogfooded the self-describing private loop end to end: live maintenance update succeeded, the private bootstrap file matched the canonical public source exactly, and post-update list_projects safe hands returned all configured cluster repositories.
- Added tested one-shot release-request automation so future versions coordinate every binary/plugin version advertisement and CHANGELOG entry without fragile manual multi-file edits; the workflow retains existing guarded merge/release authority and pins its third-party actions to immutable SHAs.

## 0.9.5 — 2026-08-17

- Restored the product's Chat-first architecture in the native UI: ordinary ChatGPT is the explicit primary Workbench brain, autonomous coding workers are escalation capacity, and scarce Codex/Work is visibly last-resort rather than the default coding route.
- Extended the verified private Git relay with bounded safe hands for Personal-plan workflows: privacy-safe repository discovery plus `list_files`, `search_text`, `read_file`, exact `apply_patch`, allowlisted `run_safe_command`, and non-secret `save_note`, all using the same Workbench policy boundaries as direct MCP.
- Kept autonomous `delegate_task` and genuine human-attention answers on separate relay channels, with no generic shell, arbitrary SSH, direct push/deploy, or new publication authority exposed to Chat.
- Hardened private safe-hands project confinement by canonicalising repository roots and rejecting symlink escape or aliasing outside the authorised runner root.
- Reworked private-loop maintenance to use an app-owned disposable update checkout instead of resetting, cleaning, switching, or fast-forwarding the developer project checkout; existing local development work is left untouched.
- Added privacy-minimal `update_status` state (`scheduled`, `running`, `succeeded`, `failed`) so Chat can verify maintenance completion without asking the human to inspect systemd or journal output.
- Fixed live-host self-update reliability by isolating update-source tests from the operator HOME and allowing up to 30 seconds for the restarted MCP service to become healthy before authenticated initialize verification.
- Dogfooded the complete private Chat-first loop before release: update status, project discovery, model-safe repository read, allowlisted command execution, and a full self-update all completed through the private relay while the developer checkout retained the same pre-existing working-tree changes.

## 0.9.4 — 2026-08-17

- Fixed Windows runner connection setup so Workbench opens a real persistent `cmd.exe /K` console in its own Windows console process instead of relying on an intermediate `START` hand-off that could disappear before SSH/Tailscale output was readable.
- Added a second-stage OpenClaw cloud-model router without changing Workbench's existing outer provider hierarchy: local/cheap workers and the established provider order still get first refusal, and cloud model selection only begins if routing reaches runner-host OpenClaw.
- Added dynamic discovery of OpenClaw's currently allowed/available OpenAI and Anthropic models, including safe provider, input/image, context, default and short-lived cooldown metadata where available; future OAuth catalogue changes do not require a fixed Workbench model list.
- Routine OpenClaw cloud work follows OpenClaw's resolved global default, so a plentiful model such as GPT-5.3 Codex Spark can be preferred without hard-coding it into Workbench. Difficult/high-risk cloud work can start higher in the live ladder, including GPT-5.6 Sol or capable Claude models when available.
- Added bounded cross-model and cross-provider fallback plus per-model cooldowns, so a rate-limited/unavailable cloud model does not immediately poison the entire OpenClaw provider.
- Added native Settings rows for discovered OpenClaw cloud models. Selecting one exposes **Set model default**, validates it against the live catalogue, invokes only the fixed operator-side runner action, and verifies OpenClaw's resolved default after the change.
- Added optional per-task `cloud_model` overrides through the Workbench task/MCP contract. The override is passed only to the OpenClaw runner shim, never inserted into the worker prompt, never selects OpenClaw itself, and cannot bypass the existing local/cheaper/provider routing hierarchy.
- Stale, removed or cooling per-task model overrides fail safely back to the live automatic cloud ladder instead of making an otherwise runnable task fail.
- Kept cloud model discovery optional and bounded so a slow/unhealthy OpenClaw catalogue cannot make ordinary runner worker inventory disappear from Settings.
- Preserved privacy and command-safety boundaries: model inventory excludes account/auth/token/raw usage details, cloud default changes remain operator-only, arbitrary OpenClaw flags are rejected, and cloud controls remain outside model-safe command execution.

## 0.9.3 — 2026-08-16

- Made durable `waiting_dependency` tasks behave like real active work in the native Work page: they are auto-selected and the Cancel button remains enabled, matching the engine's existing cancellable durable-wait semantics.
- Replaced all-or-nothing cluster-project import with a native cluster repository chooser. Add Project can now discover runner repositories and let the user choose **Add selected**, **Add all**, double-click one repository, or Cancel.
- Kept cluster discovery, runner probing and verified runner updates off the Win32 UI thread; only the chooser/update confirmation is posted back to the owning UI thread, preserving the v0.9 thread-affinity fix.
- Prevented overlapping Add Project discovery sessions by disabling the action until its asynchronous result returns.
- Cluster projects still remain on the runner as `runner://<repo>` references; choosing a project never copies or mounts the repository on Windows.
- Preserved the host-aware 0.9.2 worker model, privacy-minimal runner inventory, allowlisted runner provider login and the 32-cycle Dashboard → Settings → Work responsiveness/visibility soak.

## 0.9.2 — 2026-08-16

- Made coding-worker status host-aware: Settings now distinguishes `This PC` workers from `Runner` workers instead of presenting local CLIs, the cluster control plane and the Chat bridge as one ambiguous inventory.
- Added privacy-minimal runner worker discovery with only worker ID/name/capability/status/cost and categorical install/auth/readiness state; command paths, account identifiers, raw authentication output and runner filesystem details are not exposed to the desktop or model-facing state.
- Runner worker inventory refreshes asynchronously so opening Settings never blocks the Win32 message thread. Explicit Rescan may use Workbench's existing verified cluster self-update when an older runner lacks the current inventory protocol; passive Settings display never mutates the runner.
- Added an operator-only, allowlisted runner provider-login path. Connect selected can open the provider's own human login flow on the execution host in an interactive SSH console, without accepting arbitrary remote command text and without exposing the operation through MCP.
- Separated the local Chat/MCP bridge from coding capacity. Dashboard provider counts no longer treat ChatGPT bridge readiness as an executable coding worker, while System status continues to report whether the local bridge listener is online.
- Clarified bridge language throughout Settings: a listening local MCP endpoint means the Workbench bridge is ready; it does not claim that a specific ChatGPT conversation is attached.
- Expanded the native bridge-status area so that connection warning is actually visible instead of being clipped in the production Settings layout.
- Preserved the v0.9 Win32 thread-affinity fix and 32-cycle Dashboard → Settings → Work responsiveness/visibility soak while adding asynchronous runner inventory.

## 0.9.1 — 2026-08-16

- Added first-class `runner://<repo>` cluster projects so repositories can stay on the Workbench runner instead of being copied, mounted or duplicated on the Windows desktop.
- Added bounded runner project discovery under the authorised runner root and routed ChatGPT MCP safe eyes/hands (`list_files`, `search_text`, `read_file`, `apply_patch`, `run_safe_command`) through the fixed runner JSON/SSH protocol for cluster projects.
- Cluster-only autonomous coding now remains on the Workbench Runner execution host; local coding CLIs are not handed nonexistent remote paths and project-location refusal no longer poisons provider health/cooldowns.
- Add Project now offers configured cluster repositories as well as local folders and can invoke the runner's existing verified self-update path when an older runner protocol needs upgrading before discovery.
- Review & Publish policy for cluster projects is owned by the runner, with only a private desktop operator mirror retained for fast Settings display and verified GitHub review links; review retry remains runner-side.
- Fixed Dashboard provider health so ChatGPT readiness reflects the actual live local MCP listener. When the bridge is online, Dashboard now reports `ChatGPT Chat — Ready` instead of contradicting Settings.
- `waiting_dependency` now counts as active/unfinished work consistently in Dashboard and project-removal safety.
- Claude Code setup feedback now explains the local Windows CLI installation/login path instead of stopping at `not detected`; cluster projects continue to execute through the runner.
- Retained the v0.9 Win32 OS-thread ownership fix and 32-cycle responsiveness/visibility soak while adding the cluster-first workflow.

## 0.9.0 — 2026-08-16

- Added a coherent production dark Dashboard, Work and Settings experience backed by real Workbench state, with permanent navigation/top actions, truthful task/project/provider status and full-window Windows screenshot evidence.
- Added the versioned structured harness job/result protocol and private runner-host adapter configuration, keeping structured harnesses separate from local OpenClaw and eliminating shell-template coding commands from the eligible worker path.
- Added durable `waiting_retry` and `waiting_dependency` task states: transient provider cooldowns and GitHub Actions dependencies back off without holding a coding worker, survive Workbench restarts, remain cancellable, and automatically resume the original task when ready.
- GitHub Actions dependency watches use progressive polling/backoff instead of status hammering; connected AI guidance now tells clients to do other independent useful work during Workbench-owned waits and never claim to be monitoring unless a durable watch exists.
- Added provider-native Claude Code session continuation while keeping provider session identifiers private and outside task transport/model-facing state.
- Fixed the production Windows `Not Responding` failure by pinning the complete HWND create/message-pump/destroy lifetime to its owning OS thread with `runtime.LockOSThread()`.
- Added a real Windows responsiveness/visibility gate that soaks 32 Dashboard → Settings → Work cycles with an active Git project and fails if the message pump does not answer within two seconds or hidden page HWNDs remain visible.
- Kept Settings responsive by avoiding live Git/filesystem probing for policy reads, caching repeated provider/vault/policy materialisation, and persisting Windows short/long path aliases at policy-save time.
- Hardened production screenshot capture so Dashboard, Work and Settings are captured from fresh running processes with isolated fixture data, normal whole-window `PrintWindow` semantics and no prior-page backing-surface residue.
- Windows CI continues to package only `Workbench.exe` and `Workbench-Updater.exe`; the release workflow also publishes the matching Linux runner/server/relay cluster archive and SHA-256 checksums.

## 0.8.0 — 2026-08-15

- Replaced the remaining prototype/dogfood desktop split with one production `Workbench.exe`: a task-first multi-project workspace plus explicit Settings for workers, MCP, runner/harness configuration, review policy, encrypted vault and verified maintenance.
- Added a durable first-class project registry with pinned/recent ordering, per-project notes and task views, legacy-state migration, Windows filesystem-identity canonicalisation, and safeguards against project duplication through short-path/symlink aliases.
- Background delegation and cross-project notes no longer steal the human's active desktop project; MCP `get_workspace` exposes only privacy-minimal registered-project routing facts so connected chat can target `project_path` explicitly.
- Project removal now refuses to hide queued, routing, running or needs-attention work while preserving terminal task history after explicit removal.
- Hardened production desktop lifecycle ownership: the per-user Windows mutex is required before durable state opens or interrupted work recovers, eliminating a rare fail-open concurrent-state path.
- Bounded local worker stdout/stderr, custom-harness capture, Ollama replies, runner responses and SSH transport; durable reports are capped separately while preserving prefix and rolling tail so final `ATTENTION_REQUIRED` / `WORKER_UNAVAILABLE` control markers remain detectable.
- Durable runner transport now treats malformed or oversized submit/status replies as ambiguous transport state and stays attached to the same idempotent task ID rather than routing a second coder onto the repository.
- Added global human-attention navigation across projects and a native minimum window geometry so required answer/review controls cannot be resized off-screen.
- Removed `Workbench-Dogfood.exe` from production packaging and deleted the obsolete dogfood command; Windows CI now produces only the production app and verified updater.

## 0.7.0 — 2026-08-15

- Moved Workbench-owned review and relay scratch worktrees out of system `/tmp` and into a private cache-backed scratch area, with `WORKBENCH_SCRATCH_ROOT` available for a deliberately chosen larger volume.
- Added a strict official-release trust client bound to `DaisyCloverSoftware/workbench`: stable-tag validation, exact asset URL binding, bounded downloads, GitHub-declared SHA-256 verification and published checksum verification.
- Added operator-only `workbench-runner update check` and transactional Linux/amd64 `update apply`; update commands remain outside model-safe hands and MCP.
- Cluster self-update accepts only the exact runner/server/relay archive set, verifies ELF64 x86-64, stages replacements on the install filesystem, keeps rollback backups, and verifies the new runner before restarting only previously-active Workbench systemd user services.
- Cluster update failures during new-runner verification or service restart restore the previous binary set rather than leaving a partial upgrade.
- Added a double-clickable `Workbench-Updater.exe` for Windows that can bootstrap or update a sibling `Workbench.exe` from the verified official stable release.
- The Windows updater validates PE32+ AMD64 and SHA-256 before and after the atomic swap, retains the previous executable until the new app successfully launches, and never kills a running Workbench process.
- Windows CI now builds the app and updater together; GitHub releases publish the updater and its checksum alongside the existing Windows app and Linux cluster package.

## 0.6.1 — 2026-08-14

- Split runner verification into a deterministic `selftest` for Workbench control-plane health and an explicit `live-selftest` for external AI-worker availability.
- Fixed the live worker self-test to use a committed Git baseline and verify successful work in a Workbench-owned review commit while the source checkout remains clean.
- Fixed Windows task-worktree validation and cleanup to compare filesystem identity instead of case-sensitive/canonical path strings.
- Added host-local provider health telemetry with short-lived exponential cooldowns so recently unavailable workers are routed around instead of retried on every task.
- Provider cooldown state stores only safe categorical reasons and timestamps; raw worker output, task content, credentials and account identifiers are not persisted.
- Successful provider runs clear their cooldown immediately, non-retryable project failures do not poison provider health, and explicit local Rescan clears cooldowns after operator remediation.

## 0.6.0 — 2026-08-14

- Autonomous coding now runs in durable Workbench-owned Git worktrees, keeping the user's source checkout and active index untouched.
- Added bounded changeset inspection/snapshots, deterministic Workbench review commits, Git-semantic file-mode handling and protected/binary/secret publication guards.
- Added safe publication of prepared `workbench/...` review branches without giving coding workers direct push authority.
- Added private per-project publication policy with operator-only runner configuration, portable desktop-to-runner project mapping and explicit native Windows review-publication settings.
- Publication targets remain outside task state, `RunnerRequest`, MCP/model-facing state, worker prompts and worker memory; optional runner sync uses a separate typed operator SSH channel.
- Isolated workers now read and write durable memory under the real source project rather than ephemeral worktree paths.
- Added restart recovery for interrupted durable tasks, first-class parked ideas, Windows single-instance protection and additional safe-command shell hardening.
- Hardened runner-root containment against symlink escape and SSH-host option/whitespace injection.
- Fixed the asynchronous router-test persistence teardown race exposed by repeated cluster installer/smoke validation.
- GitHub releases now include both the native Windows app and the matching Linux runner/server/relay cluster package with SHA-256 checksums.

## 0.5.0

- Added the bidirectional private Git relay for request/result and genuine-attention flows.
- Added durable project and global memory, compact continuation context, reusable routine/code knowledge, and private Personal Pro memory control.
- Autonomous workers now retrieve relevant memory before work and can distil validated project-scoped knowledge after successful tasks.
- Hardened unattended routing around worker-local permission/setup failures and added safe verification allowances.
- Added concurrency protection for the shared knowledge store and strengthened public-source privacy guards.

## 0.3.1 — 2026-08-12

First native dogfood foundation.

- Added first-class SSH configuration/test path for a remote OpenClaw host, without storing SSH secrets in the app.

- Replaced the browser-hosted prototype with a standalone Win32 desktop application.
- Added cost-aware AI provider discovery and routing.
- Added “protect scarce Work/Codex” default policy.
- Added MCP hands for patch application, safe commands, autonomous task delegation and polling.
- Added persistent task lifecycle and genuine-attention boundary.
- Added Windows DPAPI encrypted vault.
- Added OpenClaw/other-harness command adapter and external human-interrupt hook.
- Added tests proving safe-command policy, secret detection, MCP token protection and lower-cost worker routing before Codex.

### Current provider compatibility note

Google's individual-account terminal path moved from Gemini CLI to Antigravity CLI in 2026. Workbench therefore detects `agy` as the current Google worker and keeps legacy `gemini` as an opt-in enterprise/API compatibility adapter rather than pretending an old free route still exists.
