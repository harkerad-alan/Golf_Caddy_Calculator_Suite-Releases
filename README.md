Golf Caddy Calculator Suite
A caddy for GSPro golf simulator players. It reads the shot in front of you — distance, elevation, wind, lie and green — and tells you how far the shot plays like, which club to hit, and how hard to putt.
Current version: 4.2.2 (build 2026-12-11 23:45)
Download the installer from the Releases page: `GCC\_Suite\_Setup.exe`.
> This repository holds the installer downloads only. Golf Caddy Calculator is not affiliated with or endorsed by GSPro.
---
What's in the installer
You choose which programs to install. They all go into one folder and share their settings.
⛳ Golf Caddy Calculator (the Caddy)
The main program. While you play in GSPro it:
gives the To Flag and Plays Like distances, adjusted for elevation, wind, lie (rough, sand, slope), altitude and course firmness
recommends a carry and rollout, with the club and a +/- % on the club either side, based on your own bag
on the green, gives the putt as an adjusted distance, ball speed (MPH) or your favourite stimp, with a green read (slope and aim point)
shows everything in its main window, in pop-out windows you can place anywhere, and on other devices on your network
handles multiple players, including remote players in online rounds, and keeps a shot log
listens for voice commands with a wake word you choose ("Caddy, …")
It uses GSPro's live data feed for most of the numbers, and reads only a few small areas of the GSPro screen for the rest. Those areas are found automatically the first time you play (see First start).
Tools that come with the Caddy:
Tool	What it's for
Bag Mapper	Set up each player's bag: carry and rollout for every club, putting preferences, units. The Caddy's club advice comes from this. A Default player is included.
Bag Capture	Helps capture your club distances to fill in Bag Mapper.
Calibration Tool	Check or adjust the screen areas the Caddy reads (normally found automatically).
Report Tool / Report Viewer	Send a report when an adjustment looks wrong, and review saved reports.
🏁 Stimp Meter
Builds your own putting chart: how far a putt rolls at each green speed, so the Caddy's putting numbers match how you putt.
📱 Dashboard Central
A control page for your phone or tablet. Connect to the same network and open the address it shows when it starts. It can show the Caddy's numbers and offers optional video / YouTube features (you're asked to acknowledge their notices before using them).
🪟 Popup Plus
Shows windows and overlays on top of GSPro and can react to text on the screen.
Always installed
Install File Converter: brings your settings over from an earlier version
the User Manual, the EULA, and the shared data files
Tesseract OCR, used to read text on the screen
---
Requirements
Windows 10 or 11, 64-bit
GSPro, with its data feed available on this PC (the Caddy connects to it automatically)
A launch monitor connected to GSPro, as usual
About 1.5 GB of disk space
If GSPro is set to run as administrator, the installer can set the suite's shortcuts to start the same way without a Windows prompt each time (an option on one of the install pages).
---
Install
Download `GCC\_Suite\_Setup.exe` from the latest release.
Run it. If Windows SmartScreen says it doesn't recognise the app, click More info → Run anyway.
Choose the programs you want, and whether you'd like a GCC Suite folder on the Desktop.
If you had an earlier version, pick it on the Migrate OLD Data page to keep your bags and settings.
Finish.
First start
Start GSPro and begin a round.
Start Golf Caddy Calculator.
The Caddy finds GSPro's screen areas by itself and shows a results window with a picture of each. Click Confirm. If something isn't right, click Rescan, or Manual adjustment to open the Calibration Tool.
Set up your bag in Bag Mapper (or use the Default player to start).
The Caddy remembers the screen areas for each screen size. If you change GSPro's resolution, it finds them again and asks you to confirm.
Updating
Install the new version over the old one, in the same folder. Your bags and settings are kept.
Uninstall
Windows Settings → Apps → Golf Caddy Calculator Suite → Uninstall, or Uninstall in the Start Menu folder.
---
Privacy
Everything runs on your own PC. The Caddy reads GSPro's local data feed and, read-only, a few of GSPro's own files (your GSPro bag and course files). It never changes GSPro's files and sends nothing over the internet. Dashboard Central is only reachable on your own home network.
Licence
Free to use under the End User Licence Agreement included with the installer (`EULA.rtf`). The source code is not published.
Support
Problems or ideas: open an Issue on this page. For a wrong adjustment, use Report Adj. Issue in the Caddy and attach the report, or press Debug and attach the debug zip it creates.
---
Version history
4.2.2
Uses GSPro's live data feed for distance, elevation, wind, lie angle and course conditions
Screen areas are found automatically, with a confirmation window, and found again when the screen size changes

{\rtf1\ansi\ansicpg1252\deff0\nouicompat\deflang1033{\fonttbl{\f0\fnil\fcharset0 Calibri;}}
{\*\generator Riched20 10.0.19041}\viewkind4\uc1 
\pard\sa200\sl276\slmult1\f0\fs22\lang9 END USER LICENSE AGREEMENT\par
\par
This is the End User License Agreement for Golf Club Calculator V1.0.\par
\par
By installing this software, you agree to the terms and conditions.\par
\par
1. This software is provided "as-is" without any warranty.\par
2. You may use this software for personal use only.\par
3. You may not redistribute this software without permission.\par

Remembers where each player's ball stopped, for the right lie on every shot, including online players; re-tees after OB are recognised
New carry-first recommendation: carry and rollout to finish near the flag, with the club and a +/- %
Putting shows MPH and "@ stimp" alongside the adjusted distance
Voice commands with your own wake word, plus "Caddy Stop Listening" / "Caddy Start Listening"
Scores tracked for every player
The score card scan is retired (the course comes from GSPro's feed)
