---
title: "urlFido Guide"
author: "Jamal Mazrui"
---

# urlFido Guide

This is the full guide. For a quick start, see ReadMe.

Copyright (c) 2026 Jamal Mazrui
MIT License — <https://github.com/JamalMazrui/urlFido>

## Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Updating](#updating)
- [Quick Start](#quick-start)
- [The Parameter Dialog](#the-parameter-dialog)
- [Dialog Editing Keys](#dialog-editing-keys)
- [Source Lists](#source-lists)
- [Command-Line Options](#command-line-options)
- [When urlFido Has Finished](#when-urlfido-has-finished)
- [What Counts as a File on the Page](#what-counts-as-a-file-on-the-page)
- [Downloading Like a Browser](#downloading-like-a-browser)
- [Being a Good Citizen](#being-a-good-citizen)
- [Test Fetch](#test-fetch)
- [Output Folders](#output-folders)
- [Extensions and Wildcards](#extensions-and-wildcards)
- [How Downloading Works](#how-downloading-works)
- [Authenticated Pages and the Main Profile](#authenticated-pages-and-the-main-profile)
- [File Names](#file-names)
- [Configuration and Logging](#configuration-and-logging)
- [Results Summary](#results-summary)
- [Hotkey Summary](#hotkey-summary)
- [Saved Settings](#saved-settings)
- [Requirements](#requirements)
- [Uninstalling](#uninstalling)
- [A Note on Spelling](#a-note-on-spelling)
- [For Developers](#for-developers)

## Introduction

urlFido downloads files of the types you choose — PDF by default — from web pages. You give it one or more source pages and a list of extensions; for each page, urlFido finds every linked file whose extension matches and saves it into your output directory.

Unlike a plain HTTP downloader, urlFido drives your installed Microsoft Edge browser to open each page, so the page behaves exactly as it would for a person sitting at the browser: scripts run, cookies apply, and links that only appear after the page finishes loading are still found. This substantially improves the odds that a file is actually reachable, especially on sites that require sign-in or that build their link lists with JavaScript.

urlFido runs in two modes from a single executable:

- **GUI mode** presents an accessible dialog with labeled fields and checkboxes. This is what the desktop shortcut and Start Menu entry launch.
- **CLI mode** takes command-line options, so a workflow you prototype in the dialog translates directly into a batch file or script.

## Installation

Download `urlFido_setup.exe` from the [urlFido releases page](https://github.com/JamalMazrui/urlFido/releases) and run it. It needs administrator rights, because it installs for everyone on the computer. The installer:

- Asks for the installation folder the first time (default: `C:\Program Files\urlFido`). An update goes to the same folder without asking.
- Adds a Start Menu group with urlFido, this guide, and an uninstaller.
- Adds a desktop shortcut with the hotkey **Alt+Control+U**, which opens the parameter dialog from anywhere in Windows.
- Requires 64-bit Windows 10 or later.

The last page offers two checkboxes. **Launch urlFido now** is marked; **Open the user guide** is not. When you press Finish, a short results box says what was installed and where the logs are. urlFido starts after you close that box, so the box is never hidden behind it.

The program itself is in the `exec` folder of the installation, and this guide and the other documents are in the `help` folder. `ReadMe.htm` and `License.htm` are at the top, beside `urlFido.cmd`, which runs the program from a command prompt in that folder.

urlFido needs the .NET Framework 4.8, which ships with Windows 10 version 1903 and later and with Windows 11, so no separate runtime install is normally required. It also needs Microsoft Edge, which is built into current Windows.

If you also use urlCheck: its desktop hotkey is now **Alt+Control+Shift+U**, so the two shortcuts no longer share a key.

To take every default without answering any questions, run setup from a command prompt with `/default`: urlFido_setup.exe /default. Setup starts itself again with no questions, shows only its progress and a Results box, then starts urlFido. The switch may be spelled default, defaults or d, with a slash, a hyphen or nothing before it, in any case. Add `/verysilent` to see no screens at all, or `/nolaunch` to install without starting urlFido.

## Updating

In the dialog, press **F11**. urlFido asks GitHub whether a newer version exists. If one does, Yes is the default: press Enter and the new setup program is downloaded and started. If you already have the newest version, No is the default. If the check fails (for example, with no internet connection), a message says so. The Help box (F1) ends with the same version check.

## Quick Start

To see urlFido work on a real page, try the Information Technology Industry Council's VPAT page. ITI publishes the Voluntary Product Accessibility Template — the template that becomes an Accessibility Conformance Report — in several editions, each a separate Word document, alongside a PDF on reporting conformance. It is a stable, widely referenced technical resource, which makes it a good first target:

```
urlFido -o "C:\Downloads\VPAT" https://www.itic.org/policy/accessibility/vpat
```

With the default extensions (`docx pdf zip`) that fetches the VPAT editions and the accompanying PDF in one pass. To take only the Word templates:

```
urlFido -e docx -o "C:\Downloads\VPAT" https://www.itic.org/policy/accessibility/vpat
```

Or, using a wildcard, only the edition covering the Web Content Accessibility Guidelines — matching on the file name the server supplies:

```
urlFido -e "*WCAG*.docx" -o "C:\Downloads\VPAT" https://www.itic.org/policy/accessibility/vpat
```

To do the same through the dialog, press **Alt+Control+U**, paste the address into Source paths, set the output directory, and press Enter.

A note on what you will see: the download links on that page end in long identifiers rather than readable names. urlFido asks the browser for the name the server recommends, so the files usually land with meaningful names — but where a server declines to supply one, you will get the identifier with the right extension. That is the same behavior described under [File Names](#file-names).

### Other pages worth trying

**The Unicode Standard.** Each version of the standard is published as a set of chapter PDFs plus a single combined volume — a genuine document collection, and a good demonstration of fetching many files at once:

```
urlFido -e pdf -o "C:\Downloads\Unicode" https://www.unicode.org/versions/Unicode15.0.0/
```

**A page you already have.** Point urlFido at any local page you have saved, and it will fetch the files that page links to:

```
urlFido -e pdf -o "C:\Downloads" "C:\Saved\research page.htm"
```

**Only what you want.** Take the newsletters and nothing else, then open the folder when finished:

```
urlFido -e "*newsletter*.pdf" -o "C:\Downloads" --view-output-directory https://example.com/archive
```

**Behind a sign-in.** Pause so you can authenticate, then download:

```
urlFido -a -o "C:\Downloads" https://example.com/members/documents
```

### If a page yields nothing

Some pages carry no direct file links at all. A government or news home page, for instance, is mostly navigation — its documents live a level or two deeper, on the section or publication pages. urlFido reads the page you give it and does not follow links to other pages, so aim it at the page that actually lists the documents rather than at the site's front door.

urlFido tells you what it found: how many links were on the page, how many matched, and how many carried no file extension in their address. If that last number is large and the match count is zero, try `-p` — the files may be behind addresses that reveal nothing until the server is asked.

## The Parameter Dialog

The dialog is arranged in bands — a band being a horizontal run of related controls. Each of the first three bands holds a label, its edit box, and, where one applies, the button that fills it in:

```
Source paths:       [__________________]  [ Browse local source ]
File extensions:   [__________________]  [ Test fetch...    ]
Output directory:  [__________________]  [ Choose output directory ]
```

Tab therefore moves from a field straight to the way of changing it, rather than past everything else to a button row at the bottom.

When the dialog is ready for input, urlFido gives a single short woof — Fido announcing he is ready to fetch. At about a fifth of a second it is over before it can become tiresome, it identifies the program faster than a spoken "ready" would, and it stays out of the way of whatever your screen reader is saying about the focused field. The sound is generated audio, original to urlFido and covered by the same licence, embedded in the program itself. If your machine has no sound, nothing is lost: the dialog simply opens.

**Prefer a different sound?** The build embeds whatever `urlFido.wav` sits beside the sources. Replace that file with any recording you like — a real bark, a chime, anything — rebuild, and it becomes the audio icon. Nothing in the program depends on the supplied one.

Every field and check box has an access key, shown in parentheses below, so you can jump straight to any of them. Each one matches its command-line switch, so `-e` and Alt+E reach the same setting.

**OK and Cancel deliberately have no access key.** Cancel is Escape. OK is Enter — or **Control+Enter**, which submits from any control, including those that consume a plain Enter themselves. That leaves the letters free for the fields.

The dialog is reached by launching urlFido with no arguments from a GUI shell (double-click, Start Menu, or the Alt+Control+U desktop hotkey), or explicitly with `-g`. It is built from the shared Layout-by-Code (Lbc) classes, so it behaves exactly like the dialogs in DbDo, EdSharp, and FileDir — see [Dialog Editing Keys](#dialog-editing-keys).

It is the one dialog every Homer launch app shows, in rows called bands that read left to right. The controls, in tab order:

1. **Source paths** (Alt+S) — one or more urls or domains, local web pages or folders of them, or url-list text files. A domain such as acb.org is tried as https://, then https://www., then http://. Separate several with semicolons, or put one to a line. Type each as it is: a path with spaces needs no quotes, though quotes still work. An older list separated by spaces still works when every word is a source on its own. Start a line with @ to name a text file that lists sources, one to a line. See [Source Lists](#source-lists). When empty, the field offers `acb.org; afb.org; nfb.org; wbu.ngo` — the American Council of the Blind, the American Foundation for the Blind, the National Federation of the Blind, and the World Blind Union — so there is something real to run against straight away.
2. **Browse local source** (Alt+B) — opens a file picker for a local HTML page or url-list file, starting where Source paths points, or else in Documents.
3. **File extensions** (Alt+E) — what to download, separated by commas or spaces. See [Extensions and Wildcards](#extensions-and-wildcards). The default is `docx pdf zip`.
4. **Test fetch** (Alt+T) — reports what would be downloaded, without downloading anything, and leaves the dialog open.
5. **Authenticate credentials** (Alt+A) — pause at the first page of each site so you can sign in. See [Authenticated Pages](#authenticated-pages-and-the-main-profile).
6. **Invisible browser** (Alt+I) — run Edge with no visible window. Ignored when Authenticate credentials is on, since you need to see the window to sign in.
7. **Main profile** (Alt+M) — use your real Edge profile so existing logins apply. Requires Edge to be closed.
8. **Output directory** (Alt+O) — where downloaded files are saved. Leave it empty for the current directory. If you type a folder that does not exist and press OK, urlFido offers to create it.
9. **Choose output directory** (Alt+C) — opens a folder picker.
10. **Force replacements** (Alt+F) — do the work again for a source whose result is already there, replacing the old result once the new one is complete. Unchecked, that source is skipped, its result kept, and the Results box says how many.
11. **Use configuration** (Alt+U) — load settings at startup and save them when you press OK.
12. **View output directory** (Alt+V) — open the output directory in File Explorer after you close the Results box.
13. **Default settings** (Alt+D) — reset every field and erase the saved configuration.
14. **Help** (Alt+H or F1) — describes every field with its tip, the dialog keys and where the logs are kept, and ends with the version check described under [Updating](#updating).
15. **OK** and **Cancel**, alone at the bottom right — Control+Enter is OK and Escape is Cancel, from any control. **F11** runs the version check from any control, too.

Every field carries a tip describing it. **Shift+F1**, What This Does, says what the control with focus does, and **Control+Slash**, Where Am I, says where you are, what has focus and its keys; both work in every dialog and message, and pressed twice, each shows what it said in a window.

Every run ends with the urlFido Results box. Its only button is OK, so Enter, Space or Escape closes it; then the output directory opens if View output directory is marked, and urlFido closes. A long report shows its first 15 lines and names a file with the rest.

The two picker buttons fill their box in place, with everything else you typed kept.

While a run is in progress, urlFido shows a small status window. Its status line reports each step — launching Edge, opening the page, matching links, and then each file as it downloads, with a running count and percentage. The line is exposed as a status bar, so a screen reader announces it as it changes and the JAWS read-status-bar command, Insert+PageDown, reads it on demand. **Cancel** stops after the current file.

As in 2htm and extCheck, the count reflects work already finished rather than the item just started, so you never see 100% while the last file is still arriving.

When the run finishes in GUI mode, a message box shows the structured results summary, and a short spoken line gives the outcome without your having to read the whole box.

### Dialog Editing Keys

Because the dialog is built from Lbc primitives, every text field offers the shared editing and review conveniences:

- Control+Enter — OK, from any control in the dialog
- Control+C — Copy the selection, or the current line when nothing is selected
- Alt+C — Copy Append: add the selection or line to the clipboard
- Control+X — Cut the selection, or the current line
- Alt+X — Cut Append
- Control+D — Delete the current line
- Control+A — Select All
- Control+Shift+A — Unselect All
- F8 / Shift+F8 — Start / Complete Selection
- Control+F8 — Copy All
- Alt+F8 — Read All
- Alt+Y — Say Yield: line and character counts
- Alt+Apostrophe — Say Clipboard
- Shift+F1 — What This Does: say what the control with focus does
- Control+Slash — Where Am I: say where you are, what has focus and its keys

## Command-Line Options

Sources are **positional and repeating**: list as many as you like, with no switch in front of them. Each may be a url, a local web page, or a **text file listing one url per line**, and the forms can be mixed freely. In a list file, blank lines are ignored and a line starting with `#` or `;` is a comment, so entries can be annotated or commented out rather than deleted. Any existing file that is not itself a web page is read as a list, so `.txt`, `.lst`, `.urls`, or no extension at all all behave the same:

```
urlFido -e pdf -o "C:\Downloads" afb.org nfb.org "C:\lists\more.txt"
```

Everything else is a named option. Each one's short form is the same letter as its access key in the dialog, so `-e` and Alt+E reach the same setting, `-o` and Alt+O the same, and so on.

```
urlFido [options] <url, local html file, or url-list text file> [...]
```

- `-e, --file-extensions <list>` — what to download, comma- or space-separated. Bare extensions and cmd.exe wildcard patterns both work: `pdf`, `.pdf`, `*.pdf`, `*newsletter*.pdf`. Case-insensitive. Default: `docx pdf zip`. (`--extensions` is still accepted, as version 1.0.0 used that name.)
- `-o, --output-directory <dir>` — output directory. Default: the current directory.
- `-g, --gui-mode` — show the parameter dialog.
- `-f, --force-replacements` — Do the work again for a source whose result is already there, replacing the old result; without it, that source is skipped and its result kept.
- `-i, --invisible-browser` — run Edge headless (no visible window).
- `-a, --authenticate-credentials` — pause at the first url of each site to sign in. Overrides `-i`.
- `-m, --main-profile` — use your real Edge profile. Requires Edge closed.
- `-u, --use-configuration` — Load the saved settings at startup, and in the dialog save them when you press OK. See [Saved Settings](#saved-settings).
- `-v, --view-output-directory` — Open the output directory in File Explorer when the run is done.
- `-d, --default-settings` — Forget the saved settings and stop.
- `-h, --help` — Show these switches and stop. `--version` shows the version.

Switches may be written with /, - or --, in any case; each long switch is a label in the dialog, and each letter is that control's Alt letter. The older names, such as `--force`, `--invisible` and `--output-dir`, still work.

Command-line values take precedence over saved configuration for any option you specify explicitly.

## Source Lists

A source can be any of three things, and they can be mixed freely in one run:

- **A url**, with or without a scheme. `example.com/docs` and `https://example.com/docs` mean the same thing.
- **A local web page** — an `.htm`, `.html`, or `.xhtml` file on disk. urlFido opens it and downloads the files it links to, so a page you saved earlier can be harvested later.
- **A text file listing one url per line.** This is the form worth knowing about for repeated work: keep the pages you regularly harvest from in a text file, and hand urlFido the file instead of retyping the addresses.

A list file looks like this:

```
# Accessibility templates and standards
https://www.itic.org/policy/accessibility/vpat
https://www.unicode.org/versions/Unicode15.0.0/

; This one is on hold for now
; https://example.com/archive
example.org/reports
```

Blank lines are ignored. A line starting with `#` or `;` is a comment, so a list can be annotated and entries can be commented out rather than deleted. Each line is interpreted exactly as if you had typed it, so bare domains work, and a line naming a local `.htm` file is accepted too.

Any existing file that is not a web page is read as a list, so `.txt`, `.lst`, `.urls`, or no extension at all all behave the same — there is no required extension to remember. urlFido reports how many urls it read, and names any line it could not use.

## When urlFido Has Finished

urlFido closes the browser it opened. Edge is asked to close gracefully first, so it writes out its profile and shuts its windows properly; if anything survives, the whole process tree is terminated, since Edge spawns renderer and helper processes that outlive the one urlFido started. The temporary profile directory is then deleted. Nothing should be left on screen once the results appear.

The exception is **Main profile** (`-m`): that browser is yours, with your tabs and your session, so urlFido leaves it running and says so in the summary rather than leaving you to wonder.

## Downloading Like a Browser

A file is often served only to a request that looks like it came from the page linking it. urlFido therefore presents each download the way Edge would have, had you clicked the link yourself:

- the **cookies** the browser holds for that site, read live from the running session, so anything behind a login works once you have signed in
- the browser's own **User-Agent**
- a **Referer** naming the page the file was found on
- **Origin** and **Sec-Fetch-Site** when the file lives on a different host, as a browser sends for a cross-site request
- the **Sec-Fetch-Dest**, **Sec-Fetch-Mode**, **Sec-Fetch-User** and **Accept** headers every modern browser sends, since a request missing them looks like a scraper and is answered with a 403 or a login page rather than the file

The same Referer is sent when urlFido asks a server about an address, so a gated site answers the question and the download consistently.

## Being a Good Citizen

urlFido paces itself. At most four requests are in flight at once, each worker pauses a quarter second between requests, and there is a short gap between downloads. A site therefore sees a steady trickle rather than a burst, which keeps urlFido from being throttled or blocked. The intent is that pointing it at a site should never look like an attack.

## Test Fetch

**Test fetch** (Alt+T) does everything a real run does — loads each page, examines it, works out what matches — but writes nothing. No file is downloaded and no folder is created. The report says what *would* happen:

```
SIMULATION -- nothing was downloaded and no folder was created.

Would download 3 files:
  VPAT2.5Rev-508.docx
  VPAT2.5Rev-WCAG.docx
  VPAT2.5Rev-INT.docx

Addresses (3):
https://www.itic.org/.../VPAT2.5Rev-508.docx
https://www.itic.org/.../VPAT2.5Rev-WCAG.docx
https://www.itic.org/.../VPAT2.5Rev-INT.docx
```

The addresses come last, and deliberately so: press Control+C on the message box and the whole report is on the clipboard, with a clean block of addresses at the end that can be pasted straight into a url list file.

The dialog stays open afterwards, so you can adjust the extensions and try again without starting over.

## Output Folders

The output directory is a **parent**. Within it, each source gets its own folder named after the page title, so a run covering several sources produces output you can tell apart without opening anything:

```
Documents\
  Home | American Foundation for the Blind\
    AFB_Barriers_To_Digital_Inclusion_2_ACCESSIBLE_FINAL.pdf
  VPAT - Information Technology Industry Council\
    VPAT2.5Rev-508.docx
    VPAT2.5Rev-WCAG.docx
```

The folder name keeps the title's own capitalization and spacing, because it is meant to be read in File Explorer. Only the characters Windows forbids are removed, and reserved device names are defanged. The title is not shortened to some arbitrary length: it is trimmed only when the file system would otherwise refuse the name, and the log says so when that happens.

**A folder is created only when there is something to put in it.** A page that yields no matching files leaves nothing behind, so browsing the output shows only the pages that actually produced downloads.

**A page is known by its address, not its title.** Each folder holds `urlFido-source.txt`, naming the address it was fetched from. A second page with the same title gets its own folder, "Title (2)", and a page whose title has changed keeps the folder it already has.

**Each download is checked, and has a receipt.** A file's first bytes must fit its kind: a web page saved under a .pdf or .docx name -- usually a sign-in or error page -- is removed and reported as failed, as is a PDF with no end, which was cut off. A file the server sent cut short is not kept either. Every download, kept or removed, adds a line to `urlFido-downloads.txt` in its folder: when it came, the file, its size, its SHA-256 fingerprint, the address it came from and the result. So you can see where each file came from, and tell later whether it has changed.

If a page already has a folder, urlFido **skips that source** and leaves the earlier download untouched. The skip happens as soon as the page is known, so nothing is examined or fetched for nothing.

**Force replacements** (`-f`) downloads the page again, without losing the earlier files along the way. The old folder is moved aside to a recovery folder named for it and the date, such as `Title.recovery-20261014-090000`. It is removed only when the new run finishes with no failed download and is not cancelled. If the run is only partly done, the earlier files are kept there, and urlFido says where.

## What Counts as a File on the Page

Ask for `pdf` and you mean the documents. Ask for `jpg png` and you mean the pictures. Ask for `js css` and you mean the code and styling. urlFido treats all of these the same way, because the distinction between them is a matter of how the page happens to be written, not something anyone should have to think about.

So it does not just read the links. It collects every url the page names, in every way a page can name one:

- links and image maps
- images, including `srcset` candidate lists and the `data-src` attributes that lazy-loading libraries use in place of the real ones
- scripts, stylesheets, icons, and preloaded resources
- video, audio, posters, captions, and their `source` elements
- frames, embeds, and objects
- background images, whether set inline or applied by a class
- urls inside same-origin stylesheet rules, which is where fonts and sprite sheets live
- social-media metadata tags that carry an image or video address

Everything is resolved to an absolute address, duplicates are dropped, and anything that cannot be a file — `javascript:`, `mailto:`, `data:`, page anchors — is discarded before matching.

## Extensions and Wildcards

The File extensions field accepts a list separated by commas or spaces. Each entry is a **cmd.exe-style wildcard pattern**, and the short forms you are used to are simply shorthand that escalates to a full pattern:

```
pdf     is short for   .pdf     which is short for   *.pdf
```

So the familiar `pdf, docx` still works and means exactly what it always meant. Because the entry is a pattern, you can also be more specific:

```
*newsletter*.pdf     only PDFs whose name contains "newsletter"
2026*.pdf            only PDFs whose name starts with 2026
report?.xlsx         report1.xlsx, reportA.xlsx -- one character for the ?
*.pdf, *minutes*.doc combine as many patterns as you like
```

Only the two command-prompt wildcards are supported: `*` matches any run of characters and `?` matches exactly one. Unix glob syntax such as character classes or brace expansion is deliberately not supported, to keep the field predictable.

**Matching ignores case**, so `*Newsletter*.PDF` and `*newsletter*.pdf` behave identically.

### How urlFido knows what a link is

Most links announce themselves: the address ends in a file name, and that name is all urlFido needs. Matching those costs nothing.

Some links say nothing. `example.com/download?id=42` carries no extension, and only the server knows a PDF is on the way. Working that out is the point of the program, so urlFido always does it — there is no setting to turn it on.

It is made quick rather than optional. Links that could not yield a file are ruled out by inspection first: non-web addresses, bare site addresses, paths ending in a slash, and anything ending in a page extension. Links differing only by the `#` part are one address. What remains is asked about in parallel rather than one at a time, and each question is a headers-only request, so a server replying "this is a web page" settles the matter without sending the page. Answers are remembered, so an address linked five times is asked about once.

The status line reports progress while this happens, with a count and percentage, so a slow site never leaves you wondering whether anything is happening.

Patterns are matched against the file name, not the raw url. urlFido works that name out the same way FileDir's Web Download command does: it uses the last part of the url when that is a real file name, and otherwise asks the server, so links like `example.com/download?id=42` still get a proper name and extension and can still be matched.

## How Downloading Works

For each source, urlFido launches Edge with a fresh temporary profile, and takes some care to make that profile inert: extensions, component updates, background networking, sign-in, and sync are all switched off. Edge would otherwise sign a new profile into your Windows account and begin syncing it, which is reasonable for a browser you are adopting and quite wrong for a throwaway profile that exists to fetch a file.

Only the page being scanned is opened. Files are retrieved with a direct request that replays the browser's own cookies and identity, so nothing is downloaded that the browser could not have downloaded — but no extra tab appears for each file. When a direct request will not do, urlFido falls back to asking the browser itself. (With **Main profile** that suppression is lifted, since the point of that option is to reproduce your real browsing environment.) It opens the page in Edge, waits for it to finish loading and for network activity to settle, and then reads every link on the page (anchors, image-map areas, and embedded frames or objects). It keeps the links whose file extension matches your list — comparing only the file-name part of the url, ignoring any query string or fragment — and downloads each one.

Downloads are handled by the browser itself wherever possible, so any cookies or session established while loading the page apply to the download too. PDFs are downloaded to disk rather than opened in Edge's built-in viewer. If a particular link cannot be downloaded through the browser, urlFido falls back to a direct download that replays the browser's cookies and identity, so authenticated files still come through.

If a source url is itself a matching file (for example, you pass a direct link to a PDF), urlFido downloads it directly.

## Authenticated Pages and the Main Profile

Some pages only reveal their files after you sign in, accept a cookie banner, or dismiss a prompt. Two options help:

- **Authenticate** (`-a`): the first time urlFido visits a given site in a run, it pauses after the page loads and shows a prompt. Switch to the visible Edge window (Alt+Tab), do whatever the site needs — sign in, accept cookies, complete two-factor — and then return to urlFido and confirm. urlFido then continues, and reuses that session for other pages on the same site during the same run. To give sign-in the best chance of success on sites that resist automation, urlFido briefly detaches its automation channel from Edge while you authenticate and reattaches afterward.
- **Main profile** (`-m`): instead of a fresh, empty browser session, urlFido uses your real Edge profile, so sites where you are already signed in stay signed in. Because Windows will not let two Edge processes share one profile, **all Edge windows must be closed first** — check the system tray too. urlFido checks at startup and stops with a clear message if Edge is running.

A note on Main profile: recent versions of Edge may refuse to expose their automation channel when running against the default profile for security reasons. If that happens, urlFido detects it and suggests using Authenticate instead, which signs you in within a clean temporary profile.

## File Names

urlFido names each downloaded file using the shared web-download helper that FileDir's Web Download command uses. The name comes from the last part of the url when that is a proper file name. When the url does not end in a usable file name — as with `example.com/download?id=42` — urlFido asks the server, taking the name from the Content-Disposition header or deriving the extension from the MIME type, and falls back to a sanitized name built from the url itself. Ordinary links that already end in a file name cost no extra network request.

If a file of the same name is already in the output directory, urlFido reports it as skipped and leaves it alone. Mark **Force replacements** to replace it instead.

## Configuration and Logging

With **Use configuration** (`-u`), urlFido reads its settings at startup from, and saves them on OK to:

```
%LOCALAPPDATA%\urlFido\configs\urlFido.inix
```

The `.inix` format is the shared superset of the classic `.ini` file used across these tools: it round-trips in order and preserves any comments or extra sections you add by hand, so the file stays safe to edit yourself. urlFido uses the plain section-and-key subset, under a single `[Settings]` section, with `y`/`n` for the checkboxes. **Default settings** deletes the file.

Settings saved by versions before 1.2.0, directly in `%LOCALAPPDATA%\urlFido\urlFido.inix`, are read when there is no file in `configs` yet. The first save copies them there, comments and all, and removes the old file.

urlFido always keeps a log of each session, whatever the options:

```
%LOCALAPPDATA%\urlFido\logs\urlFido-yyyyMMdd-HHmmss.log
```

Each run gets its own file, named for the moment it started, so sorting the folder by name also sorts it by time. The 30 newest are kept. The log starts with the version, where the program ran from, the Windows version, the working folder, the command line, which screen reader is running and every setting. It then records each step of the run, and any error with its full details.

Logging is automatic: there is no checkbox or switch for it, and Help names the folder. The log is deliberately detailed, because the interesting failures happen inside a browser you may not be watching. It records the resolved parameters and environment; the exact Edge command line, profile directory, and how long the automation channel took to come up; every link harvested, with the file name it was matched against and whether it matched; each download attempt, which method served it, the HTTP status and content type when the fallback is used, the byte count and elapsed time; and every status line shown in the progress window.

If something goes wrong, zip the `logs` folder and send it.

## Results Summary

At the end of a run urlFido prints a structured summary, following the same convention as 2htm and extCheck. It has up to three sections — **Downloaded**, **Failed to download**, and **Skipped** — and each appears only when its count is not zero, using "file" for one and "files" for more. Failures read as `name: reason`. A closing line names the output directory.

In GUI mode the summary is what the final message box shows, and the file names are listed under each heading. In command-line mode the names have already scrolled past during the run, so the headings appear without repeating the lists.

A file is reported as **Skipped** when a file of the same name is already in the output directory; mark **Force replacements** to replace it instead.

## Hotkey Summary

- Alt+Control+U — open the urlFido parameter dialog from anywhere (the desktop shortcut)
- Enter — OK (run)
- Control+Enter — OK, from any control
- Escape — Cancel
- Alt+B — Browse local source
- Alt+C — Choose output directory
- Alt+D — Default settings
- Alt+H or F1 — Help, which ends with the version check
- F11 — Elevate Version: download and install the latest urlFido
- Shift+F1 — What This Does: say what the control with focus does
- Control+Slash — Where Am I: say where you are, what has focus and its keys

Every key is listed in Hotkeys, in this folder, sorted three ways. The text-field editing keys are also listed under [Dialog Editing Keys](#dialog-editing-keys).

## Saved Settings

urlFido can remember the dialog's contents between runs, in `urlFido.inix` under `%LOCALAPPDATA%\urlFido\configs`. Mark **Use configuration** and press Enter; the next time the dialog opens, it comes back the way you left it.

The behavior differs between the two modes, deliberately:

- **In the dialog**, an existing settings file is loaded automatically. You do not need to pass anything on the command line — marking the box once is enough, and it stays that way.
- **On the command line**, `-u` is required. A script picks up no state it did not ask for, so a command means the same thing wherever it runs.

Clearing the checkbox deletes the stored settings. That matters because of the automatic loading above: if the file were left behind, the next run in the dialog would find it and load it again, and the setting could never be switched off.

Anything given on the command line wins over a saved value, so `urlFido -e zip` fetches zip files this once without disturbing what you saved.

Without this option urlFido saves no settings. Its session logs are kept either way.

## Requirements

- 64-bit Windows 10 (version 1903 or later) or Windows 11.
- .NET Framework 4.8 (included with the above).
- Microsoft Edge (included with current Windows).

urlFido.exe is self-contained: there are no accompanying DLLs to install or keep track of.

NVDA support deserves a note. urlFido speaks to NVDA through `nvdaControllerClient.dll`, a native library that NVDA does not include in its end-user installation, so it cannot be borrowed from your NVDA folder. It is embedded inside `urlFido.exe` instead. The first time you run urlFido **while NVDA is running**, that library is written once to `%LOCALAPPDATA%\urlFido` and loaded from there; afterwards the existing copy is reused. If you use JAWS, Narrator, or SAPI, the file is never written at all. Should anything about that process fail, urlFido carries on and simply uses another speech path.

## Uninstalling

Use Installed apps in Windows Settings, or the Uninstall shortcut in the urlFido Start Menu group. The uninstaller removes the program, its logs, and the NVDA library it may have written. Your saved settings, `configs\urlFido.inix`, are left in place; delete them by hand if you want urlFido gone completely.

## A Note on Spelling

Throughout urlFido — the dialog, the messages, the command-line help, and this guide — **url** is written in lower case, as an ordinary English word rather than an acronym. It is treated the way radar, laser, and lidar are treated: terms that began as initialisms and have since been absorbed into the language. Most people who use urls every day could not say what the three letters stand for, and have no need to.

The upper-case form appears only where an outside convention requires it: an Inno Setup directive such as `AppPublisherURL`, or a Camel Type identifier such as `sUrl` in the source. Please leave the lower-case spelling as it stands; it is deliberate, not an oversight.

## For Developers

How urlFido is built, released and structured is in Developer, in this folder.
