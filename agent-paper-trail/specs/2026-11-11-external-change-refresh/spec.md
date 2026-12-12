---
status: Active
date: 2026-11-11
supersedes: []
superseded_by: ""
---

# External change refresh specification

**Delivery pending.** See [delivery issue #219](https://github.com/bcinarli/pane-peek/issues/219). Until delivery, the [native browser](../001-mvp/spec.md#directory-panes) still requires manual Refresh for external changes.

## Scope

PanePeek automatically refreshes each visible browser’s displayed directory and the file shown in that window’s Details. Monitoring is always on where supported. Manual Refresh, transfer refreshes and their guards keep their existing behaviour. This spec covers the automatic updates deferred by [A4](../001-mvp/spec.md#directory-panes) and [A21](../001-mvp/spec.md#multiple-selection-and-drag-and-drop).

Limit monitoring to the displayed directories, their immediate entries and the file in Details. Exclude recursive watching, indexing, content search, [Git status](../2026-10-27-git-worktrees/spec.md) refresh and merging external edits into drafts. Keep existing access, sandbox and network boundaries.

## Browser listings

- **E1** Reflect creation, removal, rename and metadata changes in every visible browser showing the directory, including other windows. If the directory itself moves, disappears or becomes inaccessible, keep the last usable listing at its original location and show the existing unavailable state. Never navigate or request new access automatically.
- **E2** Keep sort field and direction, hidden-file visibility, column widths, scroll position and focus. Retain surviving selected URLs and reconcile the primary item under [A19](../001-mvp/spec.md#multiple-selection-and-drag-and-drop). Add no history visit. Defer listing changes during inline rename until it commits or cancels. A draft can outlive its row under [E4](#drafts-and-recovery).

## Details

- **E3** Refresh File information independently of content, including size, dates and permissions. When a clean file’s content changes, reload its text, Markdown, SVG, HTML, image, video or PDF preview in the current mode. Retain scroll where possible. Fall back from Edit to Preview if editing becomes unavailable. Reload a changed video in the paused state. For removal or a change of type, follow the reconciled selection and use the existing unavailable state where appropriate.
- **E9** Changes to other entries must leave the displayed document intact, including playback, page or scroll position, mode, caret, selection, Undo and Find state. The same applies when a check finds the file unchanged. Check the selected file even when the listing shows the same name, size and modification date.

### Drafts and recovery

**E4** Automatic refresh never opens a Save/Discard prompt. While a document is dirty or saving, automatic updates preserve its text, dirty state, caret, selection, scroll and Undo, including in Preview. If editing starts during a clean reload, reject the pending replacement and check the draft against disk.

- Use the [Save baseline](../../notes/0003-listing-and-pane-state.md#safe-save-baseline) to decide whether to show **Changed on disk**. A replacement with identical bytes still conflicts if the file identity changed. Distinguish a missing file or unreadable version from a verified change. Keep the notice non-modal until the conflict resolves. Clear it when the baseline validates again or the draft is resolved. If Undo returns the draft to its clean state, reconcile against disk.
- If an external rename, removal, visibility or type change affects the edited file, update the listing normally. Details keeps the draft and its original path even when another row becomes primary. Never retarget the draft to a replacement or a surviving row. Explicit actions that would leave the draft still follow [A12](../001-mvp/spec.md#details-sidebar-and-preview-editor). Resume following the primary item when the draft is resolved.
- Offer **Reload from Disk** on the notice. After confirmation, replace the draft with the current disk text and clear the notice. Leave the draft intact on cancellation, a failed read, a newer edit or a change of document. Reject a version superseded during the read. If the file is missing, unreadable or incompatible, explain why and keep the draft available to copy.
- When Discard leaves the same file selected, show its current disk version or the unavailable state without another Refresh. Discard during navigation or close continues the requested action. Preserve [A13](../001-mvp/spec.md#details-sidebar-and-preview-editor) conflict checks and retain edits on Save failure. Conflict guidance must reflect the available recovery actions.

### Changes across windows

**E10** Each open document has its own baseline. A successful Save updates the writer’s baseline and preserves the editor and Undo. Suppress the redundant reload and warning only for that write in that document. Other windows showing that file reload a clean document or warn on a conflicting draft. During Save, defer the comparison until the write succeeds or fails. Check the latest disk state against the resulting baseline, even if a single notification covered both writes.

## Coalescing and lifecycle

- **E5** Debounce changes per browser and document within the [watcher’s existing bounds](evidence/change-source-feasibility.md). Limit outstanding reads, make progress during sustained writes and reconcile the final state when writes stop. Keep reads off the main thread, cancellable and safe against obsolete results. Avoid flicker and interrupted typing. Reuse existing Save, transfer, rename and Trash outcomes without duplicate reloads or notices. Reconcile any independent change in the same burst.
- **E6** Follow browser identity across layout changes, navigation, history and window restoration. Release watches for departed directories, hidden browsers, closed windows and files no longer displayed. On foreground return, reconcile each visible ordinary listing and displayed document once.

  If monitoring is known to be unavailable or unreliable, indicate the limitation without interrupting work. Keep manual Refresh and foreground reconciliation available. Registration alone cannot guarantee remote change delivery. Do not poll.

- **E7** In the signed sandbox, retain existing grants for the lifetime of monitoring and reads. Handle atomic replacements and changes on cloud-backed folders and mounted volumes within the reporting limits in E6. Add no entitlements.
- **E11** Reconcile on wake and when a hidden browser returns, even if the app stays active. Combine overlapping triggers. Automatic refresh never watches or reruns an [active recursive search](../001-mvp/spec.md#current-folder-search). Keep existing query and manual Refresh behaviour. Details continues to follow a selected result. Reconcile the ordinary listing when search ends. Explicit navigation, Back/Forward and incoming opens take precedence over automatic work. After a deferred change, reconcile only the location that remains current.

## Accessibility

**E8** Follow the [native accessibility baseline](../001-mvp/spec.md#accessibility-baseline). Keep focus in place and routine updates silent. Make the notices and recovery controls keyboard accessible. VoiceOver announces the conflict once when it appears, without repeating it on successive writes. Compare idle and burst resource use under the [shared performance checks](../../engineering-and-review.md#performance-checks-for-feature-development).

## Acceptance criteria

[Validation](validation.md) owns the criteria, verdicts and remaining coverage for each requirement.
