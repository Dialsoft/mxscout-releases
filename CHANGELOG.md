# MxScout - Release Notes

## MxScout 1.35.8  (December 25, 2026)
- NEW INSTALLER: MxScout-Setup.exe is now built with DIALKIT, the installer all Dialsoft products share - the animated Dialsoft logo, a folder page that checks as you type (MxScout open? enough room?), progress, a finish page with the next steps and the release notes, and a matching uninstaller that says what goes and what stays.
- MxScout is now always installed for all users, in C:\Program Files\MxScout, with its shortcuts in Start menu > Dialsoft. An earlier just-for-me copy is removed when you install (its settings stay). Updating over an earlier install keeps the same folder and the same entry in Settings > Apps, and MxScout's own updates work as before. Every user's cameras, layouts and settings stay where they are.

## MxScout 1.35.7  (December 23, 2026)
- NEW: in playback, drag the red line against the LEFT edge of the timeline to keep going back in time (right edge: forward, up to now). The further past the edge you hold the mouse, the faster it slides - so you can drag back hours without zooming out first. (Still there too: the mouse wheel or the - button to show more time, and right-drag or Shift+drag to slide the timeline.)

## MxScout 1.35.6  (December 23, 2026)
- FIXED: the Layouts list blinked every few seconds. It was redrawn whenever anything about a camera changed (online, clock, version), even when nothing it shows had changed. Now it is only redrawn when a layout, a folder, a camera's name or the filter changes, and Windows' flicker-free drawing is on for the times it is.

## MxScout 1.35.5  (December 23, 2026)
- FIXED: in the Layouts list, opening a layout with + closed it again a second later, so its cameras weren't listed. The list is redrawn whenever cameras change, and it only remembered which FOLDERS were open. Layouts now remember it too, and the list keeps its scroll position.
- Layouts now show their cameras by default. Close one with - and it stays closed.

## MxScout 1.35.4  (December 23, 2026)
- FIXED: Identify still showed an old software version on some cameras (seen on an M16B at a remote site: MX-V5.4.6.7 instead of MX-V5.4.10.5). MxScout gave up on the camera's status page after 6 seconds, and newer cameras reached over the internet can take longer to build it - so the version was never read again. It now waits up to 20 seconds (Settings: "Wait for a camera's status page"), reads the page's own "Software" row, and every part of MxScout that reads that page (recording facts, storage check, software update) keeps the version current.
- NEW: Diagnostics > Check Software Version (tile right-click menu): every place the camera tells its version, how long its status page took, what MxScout had stored - and the stored version brought up to date.

## MxScout 1.35.3  (December 23, 2026)
- The Identify box's camera clock line always shows the camera's date too ("Camera clock: Wed 12/23/2026  3:15:07 PM  (same as this PC)").
- NEW: a camera tile's frame blinks red when the camera's clock is a day or more off (a wrong DATE, like a camera stuck in the year 2000), in Viewer Mode too. Settings: "Blink frame if camera clock is off by" - in minutes; 2 = anything over 2 minutes, 0 = never.

## MxScout 1.35.2  (December 23, 2026)
- NEW: the Identify box shows the camera's own clock, ticking every second, with how far it is from this PC ("Camera clock: 3:15:07 PM  (same as this PC)"). More than 2 minutes off shows in amber, and a day or more off shows the date too. Turning Identify on reads every camera's clock fresh; the Camera Clocks window and the background check keep it up to date.

## MxScout 1.35.1  (December 23, 2026)
- FIXED: after a camera software (firmware) update, Identify kept showing the OLD version. MxScout now stores the version every time it reads it from a camera - also when the update window was closed during the restart, when the camera was restarted from the tile menu, or when the camera was updated outside MxScout. Turning Identify on also re-reads the version from every camera on screen.
- FIXED: the right-click menu on a camera tile didn't open (or closed at once) when clicking near the right edge of the screen. It now opens when the mouse button is released, like other Windows programs.

## MxScout 1.35.0  (December 3, 2026)
- NEW: Admin Mode Setup has "Always open in Admin Mode on this PC". Ticked, MxScout starts in Admin Mode and doesn't go back to Viewer Mode by itself - for a PC only the administrator uses. The password stays set ("Switch to Viewer Mode" still works), and unticking it brings the normal Viewer Mode start back. Only the admin can tick it; it follows the lock (this Windows user, or all users of the PC).
- The bottom bar's warnings ("Clock wrong", "Recording problem") and camera messages now count only the cameras on the location tab that is open. Another location's problems show when you open its tab (or in Camera Clocks / Recording Storage with "All location tabs").
- The "Pending Adoption" button is now "New Cameras Found": it reads "New Cameras: none", or turns yellow with "2 New Cameras Found - Click to Add" when MxScout has found MOBOTIX cameras on the network that are not in MxScout yet.

## MxScout 1.34.1  (December 3, 2026)
- Help text and examples use made-up addresses and site names only.

## MxScout 1.34.0  (December 3, 2026)
- FIXED: Scan for Cameras made the main window say "Not Responding" for several seconds before it opened. Listing this PC's network connections (slow on PCs with VPN or remote-support adapters) now happens in the background: the window opens right away and fills in the networks a moment later.
- NEW: each location tab remembers what was last scanned from it - the ticked networks, the typed addresses, or the remote site's address and ports. Scan for Cameras opens already filled in, with a line saying when that tab was last scanned. Just click Scan to look again.
- A tile now shows the red "● LIVE" badge only while pictures are really arriving. With a wrong password, an offline camera or frozen pictures it shows a gray "NO PICTURE" instead (after 10 seconds without a picture - Settings: "NO PICTURE" after).
- The Video Sources list keeps its room: a long Softbuttons panel now gets a scroll bar instead of squeezing the camera list to one row (Settings: Room for Layouts + Video Sources). Its columns always fit, with no sideways scroll bar.
- Camera Settings: passwords (file server, FTP, e-mail) show as dots with a Show box, and are never put in tooltips or messages. Settings that had only a raw name (fs_server, fs_pass) now have plain-English names; the raw name is still in the tooltip.
- The tile right-click menu is shorter: "Camera Web Pages" (interface, Admin Menu, Setup Menu) and "Diagnostics" (history, logs, checks, Record What MxControlCenter Asks) are now submenus.
- One place to lock MxScout: Users and Rights moved from the File menu into Admin Mode Setup, as the "Advanced: Users and Rights" button.
- Check Playback Via Camera needs Admin Mode now. Sound Check is only in the Help menu (it was in two places).
- Report windows (Camera Clocks, Recording Storage, Sound Check, logs and checks) no longer open with all their text highlighted, and their column headings are no longer cut off.

