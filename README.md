# Clinic Diagnostics

Temporary Windows compatibility tools for one specific invoice application. Download the [latest release](https://github.com/DaemonSK/clinic-diagnostics/releases/latest). The invoice application and its data are separate.

## Run a test

Place [ClinicDiagnostics.exe](https://github.com/DaemonSK/clinic-diagnostics/releases/latest/download/ClinicDiagnostics.exe) alongside the installed invoice EXE, keep the original filenames and open the tester. Select **Run full test**. Leave the sample window alone until it closes. Use **Cancel** or Esc to stop.

The tool verifies the local program, copies it to a fresh folder and enters fictional data. It checks PDF, Word, print preview, Excel, backup, a restored database, a protected dummy credential and a restart. No physical print job is sent. A same-version restart exercises the update startup checks on supported releases. A newer verified candidate can be tested using a separate local copy. The production program is never replaced by these tools.

The tester uses .NET Framework 4.7.2 or newer. The invoice application itself requires 64-bit Windows. [ClinicReceiver.exe](https://github.com/DaemonSK/clinic-diagnostics/releases/latest/download/ClinicReceiver.exe) is for the support PC only.

## Report sharing

Sharing starts off. **Save report** writes a small file you can open in the receiver. **Connection** also supports an existing shared folder or the owner's GitHub reporting channel.

GitHub mode is public. It replaces the body of one issue. GitHub may retain prior edits. Only the format version, random run ID, time, tool version, system build and bitness, test version numbers and fixed outcome codes are submitted. The receiver accepts that exact format. It never interprets issue text as a command.

Do not post patient data, contact details, filenames, screenshots, logs or credentials. Never enter a production app key. Use **Disconnect** to stop automatic transfers. Revoke temporary GitHub access after testing.

## Tool updates

A signed manifest binds each tool to its own release version, file size and SHA-256 digest. The tool checks for a newer version when opened. You can install with one click or enable automatic installation in **Connection**. Keep the executable in a writable folder. Download checksums are listed in each release. Windows may show an unknown publisher warning because the update signature is separate from Windows Authenticode.
