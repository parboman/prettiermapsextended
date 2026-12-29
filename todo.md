# prettiermapsextended — todo

<!-- FORWARD-LOOKING BACKLOG — loose ideas and known work not yet scheduled.
     One line per item (a few lines when context is load-bearing).
     Promote to nextsession when scoped/started; delete when done/dropped.
     May be empty. Repo-shaped items only — Pär-facing ideas and decisions
     go to Capture instead.
     Sections say who or what an item waits on; move an item when that changes. -->

## Parked

- **Exact-duplicate styles share one checkbox.** Two renderer styles with the same source layer *and*
  style name collide, because `ui/dialog.py` `populate_layers` keys checkboxes by
  `(layer id, source layer, style name)`. Fix: key by style index. Also a Known limitation in
  `CHANGELOG.md`. Trigger: a real MapTiler style shows it (no open GitHub issue reports one,
  checked 2026-12-29).