## MxScout 1.33.0  (November 19, 2026)
- FIXED: Viewer Mode / Admin Mode could differ depending on how MxScout was started - "Run as administrator" started in Viewer Mode, a normal launch in Admin Mode. The admin password was kept per Windows user, and "Run as administrator" can run under a different Windows account. When you set or change the admin password there is now a tick box "Apply to all users of this PC": the lock is then stored machine-wide, every Windows account starts in Viewer Mode, and the same password unlocks it. Setting it this way needs MxScout to be run as administrator once. Admin Mode Setup now says whether the lock is for all users or only for the current Windows user.
- Saving settings no longer fails silently: if the admin password can't be written (or doesn't stick), MxScout says so instead of losing it.

## MxScout 1.32.4  (November 17, 2026)
- FIXED: the "Update now" bar could get stuck when a newer build had been published since the bar appeared - it kept trying to install the version the bar first named and failed on a size/checksum mismatch. MxScout now re-reads the release list the moment you click Update now and installs whatever is newest right then. If a newer build has already been installed, it simply says you are up to date instead of failing.

## MxScout 1.32.3  (November 17, 2026)
- The mode button at the top right now reads "Currently in Admin Mode" or "Currently in Viewer Mode" in full, instead of just the two words.

## MxScout 1.32.2  (November 17, 2026)
- Camera Accounts now reads only the cameras on the location tab that is open, instead of every camera in MxScout. A tick box "All location tabs" at the bottom reads them all when you want that.

## MxScout 1.32.1  (November 17, 2026)
- Camera Accounts: fixed cameras that use Digest login being wrongly refused (the admin read now does the same Digest handshake the firmware and clock features do). It also now tries the camera's "Users and Passwords" admin page when the configuration API is off, and - importantly - "Show the raw list" now shows exactly what each camera answered, even when the accounts couldn't be read, so the format can be sent to Dialsoft.

## MxScout 1.32.0  (November 17, 2026)
- NEW: Camera Accounts (File menu, Admin Mode). Logged in as the admin, MxScout lists the login accounts on every camera and the access level each one has - Supervisor (full admin), User, or Guest (view only) - grouped by camera. It flags the things worth finding in an audit: an account with NO password (shown in red), a password kept by a weak old method (amber), and cameras it could not log in to. Copy the table or save it as a CSV for Excel.

## MxScout 1.31.6  (November 17, 2026)
- FIXED: after a restart, Viewer Mode had lost what viewers are allowed besides watching - no Export or Snapshot buttons, and "MxScout can't be closed in Viewer Mode". The ticks in Admin Mode Setup were not read back correctly from the settings file. Viewers can export and close MxScout again (unless you untick those). If you changed the ticks before, please check them once in File > Admin Mode Setup.
- Identify and the technical-info line are no longer shown in Viewer Mode. They are an administrator's view (addresses, recording paths), and a viewer had no button to switch them off - so a PC that restarted into Viewer Mode kept the blue boxes on every picture. They come back when you switch to Admin Mode.
- Identify: the box is now placed by where the picture really is inside its tile. A wide picture sits in the middle of its tile with black above it, and the box used to land on the camera's own name, date and time there.

## MxScout 1.31.5  (November 17, 2026)
- Camera Software Update: after the restart, the report no longer puts "Date and time: 9496 days BEHIND" right under the two software versions, where it read as if the software's dates were being compared. The software lines now say "(released 2026-01-07)", and the camera's own clock gets its own clearly labelled line that says what the clock shows - for example "WRONG - shows Fri 2000-11-17 16:36, which is 9496 days BEHIND this PC's clock" or "correct - shows Tue 2026-11-17 16:38, the same as this PC's clock".

## MxScout 1.31.4  (November 17, 2026)
- Camera Software Update: the last line of the report now says plainly what happened - "RESULT: SUCCESS - the camera was updated from (old version) to (new version). Date and time: correct. Nothing more to do." - in place of the vague "the camera now runs different software than before". The banner at the top says SUCCESS with both versions, and the line after the upload no longer reads like an instruction that is still open once the restart has been done.

## MxScout 1.31.3  (November 17, 2026)
- Identify: the blue box with the model, firmware and recording details now sits a little lower on each picture, so it no longer covers the name, date and time the camera writes at the top of its own picture. (On very small pictures it moves back up only as far as it must to fit.)

## MxScout 1.31.2  (November 17, 2026)
- Camera Settings now makes it plain when a change has been saved. After Apply, a green banner across the bottom of the window says SAVED, how many settings, on which camera, and the time - and each setting the camera took is marked green with a check mark and "(saved)". A change that works only until the camera restarts gets an amber banner (CHANGED, NOT STORED); a problem gets a red one. While you are still editing, changed settings are yellow and marked "(not sent yet)", and the bottom line counts the changes waiting for Apply.

## MxScout 1.31.1  (November 17, 2026)
- Viewer Mode: viewers can now export video and save snapshots (the Export and Snapshot buttons, and the export commands in the menus). If viewers at one PC should not, untick "Export video and save snapshots" in File > Admin Mode Setup.

## MxScout 1.31.0  (November 17, 2026)
- NEW: Viewer Mode and Admin Mode. Set an admin password (File > Admin Mode Setup) and MxScout starts in VIEWER MODE from then on: live pictures, sound and playback - nothing that changes cameras, layouts or settings; those menus and buttons are simply not there. ADMIN MODE is switched on with the password: click "Viewer Mode" at the right end of the toolbar or at the bottom of the window, or press Ctrl+Shift+A. It goes back to Viewer Mode by itself after 10 minutes without mouse or keyboard (you choose how long), and at every start.

## •  NEW: Layouts on other monitors. A layout (a grid of cameras) can be opened in a window of its own and put on any monitor - for a wall of two, three, four monitors, one layout each. Three ways: right-click a layout in the Navigator > Open in New Window (as a window, or full screen on the monitor you pick); DRAG the layout out of the Navigator and let go over another monitor; or View > Open This Layout in a New Window (Ctrl+Shift+N). The window drags to any monitor by its title bar; F11 makes it fill that monitor, Esc brings the frame back; right-click in it for Move to Monitor. MxScout remembers the extra windows and opens them again on their monitors at the next start. They show live pictures (double-click one to enlarge it); playback, sound and PTZ stay in the main window.

## MxScout 1.30.0  (November 16, 2026)
- NEW: Export Camera List (File menu). Saves the camera list as an Excel workbook (.xlsx), a PDF to print or email, or a CSV text file for other programs. One line per camera: location tab, name, IP address, port, web address, MAC address, model, firmware version, login user name, whether it is reached over the internet, where it records to and at how many frames a second, its clock check, and when it was added. Choose the open tab's cameras or all of them. The Excel file has a header row that stays in view and a filter arrow on every column; the PDF is a landscape table with page numbers. Camera passwords are never written to the file.

