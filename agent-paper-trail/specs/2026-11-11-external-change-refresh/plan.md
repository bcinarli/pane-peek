# External change refresh implementation plan

Status: Active

The [spec](spec.md) owns behaviour, [tasks](tasks.md) owns execution and [validation](validation.md) owns acceptance. Apply the [shared engineering and review rules](../../engineering-and-review.md) to each atomic unit. Agree implementation scope and any intermediate checkpoints before coding. Present meaningful test evidence and the running app at those checkpoints and for final acceptance; no default per-unit approval is required.

## Integration

Keep change detection separate from listing and preview. A small change-source service reports coalesced "changed" signals for a directory or file; consumers decide what to reread. Automatic refresh never opens the Save/Discard prompt, and it reuses read logic rather than the user-facing entry points that can prompt or reset state. Reuse `FolderAccess` / `DirectoryAccess` for access lifetimes and the `FileOperationCoordinator` to recognise PanePeek's own operations. Do not build a general filesystem event framework.

During integration, verify delivery or fallback on cloud-backed, network and physical removable storage, and reconciliation after sleep and wake. Apply [E7 and E11](validation.md) to both listings and Details.

| Unit | Scope | Dependencies | Criteria |
| --- | --- | --- | --- |
| 1. [Change-source feasibility](#change-source-feasibility) | Select and prove the local change source in the signed sandbox build, with a minimal coalesced signal for one directory and one file. | Existing folder-access baseline | E5, E6, E7 |
| 2. [Browser listing refresh](#browser-listing-refresh) | Watch displayed directories and refresh listings with retained view state. | Unit 1 accepted and published | E1, E2, E4, E5, E6, E7, E8, E9, E11 |
| 3. [Details refresh](#details-refresh) | Reload clean documents and add the changed-on-disk notice for drafts. | Units 1 and 2 accepted and published | E3, E4, E5, E6, E7, E8, E9, E10, E11 |

## Change-source feasibility

Compare FSEvents for the displayed directory with a `DispatchSource` file-system object source on the directory and file. Choose by evidence from the signed sandbox build, not by assumption. Verify the lifetime of security-scoped access on local storage. Cover atomic saves that change file identity, rename and removal of the watched item. Establish debounce bounds, cancellation and release on owner teardown, and how PanePeek's own operations are recognised.

Use red/green tests against a controllable change source for coalescing, cancellation and stale-signal rejection. Real filesystem checks confirm the selected source; timing-dependent tests are not the primary evidence. If the existing sandbox capabilities cannot support reliable detection, record the limit and return for review before dependent units. Do not add entitlements or polling as a silent fallback.

## Browser listing refresh

Attach a watcher to each visible browser’s displayed directory. Reuse the read, sort and selection logic behind operation refreshes. Calling `DirectoryPane.refresh()` can open a Save/Discard prompt. Even a document-preserving reload can prompt when the primary URL changes. Apply the [draft rules](spec.md#drafts-and-recovery) before publishing a new selection. Keep [unchanged previews](spec.md#details) independent of listing revisions and honour [deferred updates](spec.md#coalescing-and-lifecycle).

Validate creation, removal, rename and metadata changes from another process, bursts of many files, hidden-file and sort retention, selection pruning, removal of the displayed directory, two panes on the same directory, multiple windows and foreground reconciliation. Check focus, VoiceOver silence for routine changes and idle and burst resource use.

## Details refresh

Watch the file shown in Details. `PreviewState.load(_:)` can skip an unchanged selection and reset a reread document to Preview. Reuse the read, highlighting and stale-result checks while preserving [the current mode and presentation](spec.md#details). Compare each text document with its own `TextFileSnapshot` under the [draft recovery](spec.md#drafts-and-recovery) and [cross-window rules](spec.md#changes-across-windows).

Validate rapid repeated external writes, atomic replacement, removal and type change, each supported preview type, Markdown and HTML previews of the current draft, PanePeek's own Save and rename, and Save conflict handling after the notice. Check keyboard access and a single VoiceOver announcement for the notice.

## Publication and acceptance

Each unit uses a feature branch and a PR targeting `main`; verify required dependency publication before dependent implementation. Apply the [direct self-review checks](../../engineering-and-review.md#self-review) before handoff. Reconcile only changed eligible durable outcomes under the [content boundary](../../README.md#content-boundary); keep unexecuted native and accessibility checks Pending. Update [usage documentation](../../../docs/usage.md) and the changelog with the unit that changes behaviour. Follow the shared contributor permissions and maintainer merge/release gates. Earlier release waivers do not cover this workstream.
