---
title: "urlFido History"
author: "Jamal Mazrui"
---

# urlFido History

## 8 December 2026, late morning -- Sources typed as they are

- **Source paths reads the same way in every Homer launch app.** Separate several sources with semicolons, or put one to a line, and type each as it is: a path with spaces needs no quotes, though quotes still work. A list separated by spaces, as older versions saved it, still works when every word is a source. A folder means its files, @ and a file names a list of sources, one to a line, and Browse local source writes its picks separated by semicolons. A domain is read as https://, and tried as https://www. and then http:// when it does not answer. wbu.org, which an older version saved, now becomes wbu.ngo, the World Blind Union's domain, with a note, instead of failing. A folder means the web pages in it.

## 8 December 2026 -- Every default with one switch, and the version said at launch

- **Setup takes /defaults.** Run urlFido_setup.exe /defaults and it does what pressing Enter on every screen would: it installs, runs each finish-page box that is ticked by default, launches urlFido and logs the Results box. Add /verysilent to see no screens at all, or /nolaunch to install without starting urlFido.
- **urlFido says whether it is the latest version.** A few seconds after it opens, it says "F11 to elevate" when a newer release is on the web, and "Latest version" when it is the newest. Offline, it says nothing. The build now needs HomerDev 1.420.0, which has both.

## 22 November 2026 -- Every box decided before the last page

- **The installer checks what is installed before its last page,** in alphabetical order, while the progress bar still shows, so each box already says Install, Update or Reinstall when the page appears.
- **This needs HomerDev 1.273.0.**

## 18 November 2026 -- Updates are called updates

- **The installer calls an update an update.** It looked for the version already installed under its AppId with a doubled brace, which Inno writes with one, so it never found it and said "Installed" on the welcome page and in the Results box for every update. It now asks the kit's homerPriorVersion, which finds it.
- **This needs HomerDev 1.261.0.**

## 18 November 2026 -- One set of dialog keys, names and words across Homer

- **Shift+F1 and Control+Slash work in every message, as in every Homer dialog.** urlFido's messages were Windows message boxes, which answer neither: the sign-in pause in front of Edge, the question that offers to make an output directory, Test fetch's report and the settings errors. Each is now an Lbc dialog, through the kit's LbcMessage, so What This Does and Where Am I work there too, Yes is Alt+Y and No is Alt+N, and Control+Enter and Escape answer as everywhere.
- **The Hotkeys page uses the suite's names and layout,** as DbDo, EdSharp and FileDir do: By Command Name, By Key, In Tab Order, Text Box Keys and Why These Keys. F11 is Elevate Version, Shift+F1 is What This Does, and Control+Slash, Where Am I, is listed for the first time.
- **A checkbox is marked, not ticked or checked,** in the installer, the guides, the tutorials and every message, as across Homer.
- **The standard controls and switches say the kit's words.** Browse local source, Choose output directory, Use configuration and View output directory take the kit's sentence, and -f, -u, -v, -d and -h have the same sentence in every app's help. These were aligned on 12 November, but the change never reached the repository.
- **This needs HomerDev 1.259.0,** since kit 1.258.0's Say.cs lost a quotation mark and no C# app could build with it.

## 30 October 2026 -- fixes from an audit by another AI

- **A download that could not be checked is not counted complete.** When checking or fingerprinting a file failed, it was still recorded complete, and a run with no failures replaces the earlier folder. It is now recorded as unchecked and counted a failure, so the earlier folder stays; the file is kept for a look.

## 24 October 2026

- **The build uses the newest Homer kit it finds,** logging each one: your HomerDev variable, C:\HomerDev and the folders above. The variable named an older installed kit, which stopped BatCon's build.
- **The build honours the HomerDev environment variable,** and accepts a kit only where HomerDev.cs is too.

## 23 October 2026 -- the Homer launch dialog