## MxScout 1.29.0  (November 16, 2026)
- NEW: Low-Resolution Grid (View menu, and in Settings). For a PC that struggles with many cameras at once: with more than one camera on screen, every camera is asked for a picture one size smaller and compressed a little harder - about a quarter of the work per picture. The grid looks softer; a camera shown alone still gets its full picture. Off unless you tick it; takes effect at once.

## MxScout 1.28.2  (November 16, 2026)
- FIXED: after the screen size changed (for example in a remote-control session) part of the window stayed white: the right end of the toolbar and tab row, and the empty tiles at the right and bottom, while the live pictures carried on. MxScout now repaints its whole window whenever the window's size or the screen changes.

## MxScout 1.28.1  (November 16, 2026)
- FIXED: Identify showed "Records to: (the camera doesn't say)" although the camera does say (seen on an i25). The storage part of the camera's status page is now read in a way that stray tabs and spacing on the page can't upset. The same fix applies to the Used and Space given columns in Recording Storage.

## MxScout 1.28.0  (November 16, 2026)
- Identify now also shows where each camera records to (file server and path, or SD card) and how it is set to record: frames a second and recording mode - or that recording is switched off. Read from the camera when Identify is switched on, and refreshed every 10 minutes. On small tiles these two lines are left out to keep the label readable.

## MxScout 1.27.1  (November 16, 2026)
- The right-click entries that open the camera in your browser now say so: Open Camera Interface (Web).

## MxScout 1.27.0  (November 16, 2026)
- NEW: Admin Menu and Setup Menu - right-click a camera. They open the camera's own two menus in your browser, already logged in, as MxControlCenter did. The Admin Menu needs the camera's admin login in MxScout.

## MxScout 1.26.5  (November 16, 2026)
- Camera Software Update now says plainly how the upload went. It reads the camera's answer and shows SUCCESS in green (or the problem in red) on the status line and at the end of the text, instead of leaving you to find the camera's sentence further up. On success it offers to restart the camera right away.
- FIXED: clicking Copy Report replaced the status line with "Copied.", hiding what to do next. The note is now shown on the button.

## MxScout 1.26.4  (November 16, 2026)
- Camera names read from the picture no longer carry the network's filler ("Home-Basement.localdomain" is now "Home-Basement"). Names that already have it are trimmed a few seconds after MxScout starts.

## MxScout 1.26.3  (November 16, 2026)
- FIXED: cameras added under the name "Error 401: Unauthorized access". When a camera doesn't let the login open its start page, it answers with an error page - and MxScout took that page's title for the camera's name. Error pages are no longer used as names.
- Cameras that already carry such a name are renamed by themselves a few seconds after MxScout starts, to the camera's real name.
- Name, model, software version and MAC address are now also read from the camera's picture, which works for logins that may watch but not open the camera's pages. That fills the empty Model column for such cameras.
- Pending Adoption no longer lists cameras that are already added but whose MAC address MxScout hadn't learned.

## MxScout 1.26.2  (November 16, 2026)
- Camera Software Update now follows MOBOTIX's procedure for cameras with the "year 2000" fault (cameras with software 4.x that come back from every restart in the year 2000; repaired by MX-V4.7.3.11-r7). The camera's date is checked after the restart that precedes the update, and set from this PC if wrong - a camera in the wrong year refuses the update file. After the update, if the camera comes up in 2000 one more time (MOBOTIX says to expect that), MxScout offers to set the clock again and restart once more, and then reports whether the camera kept the date.

## MxScout 1.26.1  (November 16, 2026)
- FIXED: Set Camera Clock set the clock but then showed "The server committed a protocol violation". The camera's answer to that command is not quite by the book and MxScout refused to read it. Such answers are now accepted, and success is judged by reading the camera's clock back. The same fix helps other camera commands that answer the same way.

## MxScout 1.26.0  (November 16, 2026)
- NEW: Set Camera Clock (from This PC) - right-click a camera. Sets the camera's date and time to this PC's, then reads it back to make sure it took. For cameras that come back from a restart in the year 2000.
- NEW: Camera Clocks (File menu). Every camera's date and time next to this PC's, with its time server. Set the clock of the selected cameras, or of all cameras that are wrong, in one click.
- NEW (optional, off until you switch it on): Set wrong clocks automatically. MxScout's background check then sets any camera clock that is more than 2 minutes off, by itself, and lists what it did in the Camera Clocks window.
- A red "Clock wrong" warning appears at the bottom of the window when the background check finds a camera with a wrong clock.
- Recording Storage now says "the camera's clock is wrong" for a camera whose recordings are dated years off, instead of "recording stopped".

## MxScout 1.25.1  (November 16, 2026)
- NEW: right-click a camera > Check Time Settings. For a camera whose date and time are wrong or keep jumping back to the year 2000: a read-only report of its clock, its time server and when it last reached it, its network settings and its Time & Date page.

## MxScout 1.25.0  (November 15, 2026)
- NEW: Camera Software Update (Firmware) - right-click a camera. Updates one camera from a MOBOTIX .mpl file, the way the camera's own "Update System Software" page does it. The window shows what the camera runs now, checks its date and time, saves its configuration first, restarts it before the update if you want (MOBOTIX recommends that), sends the file with a progress bar, and shows the camera's own answer and update log. After you restart the camera it shows the version before and after.
- Safety: nothing starts until you have chosen a file, ticked that it is for this model, and confirmed. Once the file is on its way it can't be cancelled and the window stays open, because an interrupted update can damage a camera. MxScout never restarts a camera by itself after an upload.
- Recording Storage: "Used" and "Space given" are now read correctly from real cameras' status pages (they were blank), along with the recording target and age limit.
- The camera's factory IP is now read from real status pages (where it is called Serial Number).

## MxScout 1.24.2  (November 15, 2026)
- Check Software Update Page now starts with the camera's date and time: the camera's clock next to this PC's, how far apart they are, and where the camera gets its time from (time server, when it last set its clock). More than 2 minutes apart is flagged as something to fix before any update.

## MxScout 1.24.1  (November 15, 2026)
- NEW: right-click a camera > Check Software Update Page. The first step toward updating camera software (firmware) from MxScout: it reads the camera's own update page and reports the current software version and how the camera wants an update file sent. Reading only - nothing is uploaded or changed.

## MxScout 1.24.0  (November 15, 2026)
- NEW: Identify button, at the right-hand end of the toolbar (also in the View menu). It writes on every picture what that camera is: model, software (firmware) version, address and MAC address. Click again to take the labels away. Cameras whose model or version MxScout doesn't know yet are asked when you switch it on.

