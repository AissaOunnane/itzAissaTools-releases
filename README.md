# itzAissa Tools

An all-in-one Windows utility hub — one clean app instead of a dozen tiny helpers.

Built with WPF on .NET 10, ships as a single self-contained executable (no installer, no runtime download, no external packages).

---

## What's inside

### Process Priority
Pick a CPU priority for any app and have Windows apply it automatically on every launch.

- Rules are written to the Windows **IFEO** (`Image File Execution Options`) registry key, so they survive reboots and apply before the process starts.
- Optionally applies the priority to an already-running instance.
- Saving a rule asks Windows for administrator approval **once** — the app itself keeps running unelevated so Explorer drag-and-drop keeps working.

### Memory
Reclaim cached and standby RAM on demand, using the same native calls Mem Reduct uses.

- Choose which memory region classes to clean (working sets, standby lists, modified page lists, …).
- Manual clean, threshold-based auto clean, and a repeating interval timer.
- Live memory readout in the tray tooltip, plus a tray shortcut for a quick clean.

### Scanner
Inspect any file or folder with **45 forensic engines** before you run it. Read-only — nothing is ever executed.

- **Identity**: SHA-256 / SHA-1 / MD5, PE headers, architecture, subsystem, entry point, entropy.
- **Signatures**: embedded Authenticode *and* catalog signatures (so Windows system binaries are recognised correctly).
- **Structure**: sections, imports, exports, TLS callbacks, debug directory, overlay/polyglot detection, mitigation flags.
- **Behaviour**: 45 engines covering persistence, injection, credential theft, AMSI/ETW tampering, packers, loaders, clipboard and screen capture, crypto clippers, LOLBin abuse, script deobfuscation and more.
- Folder scans walk recursively and rank every file by risk.
- Export a JSON report of the full run.

### Updates
The app checks this repository for a newer release on launch.

- A **version badge** appears in the header when an update is waiting.
- Clicking it reopens the update dialog at any time.
- **Update now** downloads the new build, replaces the running executable in place, and restarts — your settings and rules are kept.

---

## Download

Grab the latest `itzAissaTools.exe` from the [**Releases**](../../releases/latest) page.

It is a single self-contained file. There is nothing to install:

1. Download `itzAissaTools.exe`.
2. Put it anywhere you like.
3. Run it.

> **Note:** because the build is unsigned, Windows SmartScreen may warn the first time you run it. Choose **More info → Run anyway**.

### Requirements

- Windows 10 or Windows 11, **64-bit**
- No .NET runtime install needed — the runtime is bundled

---

## Using it

The window has a tab strip across the top: **Home**, **Process Priority**, **Memory**, **Scanner**.

- **Minimising** (or the close dialog's *Minimize to tray*) keeps the app running in the notification area so priority rules and the memory timer stay active.
- **Exiting** from the tray menu quits completely.
- Closing with the **X** asks whether you want to exit or minimise to tray.

Administrator prompts only appear when a feature actually needs them (saving a priority rule, cleaning protected memory regions).

---

## Privacy

Everything runs locally on your machine.

- Scans are **read-only** and never upload anything.
- No telemetry, no analytics, no accounts.
- The only network request the app makes on its own is the update check against this repository's public release API.

---

## Building from source

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true `
  -p:DebugType=None -p:DebugSymbols=false
```

The single-file executable lands in `bin/Release/net10.0-windows/win-x64/publish/itzAissaTools.exe`.

Requires the .NET 10 SDK.

---

## Releasing a new version

1. Bump the version in `CorePilot.csproj`:
   ```xml
   <Version>1.1.0</Version>
   <FileVersion>1.1.0.0</FileVersion>
   <AssemblyVersion>1.1.0.0</AssemblyVersion>
   ```
2. Publish with the command above.
3. Create a GitHub release tagged `v1.1.0` (the tag must parse as a version).
4. Attach the published `itzAissaTools.exe` as a release asset.

Existing installs will offer the update on their next launch.

---

## License

Free to use for personal and commercial work.