- **The dialog is the one every Homer launch app shows,** built by the Homer kit's LaunchDialog (kit 1.89.0). It is in rows called bands, read left to right: Source paths and Browse local source; File extensions and Test fetch, then Authenticate credentials, Invisible browser and Main profile; Output directory and Choose output directory; Force replacements, Use configuration and View output directory; Default settings and Help; then OK and Cancel alone at the bottom right, as Microsoft's dialog guidance places them.
- **Insert+Tab names the Source paths box again, and the Output directory box is found again.** The kit put a band's label after the band, so the box had no name and Browse seemed to come first.
- **Control+Enter is OK and Escape is Cancel from any control, and F11 checks for a newer version from anywhere.** Help says so, and says where the logs are kept.
- **Logging is automatic.** The Log session checkbox and -l are gone; every line is in %LOCALAPPDATA%\urlFido\logs\urlFido-yyyyMMdd-HHmmss.log. Force overwrite is now Force replacements.
- **Every run ends with the Results box,** whose one OK button has the focus, so Enter, Space or Escape closes it; the output directory then opens if View output directory is checked, and urlFido closes.
- **Switches match the dialog:** a long switch is a control's label and a short one its Alt letter, written with /, - or --, in any case. New: -d, --default-settings; --output-directory, --force-replacements, --invisible-browser, --authenticate-credentials; -v is now View output directory, so the version is --version alone. The older names still work.
- **The progress window is the kit's,** LaunchProgress: "urlFido, <status>" in its title, a Status box with the focus, the percentage done and time left ("2 of 5 done, 40%, about 3 min left"), Cancel with no letter (Escape) to stop, and speech only while urlFido is the window in front. Its own window's status label was not reliably spoken.
- **Force replacements works as in every launch app:** unchecked, a source whose result is already there is skipped and kept, and the Results box says how many and how to replace them; checked, the work is done again and the old result kept until the new one is complete. Its tip is now the kit's standard one.
- **The build needs HomerDev 1.89.0 or later.**

## 14 October 2026 -- no folder claimed without evidence

- **A folder named for the title with no address record is no longer claimed for a page.** Nothing in such a folder shows which page it came from, so a different page's folder could be claimed and its download skipped. It is left as it is, and the next free name used; a page last downloaded before folders carried records is downloaded once more, and recorded from then on (from a second audit by another AI).

## 14 October 2026 -- Cancel stops a download in progress

- **Cancel stops a file mid-transfer, and does not start it again.** The direct way of downloading copied a whole file in one call, so Cancel waited for it to finish, however long; and when that request ended, urlFido fell back to downloading the same file through the browser, so a cancelled file was fetched again. Now the file is copied a block at a time with Cancel checked between blocks, the request is aborted the moment Cancel is pressed, so even a stalled server cannot hold it, and a cancelled file is not tried another way. The part written is removed, and with Force the earlier collection stays set aside, since a cancelled run is not a complete one (from an audit by another AI).
## 14 October 2026 -- every download checked, with a receipt

- **A download is checked before it counts.** A file that finished downloading was taken as good, so a sign-in page sent as a binary file was saved under a .pdf name, and a corrupt or cut-off document looked like a success. Now a file's first bytes must fit its kind: a web page under a document's name is removed and reported as failed, with the reason, as is a file whose contents are not of its kind, an empty file, and a PDF with no end. And when a server sends a file as it is and says how long it is, a transfer that brings fewer bytes is not kept. The check was tested on eleven files before it was written into urlFido (from an audit by another AI).
- **Each folder keeps a receipt of its downloads.** urlFido-downloads.txt has a line for every download, kept or removed: when, the file, its size, its SHA-256 fingerprint, the address it came from and the result.
## 14 October 2026 -- a download's own name, read by the kit

