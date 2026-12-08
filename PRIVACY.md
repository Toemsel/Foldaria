# Foldaria Privacy Policy

Effective date: 8 December 2026

This policy explains how Foldaria, a file manager for Windows by Thomas Christof, handles your data. It applies to every
edition of Foldaria: the Microsoft Store version and the standalone download.

## In short

- Foldaria does not collect, transmit, sell or share any personal data.
- Foldaria has no account, no telemetry, no analytics, no advertising and no tracking.
- Foldaria makes no network connection of its own. Everything it stores stays on your PC.

## Data stored on your PC

Foldaria saves the following in your Windows profile, in the folder `%APPDATA%\Foldaria`. Only you and programs running
under your Windows account can read it.

- **Settings and layout:** your preferences, theme, sidebar entries, open tabs and windows, column layouts, the view
  you chose for each folder, menu customisations, the entries other programs add to the context menus, so menus
  open quickly, and Windows' internal names for "Run as administrator" and "Edit in Notepad", so they work in
  every language.
- **Search index:** the names and locations of apps, files and folders on your drives, so the search popup can find
  them quickly. It is built on your PC and never leaves it. To keep it up to date, Foldaria reads the list of changes
  Windows keeps for each drive (only which files and folders changed, not their content). Under Settings → Search &
  Indexing you choose which drives are indexed; switching a drive off deletes its part of the index at once. The
  Recycle Bin and other trash folders are left out of the index.
- **Search picks:** which results you chose in the search popup, so they rank higher next time.
- **Folders you opened:** a list of the folders you visited, so the address bar can suggest them as you type.
- **Commands you typed:** the last 100 commands you typed after `>` in the address bar, so they can be suggested
  again. Settings → General → "Clear history" forgets them, and the folders you opened too.
- **Crash reports:** if Foldaria closes unexpectedly, a technical report is saved in the `dump` folder and deleted
  after 30 days, or as soon as you report it.

Quick Look keeps the working files of its web page previews (see below) in `%LOCALAPPDATA%\Foldaria\WebView2`.

In the Microsoft Store version, Windows keeps all of this in the app's own private storage and removes it when you
uninstall the app.

When you turn on **Start with Windows** or **Replace Windows Explorer**, Foldaria writes the matching entries to your
user's part of the Windows registry. Turning the option off removes them.

While **Replace Windows Explorer** is on, Foldaria's windows are in Windows' own list of open folder windows, as File
Explorer's are, so that "Show in folder" in your browser or other apps can select the file in Foldaria. As with File
Explorer, other programs on your PC can see in this list which folder each window shows. Nothing leaves your PC.

## Your files and folders

Foldaria shows, opens, copies, moves, renames and deletes files only when you ask it to. All of this happens on your
PC. File icons, context menus, the Recycle Bin, network drives and cloud folder status come from Windows itself.

Other programs can add entries to Foldaria's context menu, as they do in Windows Explorer. Those entries run the other
program's code, and that program's own privacy policy applies to them.

If you don't have permission to open a folder on your PC or to rename something, Windows may ask you to allow it.
If you agree, Windows may permanently give your account access to that folder. Foldaria doesn't change any
permissions for this itself.

When you restore something from the Recycle Bin, Foldaria updates who can open it, as Windows does. The restored item
gets the permissions of the folder it returns to. Permissions set directly on an item stay. If an item inside a
restored folder was set not to take over permissions from its folder, it takes them over again, so other people
who can use that folder may be able to open the item. If the restored item replaces another one, the replaced item
normally goes to the Recycle Bin and gets the Recycle Bin's permissions. As Windows does, Foldaria saves the
replaced item's original location, its size and when it was deleted next to it in the Recycle Bin. Nothing
leaves your PC.

Archives such as ZIP files are opened and extracted on your PC. To decide whether to open an archive itself,
Foldaria asks Windows which app opens that type of file. It does not change your default apps.

For "Open with" in a file's context menu, Foldaria asks Windows which apps it suggests for that type of file, and reads
which apps you picked for it before, only to list them. It never changes what Windows keeps. Foldaria keeps its own short
list of the apps you opened each type of file with, so the one used last comes first. That list (`open-with.json`) stays
in Foldaria's settings folder on your PC, and nothing leaves your PC.

In the grid view, pictures and documents show Windows' own thumbnails, and a folder can show its newest pictures and the
icons of its other files. For a folder, Foldaria reads only its list of files, not their content, and stores nothing of
them.

Columns you add to a folder's view show details read from your files on your PC: for example a picture's camera
settings, a song's artist, a document's page count, a program's signer, or where Windows noted a downloaded file
came from. Some columns read whole files, to work out a checksum, count lines or measure loudness. Checking who
signed a program does not go online. These details are shown only while Foldaria runs; they are not stored, and
nothing leaves your PC.

## Pocket

The Pocket is off unless you turn it on (Settings → Pocket). While it is on, it keeps what you drop on it and the
screenshots you take. Only if you also turn on "Include clipboard" does it keep what you copy in any app (text, links,
pictures, files and folders). Copies that a password manager marks as private are never kept. Text that looks like a
password is kept but never shown readable. Your files and folders stay where they are; the Pocket only remembers where
they are. What exists only in the copy or inside another app (text, links, pictures, screenshots, email attachments) is
saved in `%LOCALAPPDATA%\Foldaria\Pocket`, and so is everything you pin. Everything stays on your PC.

