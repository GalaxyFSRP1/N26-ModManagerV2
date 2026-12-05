NASCAR 26 Garage v0.0.1-beta.1
============================

Extract the entire ZIP into a folder you can write to. Run NASCAR26 Garage.exe.
Requires the .NET 8 Desktop Runtime for Windows x64.

Working with the original Mod Manager
-------------------------------------
For the simplest setup, extract Garage into a subfolder named NASCAR26 Garage
inside the folder that contains NASCAR26 Mod Manager.exe. Garage finds the
original app in that parent folder. If you extracted Garage elsewhere, click
Original Manager Location and select the original EXE. Keep the original EXE
with its own files. Open Original Manager launches it from its own folder.

Garage handles one-click installation and removal for supported DLL mods.
Close the game and the original manager before using those actions. For track
and career workflows, open the original manager and drag the ZIP from Garage's
Local ZIP Library onto its window. Use the original manager for online mode.
Mods are for offline play.

Package folders
---------------
data  Garage preferences and saved original manager path
mods  Garage's downloaded and imported mod ZIPs
bin   Garage updater files and the previous Garage executable after an update

These directories belong to Garage. The original manager has separate folders.
Previous Downloads opens packages from the older standalone Garage build.

Updates
-------
Garage checks the repository's versions.json when the app opens. You can also
click Check for Updates. A newer release is downloaded and checked against
SHA-256 hashes for the ZIP and EXE. Once Garage reports that the update is
ready, close the app to install it and open Garage again. The updater replaces
the Garage EXE and leaves your mod library and preferences in place. Get the
full ZIP to refresh README and changelog files.

If an update fails, check bin\update-error.txt. After a successful update,
bin\Garage.previous.exe is the previous executable. To restore it, close
Garage and copy it over NASCAR26 Garage.exe. Garage will check for the newer
release again the next time it starts.

Includes Mods Loader 1.3.3 by Goldensloth1.
https://github.com/goldensloth1/NASCAR26-Mod-Manager/releases/tag/v1.0.24