- **The second way of downloading reads a file's name as the first does.** The plain HTTP way had its own pattern for the name a server gives a file, which stopped a quoted name at a semicolon and decoded only UTF-8. It now uses the kit's parser, which reads the header as the standard writes it, and makes the name safe for Windows as the browser way does, device names like CON included (from an audit by another AI).
- **The developer guide names the kit's classes where they are,** in C:\HomerDev\exec\CSharp; it still named C:\HomerDev\CSharp, a folder the kit no longer has (from an audit by another AI).

## 14 October 2026 -- the guide describes the program as it now is

- **The guide's account of Force overwrite was out of date, and is corrected.** It said Force overwrite removed the old folder; since the change of 14 October, the old folder is moved to a dated recovery folder and removed only when the new run finishes complete, and a page is known by its address, through urlFido-source.txt, not its title. The guide now says so.

## 14 October 2026 -- contents lists, and plainer guides

- **Every help page has a contents list.** The build ran Pandoc without --toc, so a long guide had no list of its sections. Pages are now built with one, and a page that lacks one is built again once to gain it.

## 14 October 2026 -- the newest Pandoc for the help pages

- **The help pages are made by the newest Pandoc, not the first on the PATH.** The build took the first pandoc on the PATH, which was Pandoc 2.19 in C:\bin, while Pandoc 3.12.1 was installed in Program Files. It now asks the kit's newest.ps1, as the kit's app template has done since kit 1.56.0, and the log names every copy found and its version.

## 14 October 2026 -- each source known by its address

- **Two pages with one title no longer share a folder.** Each folder now holds urlFido-source.txt, naming the address it was fetched from: a page's folder is the one whose record names its address, whatever it is called, and otherwise the first of "Title", "Title (2)" and so on that is free. A page whose title changed keeps its folder rather than starting a second. Folders keep readable names; a folder from before this, with no record, is adopted by the first page that uses it (from an audit by another AI).

## 14 October 2026 -- a collection is replaced only by a complete one

- **Only a complete run replaces a collection.** One new file was enough to delete the whole earlier folder, so a forced run that fetched one of twenty files and then failed lost the other nineteen. The earlier folder is now deleted only when the run finished with no failed download and was not cancelled; a partial run keeps it, and says where (from an audit by another AI).
- **Each forced run keeps its own recovery folder.** It was always `<title> (previous)`, and an existing one was deleted first.
- **Setup starts urlFido as you,** not with the installer's administrator rights.

## 11 October 2026 -- from an audit and a report

- **Launch after setup works on a first install.** The installer's Launch box writes a marker file into %LOCALAPPDATA%\\<App>\\logs, but on a first install that folder did not exist yet -- it was made later, when setup kept its log -- so the marker could not be written, and the program did not start after setup. The marker line now makes the folder first. Found by an audit of bookFido by another AI, and fixed in every Homer installer.

## 9 October 2026 -- spoken tutorials

**Ten spoken walks, in the Homer pattern of ten.** Walk 0 is an overview and table of contents; 1, the user interface, each control shown as the screen reader speaks it; 2, installing; 3 to 8, tasks around concrete wants -- a page's documents, choosing what to fetch with patterns, trying first with Test fetch, several pages from a list, pages behind a sign in, and the command line; and 9, the conclusion, with a glossary in two voices and every way to get help. Each task walk is predicted at three minutes or more by the kit's measured model, and every key and feature it teaches was checked against this guide. The build speaks them; the installer ships them and their audio; the repository carries both.

## 8 October 2026 -- an audit by another AI

ChatGPT audited urlFido and reported 38 findings. Checked against the code, these held and are fixed:

- **Test fetch never touches your downloads.** It ran in simulate mode but kept the saved Force setting, so a test could delete a real collection; it also wrote its summary over the last real run's. A simulated run now deletes nothing and writes no summary file.
- **Force never loses a collection.** The old folder was deleted before the new run had fetched anything. It is now moved aside, and at the end of the run removed only when the new folder holds files, or else put back.
- **A sign-in page is not saved as a document.** A server answering with a web page where a file was asked for -- a sign-in or error page -- is refused, unless a web page was what was wanted.
- **No half-written files.** A download is written to a .part file and given its name only when complete.
- **Cookies stay with their site.** Redirects are followed by urlFido itself, and each hop carries only the cookies Edge holds for that hop's own address, as Edge would; one site's cookies no longer travel to another.
- **The output folder defaults to Documents again.** A fresh start showed an empty folder, since the dialog's field was filled before the default was set.
- **Kit tools** updated from HomerDev 1.63.3: push stops on a stale whitelist and reports a failed commit as one.

Left for later, as larger changes: an identity for each source beyond its page title, so two pages with one title never share a folder; a record that a download completed; a shared session for the probes of addresses without extensions; and cancel that answers during the longest waits.

## Version 1.2.0 (September 2026)

- **Setup.** The Results box at the end of setup is titled "urlFido Setup Results", and the finish page uses the Homer wording: the verb first, no "recommended", and "Launch urlFido (desktop hotkey ...)".
- **Built with HomerDev 1.43.19.** The build refreshes the kit's tools under their current names, and the ones that call each other now find each other; `scripts\tidy`, `scripts\check` and `scripts\release` carry the day's fixes, among them a release that publishes a draft and confirms it is GitHub's latest.
- The acceptance check that the installer ships the documents searched with a single backslash, which findstr reads as an escape, so it never matched; it is doubled now.
### What's new

- **Built on the Homer Development Kit.** urlFido compiles the kit's shared classes (Elevate, Inix, Lbc, Log, Paths, Say, Util, Web) from `C:\HomerDev\CSharp` instead of carrying its own copies, which had drifted. It follows the Homer layout: the program in `exec`, the documents in `help`, one log per run in `logs`.
- **F11 checks for a newer version.** In the dialog, F11 asks GitHub for the latest release. Yes is the default when a newer version exists and No when this one is current; Yes downloads `urlFido_setup.exe` and starts it. The Help box (F1) ends with the same check.
- **A session log, always.** Every run writes `%LOCALAPPDATA%\urlFido\logs\urlFido-yyyyMMdd-HHmmss.log` with the environment, which screen reader is running, every setting and every step; the 30 newest are kept. An error nothing else caught is recorded with its details, and the console names the log. `-l` (Log session) still also writes `urlFido.log` beside the downloads.
- **Settings file moved.** Use configuration now reads and writes `%LOCALAPPDATA%\urlFido\configs\urlFido.inix`. A `urlFido.inix` from an earlier version, directly under `%LOCALAPPDATA%\urlFido`, is read until the new file exists; the first save copies it, comments and all, and removes it.
- **The progress window's Cancel button is named once.** It no longer sets an accessible name repeating its own caption, which a screen reader could read twice.
- **Documents.** The ReadMe is a quick start; the full guide is `help\urlFido.md` and `.htm`. New Developer, Hotkeys and this History; Announce describes the current release. The key tables in the guide are lists.
- **Version from one place.** The version lives in `version.txt`, which the build steps and writes into the program as `BuildVersion.Version`; nothing else carries a number to keep in step.
- **The desktop hotkey is urlFido's alone.** urlCheck moved to Alt+Control+Shift+U in its 1.12.2, as planned when urlFido first shipped, so Alt+Control+U opens urlFido whichever was installed last.

### Installer

- The program installs to `exec`, the documents other than ReadMe and License to `help`, and `urlFido.cmd` at the top runs the program from a command prompt there.
- The finish page offers Launch (checked) and Open the user guide (unchecked). A results box says what was installed and where the logs are, and urlFido starts only after that box is closed, with its dialog and saved settings as the desktop shortcut starts it.
- A reinstall no longer asks for the folder; it goes where the last one went.
- The uninstaller removes the logs and the NVDA library urlFido may have written. Your saved settings stay, as before.

### For developers