By default, what you drop and your screenshots are deleted after 24 hours, and what comes in from the clipboard after
one hour. You can change both times under Settings → Pocket. Using an item starts its time again. Everything that is not
pinned is deleted when Windows restarts or you sign out. Turning the Pocket off deletes everything in it except what
you pinned; you can open the Pocket's folder from Settings at any time.

The File dialog companion (on by default, Settings → Windows integration, also while the Pocket is off) helps with
other apps' Open and Save dialogs: when such a dialog is in front, the notch at the top of the screen offers your
Foldaria tabs and a folder search. For this Foldaria notices which window is in front, and in such a
dialog it reads only what kind of dialog it is and the file name you typed (so it stays as it was). When you pick a
folder, Foldaria types that folder's path into the dialog. It stores nothing about the dialog or the app, and nothing
leaves your PC.

## Commands and terminals

When you type a command after `>` in the address bar, Foldaria starts it in the terminal you chose (Settings → Windows
integration), in the folder on screen. Foldaria only looks at which terminals are installed. The command runs in that
terminal, not in Foldaria. With Ctrl+Enter, Windows asks you for administrator rights first. Nothing is sent anywhere.

## Phones, cameras and other devices

When you plug in a phone, camera or other portable device, Foldaria shows it through Windows so you can browse its
folders. Foldaria never changes anything on the device. Files you copy go to the folder you choose. To open a file,
Foldaria first copies it to its own folder in your Windows temporary folder (`%TEMP%\Foldaria`). That folder is emptied
the next time Foldaria starts. Nothing is sent anywhere.

## Files in use by other programs

When a file can't be changed because another program is using it, Foldaria asks Windows which programs have it open
and shows their names, each with the program's icon, which it reads from the program's file on your PC (not from a
network drive). Only if you click **Close app** or **Force close** does Foldaria ask that program to close, or
end it. If Windows needs administrator rights for that, Windows asks you first. Foldaria stores and sends nothing of this.

## Quick Look previews

Quick Look shows the content of the file you select, on your PC. Pictures, PDFs, fonts, text and archives are read by
Foldaria and Windows. Fonts are not installed. Web pages and Markdown files are shown with Microsoft Edge's WebView2
engine: scripts are turned off and nothing is loaded from the internet, only the files next to the page. Office and
other documents are shown by the preview programs installed on your PC, as in Windows Explorer; those programs' own
privacy policies apply to them. Videos and music are read and played by Windows on your PC; nothing is sent anywhere.
A video or song that is stored only online is first downloaded by your cloud app, as when you open it.
The volume you set in Quick Look, and whether its sound is off, are kept in `settings.json` with your other settings.

## Ransomware protection

When Windows Security's ransomware protection ("Controlled folder access") stops Foldaria from changing a file,
Foldaria reads Windows Security's log on your PC to tell you which folder is protected. It reads only those entries and
sends nothing anywhere.

## Replacing Windows Explorer in the Microsoft Store version

When you turn on **Replace Windows Explorer** in the Microsoft Store version, Foldaria watches for new File Explorer
windows while it runs. It reads only which folder such a window shows and which item is selected, opens that folder in
Foldaria and closes the Explorer window.

## Network locations and cloud folders

Foldaria shows network shares and cloud folders (for example OneDrive) through Windows. When a network location needs a
password, Windows asks for it in its own dialog. Foldaria never sees or stores your passwords. Storage figures for cloud
folders come from the provider's app installed on your PC.

## Linux distributions (WSL)

If Windows Subsystem for Linux is installed, Foldaria reads the list of your Linux distributions from the Windows
registry to show them in the sidebar. It opens a distribution's files only when you click it, through Windows, and
stores and sends nothing of this.

## Crash reports

Foldaria never sends a crash report on its own. After a crash it may ask whether you want to report it. Only if you
click **Report on GitHub** does Foldaria open your web browser on a new, pre-filled issue on GitHub
(`github.com/Toemsel/Foldaria`). Nothing is sent until you press **Create** on GitHub yourself.

Before the report is filled in, Foldaria removes personal information. File and folder paths, your user name, your PC
and domain names, and e-mail addresses are replaced with placeholders. The report then contains only technical details:
the Foldaria version, the Windows version and display language, your appearance settings (such as theme and font size),
and where in Foldaria's code the crash happened.

GitHub issues are public. If you create one, GitHub's privacy statement applies to it. You can turn the question off
under Settings → General → "Ask to report crashes".

## Links

The links in Settings → About open the project's GitHub pages in your web browser. The website you visit decides what
it collects, not Foldaria.

## Clipboard

Foldaria reads or changes the clipboard only when you copy, cut or paste, or when you use a command such as "Copy path",
and, while the Pocket is on, at every copy, as described under "Pocket".

## Deleting your data

Uninstalling the Microsoft Store version removes the program and everything it stored. Uninstalling or deleting the
standalone download removes only the program: to also remove its settings, search index and crash reports, delete the
folders `%APPDATA%\Foldaria` and `%LOCALAPPDATA%\Foldaria`.

## Use by children

Foldaria is suitable for people of all ages, including children under 13. Foldaria collects no personal data from
anyone, so it collects none from children either.

## Changes to this policy

This policy is checked with every new version of Foldaria. If Foldaria's handling of data changes, this policy will
be updated and its effective date changed. Earlier versions
remain visible in the history of the repository where this policy is published.

## Contact

For questions about this policy, open an issue at https://github.com/Toemsel/Foldaria/issues.