## MxScout 1.23.2  (November 15, 2026)
- FIXED: no sound at all in 1.23.1. That version only played sound blocks carrying a certain mark, and real cameras don't use that mark. Sound blocks are now recognized by their time stamp instead, which still keeps other data and stray bytes from being played as hiss.
- Help > Sound Check now lists the kinds of sound blocks the cameras send, and what was left out.

## MxScout 1.23.1  (November 15, 2026)
- FIXED: bursts of loud hiss (white noise) in the sound. MxScout played every block in the camera's sound channel as sound - also blocks that hold other data, and in live view even stray bytes of the picture that looked like the start of one. Now only blocks marked as microphone sound are played.
- Help > Sound Check lists what was left out, so it is easy to see what a camera sends besides sound.

## MxScout 1.23.0  (November 15, 2026)
- PLAYBACK VIA CAMERA, SMOOTHER: the next recordings are now fetched ahead while one plays (more of them when you fast-forward or rewind), so playback no longer stops to load at every minute. Fast forward and rewind work through the camera now.
- Playback no longer pauses every two minutes while MxScout re-asks the camera what it holds - that happens in the background now.
- The still picture shown while a recording loads is fetched alongside the video instead of before it, so the video starts sooner.
- The tile's technical info shows how long the last recording took to arrive from the camera and the line speed that works out to.
- NEW: TIME ZONES. Each location tab has a time zone (right-click the tab > Time Zone...). Recording times on the tab - the playback bar, the timeline, the red PLAYBACK line, exports - are shown in the location's own time, so 9:00 AM means 9:00 AM there wherever you look from. When that isn't this PC's time, the zone's short name (PST, CDT ...) is written next to it and the status bar shows both clocks. Tabs left on "Same as this PC" work exactly as before. Daylight saving follows Windows' rules for the zone.
- NEW: RECORDING STORAGE (File menu). One line per camera, asked from the camera itself: space used, space given, days of recordings kept, how old the newest recording is. MxScout also checks all cameras in the background (every 30 minutes; adjustable) and shows a red warning at the bottom of the window when a camera that records all the time has stopped recording, or keeps fewer days than you ask for.

## MxScout 1.22.4  (November 15, 2026)
- The red playback line at the top of a tile now shows the day of the week in front of the date (Sun 2026-11-15 19:31:30).

## MxScout 1.22.3  (November 15, 2026)
- FIXED: the date box in the playback bar. While a recording was playing, the box was set back to the playing time many times a second, so a date you picked was gone before you could click Go. The box now keeps what you chose until you go there.
- Picking a day in the drop-down calendar now jumps there right away; after typing a date or time, press Enter or click Go.
- NEW: a Stop button in the playback bar (and Stop in the Playback menu). It stops playing, leaves the picture where it is and sets the speed back to normal, so the next Play is plain 1x forwards. Pause is unchanged: it keeps the speed and direction.

## MxScout 1.22.1  (November 15, 2026)
- FIXED: playback via camera showed nothing on cameras whose factory IP address MxScout couldn't read (seen on an M25 with firmware MX-V4.7) - it never got as far as the recordings. It no longer needs that address at all.
- Playback via camera now asks the camera directly "which recording starts at this time?" - one small request, answered with the recording's number and exact start. An hour of timeline costs two such requests, and a recording's whole video comes in one request. Much less back-and-forth than before, which matters over a slow site connection.
- The timeline looks up several hours at once instead of one after the other.
- The recording-folder way (as MxControlCenter does it) is kept as the spare for cameras that don't answer the time question.
- Check Playback Via Camera now finishes by really doing it: it lists the recordings of an hour and loads one, and says how long that took.

## MxScout 1.22.0  (November 15, 2026)
- Playback VIA CAMERA now works the way MxControlCenter does it - including continuous recording. MxScout reads the camera's own recording folders through the camera's web port (the same folders that are on the file server), so every recorded minute shows on the timeline and plays, not just alarms. Nothing to set up: it needs only the camera's login, and works for cameras at remote sites.
- How it finds a moment: the camera has no list of which recording is when, so MxScout looks at a recording's time, sees whether that is too early or too late, and tries again closer - a handful of small requests. Times it has learned are remembered, so moving around the same day gets quicker. The first jump to a new day takes a few seconds.
- Each recording is fetched in pieces, three at a time. Over a slow site connection a minute of video can take several seconds to arrive.
- Cameras that don't publish their recording folders (for example recording only to internal memory) still use the camera's alarm list, as before.
- Check Playback Via Camera now also tests this: whether the folders are there, and which recording it finds for 30 minutes ago and 26 hours ago.

## MxScout 1.21.4  (November 15, 2026)
- FIXED (playback via camera, real cameras): MxScout now reads the camera's own answers correctly - the oldest and newest recording (it used to take the newest for both, so the timeline covered almost nothing) and the camera's list of recordings (each entry carries a small list of its own, which made MxScout skip every entry). Event recordings (alarms) now show on the timeline and play.
- Not done yet: footage a camera records CONTINUOUSLY between events doesn't show via the camera yet - the camera's list only names alarms. The two tools below are for working that out.
- NEW: right-click a camera > Record What MxControlCenter Asks This Camera. A recorder stands in for the camera on this PC (127.0.0.1 and the port shown); point MxControlCenter at it, play recordings back via camera, and every request it makes is listed, ready to copy. Everything is passed to the real camera unchanged; passwords are never written down; only this PC can reach it.
- Check Playback Via Camera asks the camera a few more questions (details of a finished recording, and which recording was running at a given time).

## MxScout 1.21.3  (November 15, 2026)
- NEW: right-click a camera > Check Playback Via Camera. When playback via the camera shows nothing, this asks the camera for its recordings step by step - the same requests Playback makes - and shows how the camera answers each one, with a plain-English result at the bottom. Copy Report copies it all (no passwords) to paste into a message.

## MxScout 1.21.2  (November 15, 2026)
- Via camera is now the default: every camera you add - local or remote - is set to Access recordings: Via camera. It works everywhere the live picture works, with nothing else to set up.
- Cameras you already have keep their setting. To switch them: select them in VIDEO SOURCES (Ctrl+A for the whole tab), right-click > Access Recordings > Via Camera. For a camera on your own network whose recording folder this PC can open, Default recording path is faster.