- `buildUrlFido.cmd` is the kit's C# build template: kit version check, `version.txt` seeded and stepped, Roslyn found with vswhere or installed as the Build Tools, NVDA's controller client fetched from NV Access and embedded, the program built into `exec`, the kit's tools refreshed into `scripts`, documents converted, the Homer encoding applied, and every `help` file checked against the installer. It logs every command and exit code to `logs`.
- `nvdaControllerClient.dll` is fetched by the build; nobody has to put it beside the sources.
- `RepoFiles.txt` and `LocalFiles.txt` decide what git carries; built programs are no longer in the repository.

## Version 1.1.0

This release is about knowing what a page really offers, and about the dialog behaving the way Windows dialogs behave.

- **Link analysis is automatic.** urlFido works out what every link would actually deliver, including addresses like `/download?id=42` that reveal nothing until the server is asked. There is no setting to switch it on. It is kept quick instead: links that could not be files are ruled out by inspection, the rest are asked about in parallel with headers-only requests that stop as soon as a server says "web page", and answers are cached.
- **A folder per page.** The output directory is a parent; each source gets its own subfolder named after the page title, so a run over several sites produces output you can tell apart at a glance. A page already downloaded is skipped, preserving what you have, unless Force overwrite is set. A page with nothing to download leaves no folder at all.
- **Fido barks when he is ready.** The dialog announces itself with a single short woof instead of a spoken "ready" — quicker to recognize, and it does not talk over your screen reader. The sound is original to urlFido and embedded in the program.
- **Every kind of file, not just links.** Ask for `jpg`, `png`, `js`, or `css` and urlFido finds them, because it now collects every address a page names — images and their `srcset` and lazy-loading attributes, scripts, stylesheets, fonts, video and audio, background images, and urls inside stylesheet rules — rather than only the links. Whether a picture arrives through an `img` tag or a CSS rule is not something anyone should have to think about.
- **Downloads that look like clicks.** Each file is fetched with the browser's cookies and identity, a Referer naming the page it came from, and the Origin and Sec-Fetch headers a browser sends — so files that servers only release to a genuine click now arrive instead of a 403.
- **Test fetch.** A button beside the extensions field reports what a run would download, without downloading it. The report ends with the addresses themselves, so Control+C on the message box gives you a block ready to paste into a url list.
- **Nothing left open.** The browser is closed gracefully and, if anything survives, its whole process tree is ended, so a leftover window never leaves you wondering whether urlFido has finished. Your own browser under Main profile is deliberately left alone, and the summary says so.
- **No stray console window.** Started from the hotkey or a shortcut, urlFido now hides the console Windows gives it. Run from a command prompt, your shell is left alone.
- **A shorter summary.** The results report the number of links, the number of matches, and the names of what was downloaded. The rest went to the log.
- **Paced requests.** urlFido spreads its requests out so sites do not throttle or block it.
- **Progress you can hear.** The status line reports each step with a count and percentage, using the status-bar role that the JAWS read-status-bar command reads on demand.
- **Settings that stick.** Ticking Use configuration is now enough; the dialog reopens the way you left it, with no command-line switch required. On the command line `-u` is still needed, so scripts pick up no state they did not ask for.
- **Access keys throughout.** Every field and check box has one, and each matches its command-line switch. OK and Cancel deliberately have none: Cancel is Escape, OK is Enter or Control+Enter.
- **Only the page you asked for opens.** Downloads are retrieved directly, replaying the browser's cookies and identity, so no extra tab appears per file.
- **A quieter browser.** The temporary profile launches with extensions, component updates, sign-in, and sync all switched off.
- **Sensible defaults.** Sources start at the major blindness organizations; the output directory starts at Documents rather than wherever the program happened to be launched from.

## Version 1.0.0

The first release of urlFido, a 64-bit GUI/CLI hybrid tool that downloads files from web pages by extension.

### What it does

