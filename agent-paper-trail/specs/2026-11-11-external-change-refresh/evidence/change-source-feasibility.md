---
task: change-source-feasibility
verdict: Passed
closed: "2026-12-12"
---

# Change-source feasibility

FSEvents with file-level events is the selected change source. A file-descriptor `DispatchSource` on the directory misses in-place writes and permission changes to its entries, and one on a file stops reporting after an atomic replacement; path-based FSEvents reports creation, in-place writes, metadata changes, rename, removal, atomic replacement and root rename. FSEvents reports resolved, current on-disk paths and nested-folder events, so targets are canonicalised and filtered to the directory and its immediate entries or to the single file, matching case-insensitively unless the volume is case-sensitive; dropped-event and root-change flags always report.

`ChangeWatch` coalesces raw signals on a monotonic clock. It notifies 200 ms after the latest signal with a deadline 1 s after the first. Cancellation or release ends registration and suppresses queued signals. [Source implementation](https://github.com/bcinarli/pane-peek/pull/191).

A certificate-signed sandbox probe using PanePeek’s folder access and watcher received changes outside its container on local storage and a mounted APFS disk image. Both directory and file watches continued across atomic replacement under a reopened read-only bookmark from a native folder open. The file-descriptor comparison showed the same limitations on both volumes.

In an instrumented signed review build, directory and file watches reported atomic replacement and the next write both after local folder selection and after relaunch. Reads returned the new contents. Closing the watched window released its access object and stopped callbacks.

Acceptance covers only the local change source. Cloud-backed storage, network volumes and sleep/wake remain unverified. A mounted image does not establish physical removable-media support. Network registration can succeed without remote event delivery. See [monitoring limits](../spec.md#coalescing-and-lifecycle) and [per-document reconciliation](../spec.md#changes-across-windows).
