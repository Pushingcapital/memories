# Shortcuts import crash receipt

On 2026-09-17 at 08:12 MDT, macOS Shortcuts 7.0 (4711) quit again while importing the signed 66-action `Fetch Recording Task Feed for Review` artifact, even after switching the app from grid to list view. The library stayed at 235 items and no artifact was installed. The crash receipt is `~/Library/Logs/DiagnosticReports/Shortcuts-2026-09-17-081222.ips`, reporting `EXC_BREAKPOINT`/`SIGTRAP` in AppKit layout. This establishes a local Shortcuts importer crash independent of the 309-action sync draft. Provider and production state remain unchanged.
