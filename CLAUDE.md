# Controller Toggle: notes for Claude Code

Xbox Game Bar widget + Windows service that turns a handheld's built-in controller off/on
(manually, or automatically while an external controller is connected). Made for the Lenovo
Legion Go S. Public repo: https://github.com/DecentSoul-projects/GoSControllerToggle (MIT).
`README.md` is the user-facing page; `docs/index.html` is the GitHub Pages page.

## Layout

- `src/Helper/`: the service + CLI (.NET Framework 4.8, x64, C# 7.3, no NuGet at build time).
  - `Core/DeviceScanner.cs`: finds the built-in pad and external pads (most bugs live here).
  - `Core/ToggleCore.cs`: worker thread, pipe commands, `Enforce` (applies the desired state).
  - `Core/AutoPolicy.cs`: auto-mode transitions. `Core/Settings.cs`: `%ProgramData%\ControllerToggle\settings.ini`.
  - `Native/`: cfgmgr32, SetupAPI (`SetEnabled` for on, `MarkDisabled` for off), USB port cycle, device notifications.
  - `Ipc/PipeServer.cs`: `\\.\pipe\ControllerToggle`, one command per line, JSON state replies.
- `src/Widget/`: UWP Game Bar widget (Microsoft.Gaming.XboxGameBar 7.3, .NET Native in Release).
  Talks to the service with raw `CreateFileW` on the pipe (`HelperClient.cs`).
- `installer/`: `Install.ps1`, `Uninstall.ps1`, `Restore-Controller.cmd`, `SetupLauncher/` (the
  single-file `Setup.exe` that embeds the zip). `.cmd` files must stay CRLF.
- `build/Build.ps1` (run via `Build.cmd`): finds VS 2022 + Windows SDK, creates/reuses the
  self-signed cert in `signing\`, compiles helper (csc) and widget (MSBuild), packages
  `dist\ControllerToggle-Setup.exe` and `.zip`.
- `.github/workflows/build.yml`: CI build check only (it makes its own cert; never release from it).

## Building

Windows + Visual Studio 2022 with the "WinUI application development" workload and its
"Universal Windows Platform tools" component. Run `Build.cmd` (or `powershell -File build\Build.ps1`).
The helper's `--selftest` runs at the end of the build and checks native struct sizes.

`signing\` (pfx, cer, password) is git-ignored and must never be committed. Keep reusing the same
cert: installed copies trust only that certificate, so a new one forces users through the cert
step again. Releases are built locally and uploaded by hand on GitHub (Releases > Draft a new
release, attach the exe and zip).

## Testing on the device

Helper CLI (run on the handheld):
`"C:\Program Files\ControllerToggle\ControllerToggleHelper.exe" --list` (what it detects),
`--status`, `--ping` (tests the pipe), `--restore` (emergency on + auto off), `--selftest`.
Logs: `C:\ProgramData\ControllerToggle\helper.log` and `install.log`.

## Hard-won facts (don't regress these)

- **Go S gamepad is `USB\VID_1A86&PID_E310&MI_01`** (driver `xusb22`, "Xbox 360 Controller for
  Windows"). `MI_00` is the built-in **keyboard**: never target by interface number. The scanner
  finds the gamepad by driver (`Service == xusb22` or class GUID XnaComposite
  `d61ca365-5af4-4486-998b-9db4734c6ca3`), which still works while it's disabled.
- **Virtual-pad detection**: every device descends from `ROOT\ACPI_HAL`, so "has a ROOT\
  ancestor" is wrong. A device is real hardware if a `PCI\` or `ACPI\` node is in its lineage.
- **Never disable with `DIF_PROPERTYCHANGE`/`DICS_DISABLE` (or pnputil / Device Manager) during a
  session.** Its query-remove breaks Windows 11's system controller navigation (Game Bar, taskbar)
  for EVERY controller until reboot, even when the request is vetoed and the pad stays on.
  Restarting explorer, Game Bar or GameInputSvc doesn't fix it. explorer.exe and Steam always hold
  the pad (Kernel-PnP event 225 in the System log names the holders), so the polite disable was
  always vetoed (`ERROR_INVALID_DATA` after ~5 s). Fix (v1.1.1): `SetupApi.MarkDisabled` writes
  `CONFIGFLAG_DISABLED` via `SPDRP_CONFIGFLAGS` (no notification), then `UsbPort.TryCycle`;
  apps see a plain unplug, which is harmless. Enabling via `DICS_ENABLE` is fine. Verified on the
  Go S, Dec 2026: power-cycle alone, quiet disable and re-enable all left Game Bar navigation
  working. A disable applied at boot (before anyone holds the pad) was also fine.
- **Smart App Control** blocks everything here (self-signed). Install.ps1 stops with a clear
  message when it's on; Restore-Controller.cmd and Uninstall.ps1 fall back to
  `pnputil /enable-device` when the helper can't run. Install.ps1 avoids .NET calls before its
  SAC/Constrained Language Mode check.
- The widget is sandboxed (AppContainer, Low IL): the pipe DACL grants ALL APPLICATION PACKAGES
  and has a Low mandatory label. Don't use `NamedPipeClientStream` in the widget.
- Windows PowerShell 5.1 quirks: with `$ErrorActionPreference = 'Stop'`, redirecting a native
  command's stderr (`2>$null`, `*>`) can throw. Scripts must stay ASCII (no BOM handling issues).

## Verified behaviour (Legion Go S, Oct 2026)

Detection, manual on/off, Steam losing the pad, and auto mode with an 8BitDo Ultimate 2 all work.
Other handhelds (Legion Go/Go 2, ROG Ally, MSI Claw, Zotac Zone) are recognized but untested.

## Open items

- GitHub Pages: enable Pages from `main` `/docs`, then add the Google Search Console
  verification meta tag where `<!-- GOOGLE_SITE_VERIFICATION -->` is in `docs/index.html`.
- Optional: sign with a publicly trusted cert (e.g. Azure Artifact Signing) so Smart App Control
  can stay on.

## Commits

Author as `DecentSoul-projects <DecentSoul-projects@users.noreply.github.com>`.