## MxScout 1.21.1  (November 15, 2026)
- Camera Properties now shows where recordings come from the way MxControlCenter does: a framed line "Access recordings: Via camera" (or Default recording path / Specific recording path) with a Change... button.
- Change... opens "Access Recordings of [camera]" with the three choices: Via camera; Default recording path (the camera's folder in your Recording Locations - it shows the folder it found); Specific recording path with Browse. A check box says what to do when a path can't be opened from this PC: go via the camera instead (the default), or show nothing.
- The right-click menu in VIDEO SOURCES uses the same words: Access Recordings > Via Camera / Default Recording Path / Recording Path Only.

## MxScout 1.21.0  (November 15, 2026)
- Cameras at remote sites now play their recordings back THROUGH THE CAMERA, automatically. A remote camera records to a file server at its own site, and no UNC path or mapped drive reaches that from this PC - so MxScout asks the camera for the recordings instead, over the same connection as the live picture. Cameras added with "At a remote site" (or by a public address / forwarded port) are set to Playback from: Through the camera when they are added.
- Remote cameras you added with an earlier version are switched over once, the first time this version starts. Anything you set by hand in Camera Properties is left alone.
- Adding remote cameras no longer asks "These cameras say they record to \\server\share - add it?" - that share can't be opened from here.
- NEW: right-click cameras in VIDEO SOURCES > Playback From > Through the Camera / Automatic / Recording Folder Only. Works on many cameras at once: select them with Ctrl or Shift (Ctrl+A for the whole tab). Takes effect right away.

## MxScout 1.20.0  (November 15, 2026)
- NEW: Scan for Cameras is now a step-by-step wizard, with the steps shown across the top and Back / Next at the bottom:
- NEW: Totals above the camera list - Found, Ready, Password needed, Different subnet, Problem, Already in MxScout, New and Ticked to add - counting up live while the scan runs. Click a total to select those cameras: for example click Password needed, then Set Password, to give them all their login in one go.
- Tick All New and Untick All buttons under the list. The Next button shows how many are ticked.
- Scanning again (or scanning the same site twice) refreshes the cameras already in the list instead of listing them twice, and keeps your ticks. Going Back never loses what was found.
- The scan no longer starts by itself when the window opens: step 1 shows what will be scanned first, and one click on Scan (or Enter) starts it.
- Pending Adoption uses the same window, starting at the list.

## MxScout 1.19.1  (November 15, 2026)
- Scan for Cameras: new "Log in with" boxes - User and Password - next to the scan button. Type the login your cameras use and MxScout tries it on every camera the scan finds, so they show up ready (green dot, name, model, preview) instead of "Password needed". Works for both kinds of scan and for Add by Address. Cameras with a different login still show Password needed - select them and click Set Password.
- At a remote site the login is remembered with the site (the password encrypted for your Windows account): picking the site under Saved sites fills in the address, the ports and the login.

## MxScout 1.19.0  (November 15, 2026)
- Scan for Cameras now asks one clear question at the top: Where are the cameras? - "On this network" or "At a remote site (another location, over the internet)". Choosing the remote site puts its boxes right in the window: Address, Ports from / to, Site name and your Saved sites. Example: address 203.0.113.10, ports 10000 to 10254, then click Scan Site (or press Enter). Every camera that answers is listed with its port, ready to tick and add. (The old Scan Remote Site button and its separate window are gone.)
- Paste shortcut: paste "203.0.113.10:10000-10254" or "203.0.113.10 10000 10254" into Address and the port boxes fill themselves in. The window shows how many ports will be tried.
- NEW: Add to tab (bottom of the Scan window). Choose which location tab the ticked cameras - and the new layout - go on, or pick "(new tab...)" to make one on the spot; a remote site's name is offered as the tab name, and a site whose name matches a tab picks that tab by itself. The main window switches to that tab when you close the scan.
- The Scan window opens the way you used it last, with your last site filled in. Sites are remembered when scanned - scanning one again later is pick it under Saved sites, click Scan Site.

## MxScout 1.18.0  (November 15, 2026)
- NEW: Location tabs. A row of tabs across the top of the window, one per location - a building, a store, a customer site, or anything else you want to keep apart. Each tab has its own cameras (VIDEO SOURCES) and its own LAYOUTS; click a tab and the left panel swaps to that location and the layout you had open there last comes back. Click [+] to add a tab.
- Your existing cameras and layouts are all on the first tab, called Main (double-click a tab to rename it). To split them up: add a tab, then drag cameras from VIDEO SOURCES or a layout from LAYOUTS onto it - or right-click them and choose Move to Tab. A layout takes its cameras along.
- Cameras you add (Scan for Cameras, Scan Remote Site, Add Camera by Address) land on the tab that is open.
- Each tab shows how many cameras it has, and a red dot when cameras at that location aren't answering - so you can see trouble at another location without switching to it.
- Right-click a tab to rename it, move it left or right, or delete it (drag tabs to reorder too). Deleting a tab never deletes cameras or layouts - they move to the tab next to it. Ctrl+Tab and Ctrl+Shift+Tab step through the tabs; Ctrl+T adds one.
- With Users and Rights on: adding, renaming and moving tabs needs the Edit Layouts right, and a user only sees the tabs that have cameras they are allowed to see.

## MxScout 1.17.0  (November 11, 2026)
- NEW: MxScout Setup can install for ALL USERS of a PC. The installer now asks who MxScout is for. "Just for me" is what it did before (your own Windows account, no administrator). "All users of this PC" installs in C:\Program Files\MxScout, where only an administrator can change the program - the usual way on business and shared PCs, and the one security software expects. Everyone who signs in gets the shortcuts; each person keeps their own cameras, layouts and settings.
- For RMM tools: MxScout-Setup.exe /S /ALLUSERS installs for the whole PC without any windows. Run by the SYSTEM account (as RMM agents do) it chooses All users by itself.
- Updating an all-users install: Update now downloads the new installer, checks it, and Windows asks for an administrator's permission to put it in. MxScout then restarts as you. Just-for-me installs and the portable MxScout.exe update themselves as before.
- An installed MxScout now has its video engine (ffmpeg.exe, used for MP4 export) as an ordinary file next to the program, instead of unpacking it the first time you export. The installer is about 10 MB smaller too.
- Switching from Just for me to All users removes the per-user copy, so there is only ever one MxScout. Your data is kept.

## MxScout 1.16.0  (November 11, 2026)
- NEW: Scan Remote Site (Scan for Cameras > Scan Remote Site...). Finds the cameras at another location that are reached through port forwarding: type the site's public IP address or DNS name and the range of ports its router forwards to the cameras - for example 198.51.100.20, ports 10000 to 10255. MxScout tries every port (16 at a time) and lists each MOBOTIX camera that answers, with its name, model and its own MAC address, ready to tick and add like any other camera. Sites are remembered, so scanning one again is a click.
- Cameras that share one address on different ports are kept strictly apart everywhere - in the list, when adding, in the settings history and in the safe-change checks. Video Sources shows address:port for them.

## MxScout 1.15.0  (November 10, 2026)
- NEW: MxScout now comes two ways - the same program either way:

## MxScout 1.14.2  (November 10, 2026)
- The File menu showed the Settings shortcut as "Ctrl+Oemcomma" (Windows' internal name for the comma key). It now reads Ctrl+, .

## MxScout 1.14.1  (November 10, 2026)
- FIX: no live sound - Sound Check showed "can't get sound: (401) Unauthorized". The sound connection logged in to the camera differently from the picture connection, and some MOBOTIX cameras refused it. It now logs in exactly like the picture does (and tries the camera's other login method by itself if needed).

## MxScout 1.14.0  (November 10, 2026)
- NEW: Users and Rights (File > Users and Rights), modeled on MxControlCenter. Off until you switch it on.
- American spelling throughout (color, center, gray).

## MxScout 1.13.1  (November 8, 2026)
- FIX: the Softbuttons panel could show only "Edit..." (an empty button list was kept instead of the starting set). The MxCC-style buttons now always appear until you save your own list.
- The Softbuttons editor is laid out properly: the list on the left shows each button as it looks (color and name), with Add / Remove / Up / Down underneath; on the right Name, Color (swatches + More...), Show on, What it does and only the fields that apply - no gaps - plus a "Looks like" preview, what it does, and Test.
- The line under the softbuttons says whether the camera's own softbuttons were found. Right-click it (or the Softbuttons bar) > Show What the Camera Has for Softbuttons... shows the camera's softbutton settings (passwords hidden) with Copy All - paste that to Dialsoft if your camera's own buttons don't appear, so MxScout can read its layout.

## MxScout 1.13.0  (November 8, 2026)
- Softbuttons now look and work like MxControlCenter's: one full-width button per row, colored like MxCC (color in the middle fading to white): Admin Menu, Setup Menu (open the camera's own menus, logged in), Arm & Record, Audio on, MxPEG on / off (red), LEDs Blink, Play Sound (yellow), Play Last Event, Event List (green), 1x Zoom, Zoom +, Zoom -, Center Pan (blue), Normal Image, Surround Image (180/360 cameras), plus Snapshot and Instant Replay. The camera's own softbuttons follow, marked •. More than nine scroll.
- The left panel's sections have MxCC-style title bars with a [-] / [+] box; click a bar to fold that section away or open it again.
- The Video Sources columns always fit the panel (no sideways scroll bar).

## MxScout 1.12.0  (November 8, 2026)
- NEW: SOFTBUTTONS section in the left panel (above PTZ) - colored one-click buttons for the active tile's camera, like the softbuttons down the left of a MOBOTIX camera's own Live page:

## MxScout 1.11.4  (November 8, 2026)
- The left panel's sections fold away: click the LAYOUTS, VIDEO SOURCES or PTZ bar (▾ open / ▸ folded) to minimize that section - the others get the room. Click again to open it. Remembered.

## MxScout 1.11.3  (November 8, 2026)
- FIX: no sound at all. Since 1.10.2, a camera's sound stopped for good once you had clicked another tile (or switched modes) - going back to it stayed silent, so after a few clicks no camera gave sound. Now sound comes back every time you click a tile, and there is never more than one sound connection per camera.

## MxScout 1.11.2  (November 8, 2026)
- Healing mode also learns the MAC address of cameras that were added by IP address and are behind a router (it asks the camera itself), so they too are found again and keep their place in every layout when their IP address changes.

## MxScout 1.11.1  (November 8, 2026)
- NEW: Home view. A blue ⌂ Home button appears in the top-right corner of any zoomed tile (zoomed In MxScout, or the camera's own vPTZ moved by MxScout) - one click puts it back to the camera's normal full picture (1x, centered). Also: the ⌂ Home button on the PTZ panel (was "1x"), right-click a tile > Return to Home View, or press the Home key for the active tile.
- Updates: each version now downloads from its own address, and MxScout tries up to 3 times if a download comes back the wrong size (the update server can briefly hand out the previous version right after a release - that caused "the download is the wrong size").

## MxScout 1.11.0  (November 8, 2026)
- NEW: PTZ panel, docked in the lower left under Video Sources (like MxControlCenter). It works on the active tile (click a tile):

## MxScout 1.10.2  (November 8, 2026)
- FIX attempts for sound going silent:
- NEW: Help > Sound Check (also under Playback). Shows live where the sound stops - no sound device, muted, no tile selected, camera not sending sound, or sound arriving - with a Play Test Beep button and Reconnect Sound Device.

## MxScout 1.10.1  (November 8, 2026)
- Two clear restart choices everywhere: right-click a camera > Save Settings and Restart Camera... (saves the settings permanently, then restarts - the usual choice) or Restart Camera... (just restarts; unsaved settings are lost). Camera Settings has Save & Restart and Restart buttons, and Camera Actions uses the same names. Each shows its steps in the progress window until the camera is back.
- FIX: in Camera Settings the Apply Changes button could be pushed off the edge of the window by the new buttons. Apply / Undo now have their own row and are always visible.

## MxScout 1.10.0  (November 8, 2026)
- NEW: Restart Camera... right on a camera's right-click menu, and a Restart Camera button in Camera Settings (asks whether to store the settings first). Camera Actions > Store Settings and Reboot is still there too.
- NEW: Progress for every change. Saving settings, Restore, Store, Restart and Set Network Address open a window listing each step in order - safety check, backup, send, read back, store, restart, "waiting for the camera to come back... 34 s", backup afterwards - each with a spinner while it runs, a green tick when done or a red cross with the reason, and how long it took. It closes itself 3 seconds after success (untick the box to keep it open); after a problem it stays open.
- NEW: Configuration repository - every camera's settings history, kept automatically in MxScout's own data folder (%AppData%\Dialsoft\MxScout\Config Repository; Settings > Start-up can move it, e.g. to a NAS). A version is saved before and after every change MxScout makes, when a camera is added, and by a daily check of every camera - which also catches changes made in the camera's own web pages (marked "changed outside MxScout", with a note in the status bar). Only real changes become new versions. Right-click a camera > Configuration History (or History... in Camera Settings) shows each version and exactly which settings changed, compares with the camera now, saves a version as .cfg, or restores it. Backups made by older versions are brought in automatically.

## MxScout 1.9.0  (November 8, 2026)
- NEW: Set Network Address (Scan for Cameras). Give a camera an IP address on your network - e.g. a new camera still on its factory 10.x address, listed as "Different subnet". Select it and click Set Network Address...: MxScout briefly adds a matching address to this PC (Windows asks for permission once), saves a backup of all the camera's settings, shows you exactly what it will change and asks, writes the new address, restarts the camera and waits for it at the new address. The extra PC address is removed again straight away. Find a Free One suggests an unused address.
- NEW: Healing mode (Settings > Start-up, on). When a camera stops answering, MxScout hunts for it by its MAC address - this PC's network table, Bonjour and a quick sweep - right away, then after 30 s, 2 min and every 5 min. Found at a new IP (e.g. the router gave it another one): the camera is updated and reconnects by itself; the status bar says what happened. Found on a different subnet: the tile says so. MxScout also learns the MAC of cameras added by IP while they're online.
- Each tile's name bar now shows the camera's IP address next to its name.
- NEW: Camera Actions > Store Settings and Reboot... - makes the camera's current settings permanent and restarts it (backup taken first). Store Current Settings Permanently and Reboot Camera are still there on their own.
- NEW: Safe-change checks. Before any change to a camera (Camera Settings, Restore, Store, Reboot, Set Network Address) MxScout:

## MxScout 1.8.1  (November 8, 2026)
- FIX: live sound cut in and out once a second. The camera sends its sound in bursts of about a second, and MxScout's sound queue held less than that, so part of every burst was lost. Sound is now collected and played out evenly (about a second behind the picture) and the sound queue holds 3 seconds. Measured: 8 seconds of sound in 8 seconds, no gaps.

## MxScout 1.8.0  (November 8, 2026)
- NEW: Sound. You hear the camera of the active tile (the one you clicked) - its name bar shows a speaker:

## MxScout 1.7.2  (November 8, 2026)
- Tiles in playback stand out: a deep red name bar reading PLAYBACK with the recording's date and time, and a red video-tape icon in the top-right corner of the picture (like MOBOTIX software). Live tiles keep the dark gray bar with the red LIVE badge.
- The play-control tooltips also open when the mouse enters a button (more reliable on some Windows setups).
- MxScout now checks for updates every 30 minutes (was every 6 hours) and shows its version in the window title.

## MxScout 1.7.1  (November 8, 2026)
- FIX: the play controls had no tooltips. Their tooltips are now drawn by MxScout itself, just above the button the mouse is on, instead of by the Windows tooltip control (which first blinked there and then didn't appear at the bottom of the window). They never take the focus or the clicks, and close when you move away, switch programs or move the window.
- Tooltips on the play controls describe the per-tile playback correctly (they still said all cameras play in sync).

## MxScout 1.7.0  (November 8, 2026)
- CHANGED: Playback is now per tile. Playback (F6) puts only the SELECTED tiles into playback - every other tile keeps showing live video. Live (F5) puts the selected tiles back to live. Each tile's name bar says LIVE or PLAYBACK, and the status bar says how many tiles are playing back. The play controls appear while any tile is in playback; All Live (on the play controls) puts every tile back to live. Recordings-only sources (folders, .mxg clips) are always in playback.
- The play controls fit on smaller and 150%-scaled screens again (Export and All Live were being pushed into the overflow arrow).

## MxScout 1.6.0  (November 8, 2026)
- CHANGED: in Playback the play controls and the timeline now move only the SELECTED tiles (yellow frame) - not every tile. Click a tile to control just that one; Ctrl+click to add or remove tiles; Ctrl+A selects them all. The other tiles stay frozen on their own moment, so you can compare different times side by side. Clicking a tile jumps the timeline to that tile's moment; tiles you add with Ctrl+click join the moment the selection is on.
- NEW: Link All switch on the play controls - every tile follows one shared timeline again (like MOBOTIX MxControlCenter).

## MxScout 1.5.4  (November 8, 2026)
- FIX: fast forward and rewind at 16x and above showed "No preview available". At those speeds MxScout used to show each recorded minute's small preview picture (INFO.jpg), which many cameras fill with that placeholder. It now shows the real video, smaller and skipping frames so it keeps up. Placeholder pictures are ignored everywhere (Add Recordings preview, Live-mode stills too).

## MxScout 1.5.3  (November 8, 2026)
- FASTER PLAYBACK of big cameras. Measured on a 6-megapixel recording: a large single-camera tile went from about 6 to the full 8 frames a second (150 ms of work per frame down to 20). MOBOTIX frames usually change only a small part of the picture; MxScout now only recolors the parts that changed instead of all 6 million pixels, and on a big tile decodes at half size when that's close to the tile's size.
- Recordings on a NAS load faster: the pieces of each recorded minute are now read several at a time instead of one after another.
- FIX: tooltips on the play controls no longer blink. That bar sits at the bottom of the window, where Windows had no room to show the tooltip below the mouse and put it on top of the pointer instead. Those tooltips now open above the controls.
- View > Show Technical Info on Tiles now also works in Playback: where the recording comes from, how long it took to read, decode time and frames per second - handy to tell a slow network from a slow PC.

## MxScout 1.5.2  (November 8, 2026)
- FIX: scrubbing the timeline. The timeline showed a whole hour, so a short recording was only a few pixels wide and the slightest drag ran off it into empty time (black picture). Now:

## MxScout 1.5.1  (November 8, 2026)
- Scrubbing: dragging the timeline now shows the real moving video, frame by frame, instead of one still picture per minute (and .mxg clips now show pictures while dragging too). It sharpens to full quality the moment you let go.
- Much faster playback: the MxPEG decoder uses the fast libjpeg method to rebuild pictures, decodes straight to the tile's size (a grid tile never needs all 3-6 megapixels), and keeps bookmarks inside each recording so jumping to any moment is quick - in tests jumping inside a recording went from about half a second to 10-30 milliseconds.
- FIX: tooltips no longer blink. The status bar clock, the playback time and the Pending Adoption button were re-arranging their bars every second or so, which made any tooltip on them flicker; the camera list no longer rebuilds itself just to update online dots.

## MxScout 1.5.0  (November 8, 2026)
- NEW: Recording folders are added automatically. Every camera folder in your recording locations shows up in Video Sources by itself: a folder that belongs to one of your cameras is linked to that camera, and the rest (old, replaced or not-yet-added cameras) are added as recordings with a film icon. Add the camera later and its recordings entry merges into it - layouts follow. Removed folders stay removed (Settings > Recordings > Bring Back Removed Recording Folders). Can be switched off in Settings > Recordings.
- NEW: Playback through the camera. When this PC can't open a camera's recording folder - you're on another network, connected only to the camera, or no recording location is set up - the camera itself fetches its recordings from its file server or SD card and sends them over, like MOBOTIX's own software does. Timeline, speeds, Instant Replay and MP4/MXG export all work the same.
- Camera Properties > Playback from: Automatic (folder, else through the camera), Recording folder only, or Through the camera only.
- Camera Logs has a Recordings List tab showing what the camera reports it has recorded.

## MxScout 1.4.1  (November 8, 2026)
- Recording locations set once in Settings now fill in every camera's Recordings folder by themselves - shown in gray in Camera Properties. No more typing it per camera. Click Automatic to go back to this after picking a folder by hand.
- Finds camera folders up to 3 levels inside a recording location, so pointing it at the whole NAS share works.
- Matches cameras more ways: factory IP from the MAC, the camera's IP or name in the folder's .erdinfo, a folder named after the camera's IP, or the camera's name.

## MxScout 1.4.0  (November 8, 2026)
- NEW: Add Recordings, in Scan for Cameras. Add MOBOTIX recording folders or .mxg clip files as video sources, with no live camera needed. Pick a camera's folder (like 10_12_154_52), the share the cameras record to (each camera folder inside becomes a source), a folder of .mxg clips, or individual .mxg files - or just drag them from Windows Explorer onto the list. They show with a film icon, a preview picture and the time they were recorded; tick them and add them to Video Sources or a new layout like any camera.
- Recordings play in Playback with the timeline, speeds, Instant Replay and export to MP4/MXG. Showing only recordings switches to Playback by itself and jumps to their newest recording. Clips are placed on the timeline at the time the camera recorded them.
- Nothing is copied or changed - MxScout reads the files where they are. Right-click a recording > Show Files in Explorer.
- Very short recordings are now always visible on the timeline.

## MxScout 1.3.3  (November 8, 2026)
- CHANGED: Open Camera Interface now opens the camera at its own address (for example http://192.168.1.127). Your browser asks for the camera's login the first time - let it remember it. The "Open in Camera Interface" button in Camera Logs does the same.
- The no-password option is still there as "Open Camera Interface (auto login through MxScout)" for when you want it.

## MxScout 1.3.2  (November 7, 2026)
- FIX: Open Camera Interface (logged in) could drop you out of the logged-in view when the camera's pages or redirects pointed at the camera's own address. MxScout now keeps every page, link and redirect going through its login relay. (The address your browser shows, like 127.0.0.1:61184, is MxScout on your own PC passing you to the camera - that's normal.)
- NEW: Open Camera Interface (camera's own address) - opens the camera the normal way at its real address; the browser asks for the login.

## MxScout 1.3.1  (November 7, 2026)
- Camera Logs reads the camera's System Messages properly: a table with date, time, service, program and message, colored like the camera colors them, and a summary at the top of every problem with a plain-English "What it means" - for example when the camera can't reach the file server it records to.

## MxScout 1.3.0  (November 7, 2026)
- NEW: Camera Events - right-click a camera. Browse the events (alarms) the camera itself has stored, newest first, as thumbnails with date and time. Click one for the big alarm picture and its details, Play the whole event, or save it as MP4 or MXG. Works straight from the camera, with no file server needed.
- NEW: Camera Actions - right-click a camera: Find This Camera (blinks its LEDs for 10 seconds), Speak IP Address, Read Temperature, LEDs and infrared lights on/off, Acknowledge Error, Sync Clock Now, Test Recording Server, Store Settings, Delete System Messages and Reboot (the last two ask first). Plus Save Support Report - the file MOBOTIX support asks for.
- NEW: View Mode for 180/360 degree cameras (Q, D, C, i models): Panorama, Double Panorama, Surround (4 views), Panorama + Focus, Corrected and Picture-in-Picture. The camera renders the view itself, so it looks exactly like MOBOTIX's own software. Remembered per camera.
- Camera Survey reads the camera's settings list correctly.

## MxScout 1.2.0  (November 7, 2026)
- NEW: Adoption, like UniFi. MxScout keeps watching your network (every 3 seconds, plus a full sweep every minute) and lists MOBOTIX cameras it doesn't manage yet - brand-new ones, or ones removed from MxScout - under the yellow "Pending Adoption" button. Adopt them in one click (set the password first if they need one) or Ignore them. Adopted cameras that get a new IP address are followed automatically, and Video Sources shows a green/red Online dot for every camera.
- NEW: Open Camera Interface (logged in) - right-click any camera: its complete web interface opens in your browser already logged in with the login MxScout has. No password to type, every camera feature within reach.
- NEW: Camera Settings - right-click a camera. Every settings section the camera has, as a proper form built from the camera's own descriptions: drop-downs with the camera's own labels, number boxes with the allowed range, and the camera's explanation as the tooltip. Changed fields turn yellow. Apply shows the exact list of changes, saves a backup of the camera's whole configuration first, sends the changes, checks the camera really took them, saves them permanently and tells you if the camera needs a restart.
- NEW: Download Configuration / Restore Configuration (complete camera configuration files), with automatic backups before every change and when a camera is adopted.
- NEW: Camera Logs - right-click a camera: system messages, camera information and the web server log, errors in red and warnings in amber, refreshing every 10 seconds if you like; save to a file or open the page in the camera's interface.

## MxScout 1.1.2  (November 7, 2026)
- Camera Survey (Help menu) now collects everything needed for the coming Camera Settings and Camera Logs windows: the camera's full configuration, every settings section with its labels and choices, and its log/information pages. Read-only - it never changes anything on the camera - and passwords are shown as ***.

## MxScout 1.1.1  (November 7, 2026)
- FIXED: on screens with Windows display scaling (125%, 150%...) the camera picture was drawn too big, cutting off the camera's own text along the edges (name and date at the top, VM/REC status at the bottom). The whole picture now shows.
- The camera-name bar now sits ABOVE the picture instead of over it, so it never hides the camera's own text.

## MxScout 1.1.0  (November 7, 2026)
- NEW: Automatic updates. MxScout checks for a new version when it starts and every 6 hours. When one is ready, a yellow bar appears at the top: click "Update now" and MxScout downloads it, checks it's genuine (size, checksum and version), swaps itself and restarts - your cameras, layouts and settings stay exactly as they were.
- NEW: Help > Check for Updates Now, and Help > What's New (this list).
- You can switch automatic checking off in Settings > Start-up (takes effect immediately).

## MxScout 1.0.1  (November 7, 2026)
- FIXED: boxes and text overlapping on laptops running Windows display scaling at 125%, 150% or 200%. Every window, list column, icon and gap now grows with your display setting.
- FASTER: camera pictures are shrunk to tile size in the background, so the window stays quick with many cameras.
- The navigator panel remembers its width correctly at any display scaling.

## MxScout 1.0.0  (November 7, 2026)
- First release: a video management program for MOBOTIX cameras, laid out like MxControlCenter.
- Scan for Cameras: pick your network(s); cameras appear with status dot, name, IP, MAC, model, firmware, and whether MxScout already knows them; live preview once the password is set; add to Video Sources or straight into a new layout.
- Layouts tree with folders, Video Sources list, drag-and-drop onto the grid, Auto grid or fixed grids, yellow frame on the active camera, full screen, snapshots.
- Live video that automatically uses less network on big grids.
- Playback straight from the cameras' file-server (SMB/CIFS) recordings: all cameras in sync on one timeline, reverse, fast-forward up to 128x, frame-by-frame, instant replay.
- Export to MP4 (YouTube, email, phones) or the original MOBOTIX .MXG evidence copy.
