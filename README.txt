DCF Windows Right-Click Installer

1. Extract this ZIP to a normal folder.
2. Double-click Install-DCF.bat.
3. Right-click a .dcf file in File Explorer and choose one of the DCF actions.

Installs dcf.exe and dcf-menu.bat to %LOCALAPPDATA%\DCFTools, adds that folder to your user PATH,
and creates four per-user context-menu actions:
  DCF: Extract Here
  DCF: Extract to Folder
  DCF: Verify Archive
  DCF: List Contents

The menu commands invoke the installed BAT by its full path and call the bundled dcf.exe directly,
so they do not depend on file associations or VS Code. The installer writes the registry entries
itself because the install location is specific to the current Windows user.

If an action's command-line syntax differs in your dcf.exe build, edit dcf-menu.bat.
