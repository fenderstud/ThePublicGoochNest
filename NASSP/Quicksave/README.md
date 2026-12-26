# Quicksave Upgrade + Archiving v1.0.0-rc2

**Prerelease** · [Download the Windows ZIP](https://github.com/fenderstud/ThePublicGoochNest/releases/download/quicksave-v1.0.0-rc2/Quicksave-Upgrade-Archiving-v1.0.0-rc2.zip) · [Release notes](https://github.com/fenderstud/ThePublicGoochNest/releases/tag/quicksave-v1.0.0-rc2) · [SHA-256](SHA256SUMS.txt)

**For Project Apollo – NASSP only.** This Windows add-on requires an existing, working NASSP installation in Orbiter. It works with NASSP spacecraft only. It leaves stock spacecraft and unrelated add-ons’ saves alone.

Thank you to **Martin Schweiger** and everyone who built and maintained Orbiter’s original scenario, save and quicksave systems. Orbiter writes the flight state. GoochNest adds mission names, checklist details, local previews on supported hosts and a way to archive older saves.

Use Orbiter’s normal **Save** or **Ctrl+S**. Find the new flight in **Scenarios → Quicksave** by mission, signed mission elapsed time (MET), date, procedure and focused vessel. To file older flights, use **Extras → Archive NASSP Quicksaves** at the Launchpad.

## Install

1. Back up your flight saves. Close Orbiter and its Launchpad.
2. Extract the ZIP to its own local folder outside Orbiter. Keep the files together.
3. Double-click **Check compatibility.cmd**. Paste the path to the Orbiter folder containing Orbiter.exe or Orbiter_ng.exe. Review the detected build, NASSP vessels and archive folder. This check makes no changes.
4. Double-click **Install.cmd** and enter the same folder. The installer repeats the checks, selects one build and verifies the installed files.
5. Open the Launchpad. Look under **Extras** for **Archive NASSP Quicksaves**. The module loads automatically. No additional MFD, key binding, scenario or activation is required.

Run the installer once per installation. A successful check means the required files and APIs are present. Run the first save and reload on a test flight before using a long mission. If PowerShell is restricted, ask the computer administrator to review Setup.ps1.

## What changes

- The active file is `Modules\Startup\QuicksaveUpgrade.dll`. A recognized old `Modules\Plugin\SaveFlight.dll` gets a compatibility placeholder so the previous activation cannot run a second save handler. A clean installation adds only the startup DLL.
- Previous DLLs are backed up in a uniquely named folder under `QuicksaveUpgrade-Backups`. Installation preserves both Orbiter configuration files, flight states, scenarios and pictures.
- Each eligible quicksave gets a local description under `Html\Scenarios\SaveFlight`. On compatible modern hosts a JPG may accompany it when you save in the spacecraft panel or virtual cockpit. No pictures are taken from the generic cockpit. Beta r90 provides text only.
- The add-on uses NASSP’s saved MISSNTIME from the focused spacecraft. It reads the active checklist from the local workbook when available. An inactive or unavailable procedure never supplies an invented step. Dates and clock times use the computer’s local time.
- Only completed quicksaves carrying this module’s matching save ID are renamed. The new description preserves the native flight state from BEGIN_ENVIRONMENT onward. The native file is retired only after the new file is committed. An error can leave the original or both copies. No periodic autosaves run.

## Archive and resume

**Double-clicking the Extras item or choosing Edit starts the move immediately.** You do not need to load a flight. On hosts that support the extra toolbar button the same command is also available in flight.

The command examines direct .scn files in `Scenarios\Quicksave`. It keeps **one newest eligible NASSP quicksave across all missions** by file write time, with the filename breaking a tie. It files older eligible saves by mission and **the day you archive them**.

    Scenarios
      Quicksave
        [newest eligible NASSP quicksave]
      Archives
        Apollo 9 - YYYY-MM-DD
          [older Apollo 9 saves]
        Apollo 9 - YYYY-MM-DD (2)
          [another batch from the same day]

A local relative ScenarioDir replaces Scenarios when configured. Files in subfolders, current state outside Quicksave, foreign spacecraft, missing or conflicting focus, unsupported class names, invalid MET, incomplete blocks, locked, read-only or linked files are left alone. The archive operation preserves scenario bytes and preview links. Existing archives are never merged or overwritten. There is no automatic purge.

To resume, select **Scenarios → Archives → mission and date → flight**. To return a file to Quicksave, close Orbiter and copy the .scn back under an unused filename. Keep the shared HTML and JPG files with the installation when backing up or moving the flights.

## Compatibility and limits

- Windows Orbiter with matching Project Apollo spacecraft modules, configuration and a writable local scenario tree. The installer checks installed vessels, binary architecture, required Orbiter exports and the package checksums. It refuses unknown replacements and inconsistent hosts.
- Included targets are 64-bit Orbiter, 32-bit Orbiter Beta r90 and 32-bit Orbiter 2024. Modern targets require matching Microsoft Visual C++ v14 runtime libraries. Setup checks their required functions. All three targets have Launchpad coverage. See [validation](VALIDATION.txt) for exact evidence.
- Supported focus classes are ProjectApollo Saturn5, Saturn1b, LEM, their listed variants and NASSP EVA or LEVA. Both slash directions work. A suit without its own MET must link to exactly one matching CSM or LM in the same mission. The description names that clock source. Missing or ambiguous links are skipped. Other vessels in the scene do not qualify a flight. The module uses no cockpit coordinates or DLL memory offsets.
- Keep scenarios and previews on a local drive without redirected or synced reparse folders. Use a short installation path. Overlong destinations, saves over 64 MiB and redirected paths can prevent processing. The add-on leaves those original saves in place. Use trusted local NASSP checklists.
- This utility organizes saves. It does not convert a save between incompatible NASSP versions or repair a damaged scenario. The version is a release candidate pending cockpit checkout.

## Remove or roll back

Close Orbiter. Move `Modules\Startup\QuicksaveUpgrade.dll` out of the installation. If the installer replaced a legacy plugin, also move its placeholder out of `Modules\Plugin`. To restore the previous build, copy the matching backup files back. Rename `QuicksaveUpgrade.dll.previous` to `Modules\Startup\QuicksaveUpgrade.dll` and `SaveFlightLegacy.dll.previous` to `Modules\Plugin\SaveFlight.dll` where present. If removing the old plugin permanently, disable its old SaveFlight entry in Modules. Keep Quicksave, Archives and the preview folder.

[Credits and AI disclosure](CREDITS.txt) · [GPL license](COPYING.txt)

The [release ZIP](https://github.com/fenderstud/ThePublicGoochNest/releases/download/quicksave-v1.0.0-rc2/Quicksave-Upgrade-Archiving-v1.0.0-rc2.zip) includes the source code and build instructions in `Source/README.txt`.
