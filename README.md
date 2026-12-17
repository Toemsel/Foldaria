[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png)](https://slint.dev)

Third-party licences: [licenses/](https://github.com/Toemsel/Foldaria/tree/main/licenses)

# Version 1.18.1

This version makes Foldaria noticeably faster and fixes a few problems.

## Bugfixes and Performance
- Foldaria is faster overall, for example when drawing icons and code previews.
- Checksums of large files are calculated much faster.
- Large network folders open about twice as fast.
- Searching sub-folders is much faster and starts once you pause typing.
- Deleting files permanently is quicker, especially on network drives.
- Foldaria stays quieter in the background while you aren't using it.
- A folder that can't be read completely now shows an error.
- Sub-folder search finds files again while a drive's search index is being rebuilt.
- The empty folder picture no longer flickers.

## Other
- The program file is larger, in exchange for the extra speed.

# Version 1.18.0

This version lets you choose where long names are cut in the List and Tree. Deleting large folders is also faster and no longer freezes Foldaria.

## New feature(s)
- Settings → Columns → "Where to cut long text": cut long values at the start, middle or end

## Bugfixes and Performance
- File icons now change right away when you pick a different app for a file type
- Foldaria stays responsive while deleting thousands of items
- Moving many items to the Recycle Bin is about 15 % faster
- While renaming, long names now scroll with the cursor
- Tiles and Grid no longer go blank after the window grows or many files disappear

# Version 1.17.0

This version plays videos and music in Quick Look, adds many new columns and an "Open with" sub-menu, and makes transfer questions calmer and clearer. Narrow windows and panes now fit everything in.

## New feature(s)
- Quick Look plays videos and music, with its own controls and a remembered volume
- About 50 new columns for photos, audio, video, documents and code, including file hashes
- The column menu has a search field, categories, and marks for columns that are slow to read
- Columns that read whole files ask before reading large ones; set the limit in Settings → Columns
- "Open with" is now a sub-menu with the apps you used before for that file type
- Narrow panes fold their buttons into a ⋯ menu, so nothing gets covered
- Transfer questions show as a stack of cards, with plainer words and calmer colours
- Sidebar sections can be moved by dragging their header
- Recent now lists every place you open, including the Recycle Bin, Network and devices
- Searches no longer show items from the Recycle Bin

## Bugfixes and Performance
- Restoring with Replace now moves the replaced item to the Recycle Bin instead of deleting it
- Restored items get the access rights of their folder again
- Restoring or deleting in the Recycle Bin no longer affects other items with the same name
- A double-click can no longer answer the next transfer question by mistake
- Deleting files twice no longer brings them back as faded rows
- Ransomware protection warnings now also show when the block is noticed late
- Moving or resizing a column no longer scrolls the list to the top
- In narrow panes, the tabs no longer run under the window buttons
- Splitting a pane no longer hides its tabs one by one
- The search popup opened over the Start menu now stays open
- Long text in the search popup now stays inside its field
- The list of hidden tabs no longer leaves a shadow behind and shows its scrollbar at the edge

## Other
- Sidebar rows now have the same spacing on both sides

# Version 1.16.0

Make the context menus your own, open many more kinds of archives, preview fonts and use Foldaria in eight more languages.

## New feature(s)
- Customize context menus where they open: show, hide and drag entries into your order
- Other programs' sub-menu entries without an icon use their menu's icon
- 27 more archive types open as folders, including packages, e-books, comics and .gz files
- Quick Look previews fonts, with a sample sentence in your language
- Quick Look has Previous and Next buttons
- Eight new languages: Swedish, Czech, Hungarian, Greek, Turkish, Indonesian, Traditional Chinese and Korean
- Three new icon sets: Pebble, Mist and Peekaboo
- All of Settings works by keyboard; mouse clicks no longer leave a focus border
- Settings previews a font in Foldaria's windows before you choose it
- In the Grid, Pictures, Music and other Locations folders keep their symbol on a badge
- When you type > to run a command, a "Command" badge now shows you are in command mode
- Windows can now ask for permission when a local folder or rename is refused

## Bugfixes and Performance
- Scrolling or clicking far down a long list no longer crashes Foldaria ([#11](https://github.com/Toemsel/Foldaria/issues/11), [#12](https://github.com/Toemsel/Foldaria/issues/12))
- Selecting a row far away no longer briefly highlights all the rows in between
- "Try with Windows" for refused deletes now works in every Windows language
- Unreadable folders are no longer silently skipped when merging folders or retrying a copy or move
- Quick Look shows WebP and other pictures supported by installed Windows codecs
- Quick Look shows JPEG and TIFF photos the right way up
- Unreadable disc images show an error instead of an empty folder
- Archive errors no longer mention a password just because of the file's path
- Quickly choosing a theme no longer leaves parts of the window light or dark
- The default font is now Segoe UI, as Settings says, instead of Arial
- After sorting, the current item stays in view near the end of a list
- The Recycle Bin's empty-space menu now offers "Sort by"
- Dragging a tab outside the window shows the move cursor
- Location names in the address bar ignore upper and lower case in every alphabet
- Deleting > in the address bar leaves it empty and shows suggestions
- Address bar badge icons are easy to see in dark themes
- The search popup shows the right program icons for local and network drives

## Other
- Quick Look now opens with Ctrl+Q instead of F3; shortcuts you changed stay
- If another app is the default for an archive type, it opens those archives
- Archives shown as folders get a zip icon when Windows has none
- Context menus are more compact, with lighter icons and new default entries
- Context menu pins and Ctrl+P are replaced by customization; pinned entries stay visible
- The address bar shows "Anywhere" instead of "Jump" when you type several words
- Clearer icons for music, the Recycle Bin and "Show in Windows Explorer"
- The Papercut icon set was removed; Pastel replaces it

# Version 1.15.0

Run commands and open a terminal straight from the address bar, find anything by typing part of its path, and pictures that appear where you are looking first.

## New features
- Type > in the address bar to run a command, or open a terminal, in this folder
- Ctrl+Enter runs it as administrator; your earlier commands are suggested again
- Choose your default terminal in Settings; "Clear history" forgets suggestions and commands
- Search for a path such as docs/notes in the search popup and the address bar
- Answer the Transfers questions with the keyboard, for example Delete, then Enter

## Bugfixes and Performance
- Tiles and Grid show the pictures in view first and skip those scrolled past
- Names with spaces are found whether you type the spaces or not
- Ctrl+Enter on a desktop app in the search popup now opens its folder
- Quick Backspace taps that empty the filter bar no longer go back a folder

# Version 1.14.2

This version fixes "Show in folder" from your browser, the sub-folder search inside archives and two Pocket issues.

## Bugfixes and Performance
- Sub-folder search now works inside archives, without unpacking them
- With Replace Windows Explorer on, "Show in folder" selects the file at once, no more waiting
- Pocket items can be pinned and unpinned while another program has them open
- File names and paths in the Pocket are no longer hidden as passwords

# Version 1.14.1

A small update: the Tree view works inside zip files, and dragging tabs between windows is reliable again.

## Bugfixes and Performance
- The Tree view now unfolds folders inside zip files and other archives
- Dropping a tab onto another Foldaria window works anywhere on that window, not only its lower half
- The Pocket's notch no longer wakes for drags passing far beside it

# Version 1.14.0

This version makes the Pocket's clipboard opt-in and brings the file dialog helper to everyone, even without the Pocket. Tabs are slimmer and the focused pane is easier to spot.

## New feature(s)
- File dialog companion: your open tabs and folder search in every Open and Save dialog, on by default
- Reuse open tabs: opening a folder that is already open brings its tab to the front
- Pocket: copies from the clipboard come in only with the new "Include clipboard" setting
- Pocket: text that looks like a password is shown masked
- Pocket: two keep times, one for dropped items and one for clipboard items
- Lower, slimmer tabs; new tab and both split buttons share one compact button group
- With several panes, the panes that don't have focus are dimmed, so the focused one stands out

## Bugfixes and Performance
- Typing or pasting a file's path into the address bar now opens the file
- Passwords copied from some password managers no longer show readable in the Pocket
- The hover on the Favourites and Copy path buttons now fills the address bar's height

# Version 1.13.0

The Pocket now helps with other apps' Open and Save dialogs: jump to a Foldaria tab or find a folder without leaving the dialog.

## New feature(s)
- In other apps' Open and Save dialogs, the Pocket's notch offers your Foldaria tabs and a folder search
- In an Open dialog, the search also finds files and opens the one you pick
- Two new shortcuts in Settings: Ctrl+T shows your tabs, Ctrl+P searches folders in a dialog

# Version 1.12.1

A small fix for Foldaria closing after running for a long time.

## Bugfixes and Performance
- When a graphics driver reset closes Foldaria, it now saves your work first ([#9](https://github.com/Toemsel/Foldaria/issues/9))

# Version 1.12.0

This version refines the Pocket: a notch that stays out of your way, your own keep times and two new boards.

## New features
- The Pocket's notch hides until the pointer comes near (Settings: Auto-hide, on by default).
- Choose how long copied text, copied files and dropped items stay in the Pocket.
- New Pegboard and Honeycomb boards replace Concrete and Carbon fibre.
- The Pocket's settings fold away under its switch while the Pocket is off.
- A smaller notch that sits higher, with a lighter shadow, and a smaller Board picker.

## Bugfixes and Performance
- Clicks just below the Pocket's notch now reach the window underneath.
- Pocket settings that look unavailable while the Pocket is off no longer react to clicks.
- Store version: other programs can now open screenshots and pictures saved in the Pocket.

# Version 1.11.0

This version brings the Pocket: a small notch at the top of your screen that keeps what you copy or drop on it, ready
to drag out again. Folders handed to Foldaria can now open in a new window, and Undo covers new files and folders.

## New features
- The Pocket: a small bar at the top of the screen that keeps everything you copy or drag onto it
- Pin items in the Pocket to keep them; everything else expires on its own
- "Open folders in": folders opened from elsewhere can open as a tab or a new window
- Undo and Redo now include newly created files and folders
- About shows whether this is the Standalone or the Store version
- The standalone version warns to turn off "Replace Windows Explorer" before uninstalling

## Bugfixes and Performance
- Copying files off an Android phone no longer fails when file extensions are hidden

# Version 1.10.0

This version adds your Linux distributions to the sidebar and a new Search & Indexing page in Settings. Indexing is
also faster to catch up and steadier.

## New features
- New WSL section in the sidebar lists every installed Linux distribution, opened with one click
- Folders that Windows reports no changes for show a "No live updates" pill that reloads them
- Settings has a Search & Indexing page: every local and network drive with its status and switch
- After a start or a burst of changes, the index catches up quickly instead of rescanning a whole drive

## Bugfixes and Performance
- The Network icon is now clearly visible in both light and dark themes
- Typing % or ~ alone in the address bar now lists every match, not only ten
- Starting with a saved search index uses much less memory for a moment
- A network drive's first indexing now shows real progress instead of staying at 0 %

# Version 1.9.0

A sidebar that shows what you have, smoother photo browsing, and fixes for setups with several monitors.

## New features
- Sidebar sections appear when they have entries and hide when empty; choose per section
- A new "Network" entry in the sidebar's Locations shows your network places
- Add a network drive or network location straight from the sidebar's ⋯ menu
- Pictures opened in the Photos app step through their folder with the arrow keys

## Bugfixes and Performance
- Moving the window between monitors with different scaling no longer changes its size
- A window that spanned two monitors keeps its size at the next start
- "Start with Windows" explains how to turn it on when Windows switched it off
- The search popup shows folders with your chosen icon set
- Clearing the transfers list keeps the popup open
- Separator lines in light themes are no longer too dark
- The finished transfer button's tick sits centred in its circle

## Other
- Quick Look no longer shows previous/next buttons; the arrow keys still step through files
- Notifications sit a little further from the window's edge

# Version 1.8.0

Phones and cameras show up in Foldaria, deletes and moves can be undone, and the sidebar shows how far indexing is.

## New features
- A new Devices section shows phones and cameras; browse them, open files, copy them to your PC
- Undo and Redo (Ctrl+Z, Ctrl+Y) for deletes, copies, moves and renames
- The sidebar shows indexing progress for each drive and each section, with "Indexed" when done
- Typing a path in the address bar lists all of its subfolders
- The Transfers button is a pie that fills as files copy; the empty list explains it
- Messages now appear in the corner of the pane they are about
- New icon sets: Papercut, Accent, Accent Duo, Mono Line, Frosted and Gradient Line

## Bugfixes and Performance
- Properties for several selected items shows one sheet for all of them
- Send to and other programs' menu entries act on every selected file, not just one
- Delete works again while the search bar is open
- Network drives no longer show as offline while they can be browsed
- The tray icon spins while network drives are being indexed
- Menus no longer close by themselves shortly after Foldaria starts
- The Minimize button's icon is visible again
- An empty drive no longer keeps the indexer busy
- Folder previews in the Grid follow the chosen icon set
- Tab completion in the address bar puts the cursor at the end
- The address bar no longer suggests Windows' hidden variables after %
- Spacing and header text in the Transfers list are fixed
- Drive changes and indexing now react to Windows' notices, so Foldaria uses less CPU

# Version 1.7.1

This version fixes two bugs with how Foldaria's window opens and closes.

## Bugfixes and Performance
- A minimized window opened again with Win+E comes back at its full size
- Closing Foldaria with Alt+F4 or from the taskbar quits it when the tray icon is off

# Version 1.7.0

Folders in the Grid now show what is inside them, and Foldaria is much lighter on your PC while it sits idle.

## New feature
- In the Grid, a folder shows up to four of its pictures or files on its front

## Bugfixes and Performance
- Much less CPU, memory and disk use while Foldaria sits idle
- The search index updates gently in the background and skips temporary and cache folders
- A copy of many files shows one progress bar for the whole copy
- Cancelling a paused copy no longer stays stuck on "Cancelling…"
- A window moved to another monitor keeps its share of the screen instead of shrinking
- With OpenGL, the tab line no longer flickers and text is sharp again
- A dragged tab's picture has its full border and the same size for every pane

# Version 1.6.0

Deletes now show their progress like copies, and Foldaria tells you which program is holding a file. This version also fixes a number of bugs, from network copies to window buttons.

## New features
- Deletes appear as rows with a red progress bar, with Pause and Cancel
- When a file is in use, Foldaria names the program and offers Close or Kill

## Bugfixes and Performance
- Ctrl+V pastes text into the filter field
- Deleting a folder too large for the Recycle Bin now asks instead of silently doing nothing
- Deleting folders that contain folder links no longer stops with "Access is denied"
- Maximized windows with Mica show one set of window buttons, not two
- Cloud folders and other folders each keep their own default layout
- Text keeps its size after changing Windows' scale and then the renderer
- Properties of a program file open its own sheet again
- Copying within one network drive no longer freezes that drive
- "Show folders when ready" waits up to 10 seconds for the whole folder
- The Elastic selection follows a held arrow key row by row
- The Recycle Bin's tab is titled "Recycle Bin"

# Version 1.5.0

This version adds the Recycle Bin to Foldaria and gives the window the Windows 11 look, with rounded corners and Mica.

## New features
- Recycle Bin in the sidebar: browse it, restore items, or empty it
- Deleted items show their original location and the date they were deleted
- Windows 11 look: rounded corners, shadow, Windows' border colour and a Mica backdrop
- New "Row selection animation" setting: Instant, Glide or Elastic

## Bugfixes and Performance
- The filter's placeholder text now starts at the left, where typed text starts
- Tree view: Up and Down from the search field now move to the list
- The close button no longer shows a dark bar with the Kawaii icons
- Copying no longer fails when another program briefly holds the clipboard

## Other
- Window opacity is removed; Mica takes its place
- Split buttons now have two equal halves; option buttons in Settings share one width

# Version 1.4.2

A small update that brings back missing network drives and tidies the Grid view.

## Bugfixes and Performance
- Mapped network drives that are not connected yet show in the sidebar again, without using up drive letters
- In Grid view, thumbnails no longer cover the bottom edge of the address bar at large paddings

# Version 1.4.1

A small update that fixes how windows are drawn on PCs with several monitors.

## Bugfixes and Performance
- Parts of a window no longer show what lies behind it on several monitors

# Version 1.4.0

Folders can now be shown as a list, a tree, tiles or a grid of thumbnails, and each folder remembers its view.
This version also brings more icon sets, see-through windows, and many fixes.

## New feature(s)
- Four views: List, Tree, Tiles and Grid in eight sizes; switch with Ctrl+wheel or Ctrl+Shift+1…4
- Every folder remembers its view, also after a restart
- Tree view: unfold folders in place; filter and sub-folder search work there too
- Grid view: folders show their newest pictures, texts and PDFs peeking out
- Six more icon sets, chosen from a drop-down with a live preview
- Window opacity: make every Foldaria window see-through
- "Ask before deleting": confirm every delete, and see which items skip the Recycle Bin

## Bugfixes and Performance
- The search popup looks right at display scaling above 100 %
- The window always opens on a visible screen, also after unplugging a monitor
- Arrow keys work right after Win+E brings Foldaria to the front
- Umlauts and other accented letters in zip file names show correctly
- Reordering sidebar items by drag works reliably
- The sidebar finds the open folder even among thousands of subfolders; "more…" lists the next ones
- Sub-folder search shows its results sorted once done, without jumping
- Less processor use while Foldaria sits idle
- Fixed several crashes found while testing this version ([#2](https://github.com/Toemsel/Foldaria/issues/2), [#3](https://github.com/Toemsel/Foldaria/issues/3), [#4](https://github.com/Toemsel/Foldaria/issues/4), [#5](https://github.com/Toemsel/Foldaria/issues/5))

# Version 1.3.0

A more colourful and polished release: a new theme picker, friendlier empty folders and one-click archive extraction.

## New feature(s)
- Pick themes from a grouped list with live preview, now with ten new themes
- Extract archives with one click from the pill above the file list
- Open the extracted folder from the finished message, here or in a new tab
- Empty folders and searches without results now show a friendly picture
- Hidden tabs have a clearer button

## Bugfixes and Performance
- Esc closes Settings again after using sliders, drop-downs or shortcut fields
- An unreachable network share no longer freezes the window
- The last item picked in global search comes first in every tab
- Renaming a file no longer selects the whole name by mistake
- Removed a "…" button from global search results that did nothing

## Other
- Slate and Steel themes replace Lemon and Olive

# Version 1.2.0

This version lets you open archives like folders and makes working with tabs easier.
Messages now appear as small notices in the corner, and the Microsoft Store version can replace Windows Explorer.

## New feature(s)
- Open zip, 7z, rar, tar, cab, iso, jar and more like folders, and extract them
- Shortcuts now open their target in the same tab
- Tabs keep a fixed width; tabs that don't fit wait in a searchable list
- Ctrl+Shift+T reopens the tab you closed last, right where it was
- Messages appear as notices in the corner that close by themselves, up to three at once
- Foldaria tells you when Windows' ransomware protection blocks a change, and how to allow it
- The Microsoft Store version can now replace Windows Explorer while Foldaria is running

## Bugfixes and Performance
- Replacing several files at once no longer leaves one "still in use"
- Files without an "open" action, such as ISO images, now run their default action
- A failed delete now says "could not be deleted" and gives a reason
- "Path not found" in the address bar is now translated

# Version 1.1.0

This version adds Quick Look previews, address bar suggestions and live folder updates. It also fixes several crashes and global search problems.

## New feature(s)
- Quick Look: press F3 to preview images, PDFs, Office documents, HTML, Markdown, SVG and text
- The address bar suggests folders and places as you type, including ones you visited before
- Folders update on their own when other programs add, change or remove files
- The active tab now flows smoothly into the toolbar
- Selected files can be dragged from anywhere in their row
- Recycled files now appear last in every search

## Bugfixes and Performance
- Global search no longer beeps while you type
- Global search now opens on the first double Ctrl after a cold start
- Quitting from the tray icon no longer crashes ([#1](https://github.com/Toemsel/Foldaria/issues/1))
- Dragging a tab out of the window no longer leaves it floating
- Network servers and shares that refuse access now ask for credentials
- Opening a folder and going back keeps your place in the list
- Context menus no longer close by themselves while a sub-menu is open
- Quick Look no longer shows stale or blank areas and no longer freezes with Office documents
- Esc closes the Settings pop-up again after changing an option
- Long paths in address bar suggestions no longer push the place tag out of view
- Inline copy progress bar no longer flickers at its right edge
- "Use as default for all folders" now applies to every folder

## Other
- Windows' security hardening: Git status column removed, safer archives, bounded stored files
- Settings now lists the licences of third-party components

# Version 1.0.0

The first public release of Foldaria: a fast, modern file manager for Windows with tabs, split panes and a system-wide search popup.

## New features
- Browse folders in tabs, split panes side by side, and drag tabs between windows.
- Sidebar with favourites, recent places, drives, network locations and cloud folders.
- Type to filter any folder instantly, including sub-folders, with fuzzy matching.
- Press Ctrl twice anywhere to search apps, files, folders and Windows settings.
- Navigation bar with breadcrumbs, address editing, suggestions and bookmarks.
- Copy, move, rename and delete with in-app progress; deletions go to the Recycle Bin.
- One context menu everywhere, with pins, search and other programs' entries.
- Columns per folder, sorting, and multi-select with check boxes.
- Free space on drives, sync status for cloud files, and network drive mapping.
- Open zip, 7z, rar and tar archives like folders.
- 15 themes, the Windows accent colour, rebindable shortcuts and icon sets.
- Available in 14 languages, following your Windows language.
- Optionally start with Windows and replace Windows Explorer, with a crash safeguard.
- Send crash reports to GitHub with one click, with personal data removed.