- **Download by extension, or by wildcard pattern.** Give urlFido one or more source pages and a list of what to fetch (default: `docx pdf zip`). Short forms escalate: `pdf` is short for `.pdf`, which is short for `*.pdf`. Because each entry is a cmd.exe-style pattern, you can also write `*newsletter*.pdf` to take only the newsletters, or `report?.xlsx` for a single-character match. Matching ignores case. Unix glob syntax is deliberately not supported, keeping the field predictable.
- **Real browser retrieval.** urlFido drives your installed Microsoft Edge to open each page, so scripts run, cookies apply, and JavaScript-generated links are found — files are far more likely to be reachable than with a browserless download. PDFs are saved to disk rather than opened in Edge's viewer.
- **Authenticate mode (`-a`).** Pause at the first page of each site so you can sign in, accept cookies, or complete two-factor in the visible Edge window, then continue; the session is reused for the rest of that site during the run. urlFido detaches and reattaches its automation channel around the pause to improve success on sites that resist automation.
- **Main-profile mode (`-m`).** Use your real Edge profile so existing logins apply. Requires Edge to be fully closed; urlFido checks and reports clearly if it is running.
- **Single executable.** urlFido.exe is one 64-bit file. It speaks the Chrome DevTools Protocol to Edge using only .NET Framework classes, so there is no Node.js driver and no bundled browser to ship. The shared Homer modules — Lbc.cs, Say.cs, Inix.cs, Util.cs, and Web.cs — are compiled into the same assembly rather than referenced as libraries. NVDA support is included too, with nothing to install alongside: because NVDA does not ship its controller client in the end-user installation, that native library is embedded in the executable as a resource and extracted to `%LOCALAPPDATA%\urlFido` on first use — and then only when NVDA is actually running, so users of JAWS, Narrator, or SAPI never see the file written and urlFido leaves no footprint of its own.
- **Dialog built on shared Lbc primitives.** The parameter dialog is constructed from the Homer Layout-by-Code classes, so it inherits the whole shared convenience set rather than reimplementing any of it: Control+Enter clicks OK from any control; Control+C copies the selection or, with nothing selected, the current line; Alt+C and Alt+X append to the clipboard; Control+D deletes a line; Alt+F8 reads all; Alt+Y gives line and character counts; and Shift+F1 speaks a focus tip written for every field. The Help button is generated from those same labels and tips. Improvements made to Lbc in DbDo, EdSharp, or FileDir reach urlFido by replacing one file.
- **CLI parallel to urlCheck.** The command-line switches and dialog controls mirror urlCheck as closely as the different purpose allows, so the two tools feel the same to use.
- **Structured results summary.** The end-of-run summary follows the 2htm and extCheck convention: up to three sections — Downloaded, Failed to download, Skipped — each shown only when its count is non-zero, singular or plural to match, failures given as `name: reason`, and the output directory on a closing line. GUI mode puts it in the final message box with the names listed; command-line mode prints the headings without repeating names that already scrolled by. A short spoken line gives the outcome at a glance.
- **Smart file naming, shared with FileDir.** urlFido calls the same Web helper FileDir's Web Download command uses. Names come from the url's final path segment; when the url carries no usable name, the server is asked, so links like `example.com/download?id=42` still get a proper name and extension from Content-Disposition or the MIME type. Ordinary links cost no extra request.
- **Configuration and logging.** With Use configuration (`-u`), settings persist at `%LOCALAPPDATA%\urlFido\urlFido.inix`, written through the shared Inix codec so the file round-trips in order and keeps any comments or extra sections you add by hand. Without the option, urlFido leaves nothing on disk. With Log session (`-l`), a fresh urlFido.log is written to the output directory. The build script now logs the full compiler output to `buildUrlFido.log` as well.
- **Desktop hotkey Alt+Control+U.** The installer adds a desktop shortcut on Alt+Control+U that opens the dialog from anywhere in Windows.
- **Camel Type coding standard.** All identifiers follow the project's Camel Type style, and shared-concept names match across the companion tools urlCheck, extCheck, and 2htm.

