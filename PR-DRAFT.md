# Show status bar in Fit mode

## Summary

- make `SpaceController` derive status bar visibility from the active terminal's layout mode
- refresh status bar appearance when the active terminal changes or its layout mode changes
- route Blink menu layout actions through `setLayoutMode(...)` so layout updates use one code path

## Why

- Blink already has safe-area-aware layout modes, so `Fit` is the natural place to show the iOS system status bar
- keeping the behavior tied to `Fit` avoids adding a new setting or layout variant
- using the existing layout setter keeps the refresh path minimal and consistent

## Behavior

- `Fit` shows the iOS system status bar
- `Cover` and `Fill` continue to hide it