- **New icon.** urlFido now carries a dog-fetching-a-document mark: a dog's head in profile with a white page, folded corner and all, carried in its mouth. It is original artwork drawn as vector-style shapes and rendered to every icon size from 16 to 256 pixels, so nothing is licensed from a third party. The small sizes drop the pupil and the page's text lines, leaving the two shapes that still read at 16 pixels: the dark head and the white page.

- **A folder per page.** The output directory is a parent; each source gets its own subfolder named after the page title, so a run over several sites produces output you can tell apart at a glance. A page already downloaded is skipped, preserving what you have, unless Force overwrite is set. A page with nothing to download leaves no folder at all.
- **Fido barks when he is ready.** The dialog announces itself with a single short woof instead of a spoken "ready" — quicker to recognize, and it does not talk over your screen reader. The sound is original to urlFido and embedded in the program.
- **Every kind of file, not just links.** Ask for `jpg`, `png`, `js`, or `css` and urlFido finds them, because it now collects every address a page names — images and their `srcset` and lazy-loading attributes, scripts, stylesheets, fonts, video and audio, background images, and urls inside stylesheet rules — rather than only the links. Whether a picture arrives through an `img` tag or a CSS rule is not something anyone should have to think about.
- **Downloads that look like clicks.** Each file is fetched with the browser's cookies and identity, a Referer naming the page it came from, and the Origin and Sec-Fetch headers a browser sends — so files that servers only release to a genuine click now arrive instead of a 403.
- **Test fetch.** A button beside the extensions field reports what a run would download, without downloading it. The report ends with the addresses themselves, so Control+C on the message box gives you a block ready to paste into a url list.
- **Nothing left open.** The browser is closed gracefully and, if anything survives, its whole process tree is ended, so a leftover window never leaves you wondering whether urlFido has finished. Your own browser under Main profile is deliberately left alone, and the summary says so.
- **No stray console window.** Started from the hotkey or a shortcut, urlFido now hides the console Windows gives it. Run from a command prompt, your shell is left alone.
- **A shorter summary.** The results report the number of links, the number of matches, and the names of what was downloaded. The rest went to the log.
- **Paced requests.** urlFido spreads its requests out so sites do not throttle or block it.
- **Progress you can hear.** A run shows a status window whose status line names each step and counts files as they arrive. The line carries the status-bar accessible role — the same technique used in 2htm and extCheck — so screen readers announce changes automatically and the JAWS read-status-bar command reads it on demand. A Cancel button stops after the current file.
- **A log worth sending.** With `-l`, urlFido records the Edge command line, the profile in use, every link and whether it matched, each download attempt and which method served it, HTTP statuses, byte counts, and timings.
- **It works out what a link really is.** Where the address names a file, that is enough. Where it does not — `/download?id=42` and its kind — urlFido asks the server, always, with no switch to remember. Links that could not be files are ruled out first, the rest are asked in parallel with headers-only requests, and answers are cached, so knowing what a page truly offers costs seconds rather than minutes.
- **A clean browser every time.** The temporary profile launches with extensions, component updates, background networking, sign-in, and sync all switched off, so nothing from your everyday browser loads, updates, or interrupts — and Edge does not sign the throwaway profile into your account.
- **Only the page you asked for.** Files are retrieved with a direct request that replays the browser's cookies and identity, so no extra tab opens for each download. The browser download path remains as a fallback.
- **Source lists.** A source can be a url, a local web page, or a text file listing one url per line, with `#` or `;` comments — keep the pages you harvest from in a file and hand urlFido the file.

- **Settings that stick.** Tick Use configuration and the dialog reopens the way you left it — no command-line switch needed. On the command line `-u` is still required, so a script picks up no state it did not ask for.
