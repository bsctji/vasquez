# Changelog

From v0.9.0 on, versions are numbered [major.minor.patch](https://semver.org): new features raise the middle number, fixes raise the last one.

## v0.27.0

- New on Home: Share code. It turns your settings into one short line to paste in a chat, such as VQZ-20GB-WFF9-QNY4-5NJ3.
- Paste a friend's code in the same window. You see what it changes first, and your own settings are backed up before anything is applied.
- The code holds the settings itself, so it needs no account and no server. It carries the power plan, CPU cores, Timer, FPS limit and Record fights.
- The FPS limit is only used on a PC with the same CPU and graphics card. Background apps aren't in the code.
- A mistyped or cut code is refused and changes nothing.
- A Thai manual with pictures is on the GitHub page.

## v0.26.0

- New on Benchmark: Test. Name the places you test in and put them in order. Each round you record takes the next place, and only rounds from the same place are compared.
- Rounds with different mods in FiveM's folder are never compared with each other. Mods that a server sends can't be seen.
- A dot for each round shows how much your results swing, and each place gets its own answer.
- Switch the power plan and the Timer on that page, also while FiveM runs. A round in which a setting changed isn't saved.
- Real fights have a side of their own, with your last six. They no longer decide whether a setting helps, and test rounds don't change your FPS limit.

## v0.25.1

- Fixed: when one part of Undo all failed, or you declined a Windows permission, the parts after it were skipped. Now each part runs on its own.
- If something is left, a list shows what worked and what didn't. Press Undo all again to retry only what is left.

## v0.25.0

- New on Network: Auto-Tuning. Tweak packs often turn this Windows setting off, which makes downloads slow. Vasquez finds it and turns it back on. It doesn't change your ping.
- Undo, Undo all and Backups cover it, and Self-check lists it under Old tweaks.
- New on Network: Load test. It compares your ping on an idle line, while downloading and while uploading, then says whether the delay comes from your Wi-Fi or cable, your internet line or the server, and whether QoS is worth a try.
- The load test fills your line for about 14 seconds and uses real data, up to 2 GB on a 1 Gbps line. It asks first.

## v0.24.0

- New: a notice along the bottom of every page when your PC needs a restart, for the Timer or for Windows Update.
- Restart now asks first, and doesn't restart while FiveM is open. Windows still warns you about unsaved work.
- Later hides the notice until you open Vasquez again, unless something new needs a restart.

## v0.23.1

- New logo: an owl in black and red, for the program icon and the top left of the menu.

## v0.23.0

- This PC now names the brand and model of each part: graphics card, RAM, motherboard, screen, drive with FiveM and network card.
- RAM also shows its part number, the number of sticks and the rated CL, when the part number gives it. This is what the RAM is sold as, not a live reading.
- New: your Windows version, with the name of a custom Windows such as AtlasOS, ReviOS or Ghost Spectre when it left its name behind.
- What can't be read for sure is left out.

## v0.22.0

- New: a Test builds switch. Press the version number at the top left to find it. It is off unless you turn it on.
- With it on, Vasquez also offers versions that aren't out for everyone yet. You still get every normal version.
- Turned off again, you keep the version you have until a newer one is out for everyone.

## v0.21.0

- Backups now keep everything you set in Vasquez, not only the graphics: power plan, cores, background apps, timer, FPS limit, recording, graphics, ReShade, LAN power saving, QoS, Windows fixes, theme and server address.
- Restore shows what will change first, and backs up what you have now.
- New: Delete, for each backup in the list. The original can't be deleted, because it can't be made again.
- A backup is also made before Set up for me, Import and Undo all.
- Backups from older versions still work. They hold graphics only.
- Fixed: Benchmark said "Your FPS limit holds it back" for fights that ran faster than the limit. It now says what really held FPS back, and that the limit wasn't working.
- Those fights count as real speed again, so the FPS limit page uses them too.

v0.20.3 was a test build. Everything in it is part of v0.21.0.

## v0.20.2

- New words at the top of Home: "Locked in." and, while you play, "In the zone."

v0.20.0 and v0.20.1 were test builds. Everything in them is part of v0.20.2.

## v0.20.1

- Home no longer counts the settings that are on. The line under the title only shows when nothing is on yet, and while you play.

## v0.20.0

- New in Play setup: a list of the power plans on this PC. Pick any of them for FiveM, and yours comes back when the game closes.
- The plan that fits this PC is marked Recommended. Plans known to slow games down say why.
- Set up for me picks the recommended plan, and keeps a plan you chose yourself unless it is known to slow games down.
- The FiveM plan leaves core parking to Windows on CPUs with fast and small cores.

## v0.19.0

- New in Benchmark: Reset. It clears every recorded fight so you can start over, and asks first.
- The old fights are backed up on this PC. Undo reset brings them back, together with any fight you recorded since.
- The FPS limit page and the advice on Home start counting again too. The limit you use now stays.
- 0.08v shows this version as 0.17v, because it only knows the old numbers.

v0.16.0 to v0.18.0 were test builds. Everything in them is part of v0.19.0.

## v0.18.0

- New PC care page. It checks this PC and says what to take care of: startup programs, drive space, the graphics driver's age, the power plan, Windows Update, the last restart and the clock. What needs care comes first, and the menu shows how many things there are.
- It lists the programs that open with Windows, how much memory each uses now, and whether you need it: Not needed, Your choice or Keep, each with a reason.
- It only looks. The buttons open Windows' own pages, or your graphics card maker's driver page.

## v0.17.1

- New FPS limit page. Your recorded fights show as a line with the limit across it. Fights that dropped below the limit get an orange dot.
- Pick a limit directly, from No limit to 280 FPS. The one that suits your fights is marked Suggested, and limits above what your screen needs are left out.
- The page says what the NVIDIA driver really has now, and when you need to press Apply.
- The letter grades F to S are gone.

## v0.16.0

- New in Self-check: Old tweaks. It looks for six values that tweak packs leave behind and that can slow a PC down: GPU preemption, NVIDIA clocks, CPU idle, the Windows clock, the network limit and sound priority.
- It only looks. Vasquez doesn't change or remove any of them. Copy result includes what it found.

## v0.15.0

- The Graphics page and its levels are gone. Set up for me, Import and Undo all no longer change graphics you set yourself.
- New in Play setup: Use Vasquez's graphics. Light settings made for FPS, off by default. Turning it off brings your own graphics back. Your resolution, screen mode and VSync stay.
- If you used a graphics level before, it stays as it is. Undo all or the Backups page brings back your original.
- The menu has new groups. Set up: Play setup, ReShade, FPS limit, Timer. Test: Benchmark, Network, Self-check. Care: Tools, Backups.
- Home has a Record fights switch in place of Graphics.
- The outline around the chosen menu row is no longer cut off.
- 0.08v shows this version as 0.16v, because it only knows the old numbers.

v0.14.2 was a test build. Everything in it is part of v0.15.0.

## v0.14.1

- Timer now shows two numbers side by side: the timer Windows is using right now, and how long a 1 ms wait really takes. Each says what is normal.
- It warns you if Windows isn't using the setting you picked, and tells you if your PC was already precise with the timer off.
- 0.08v shows this version as 0.14v, because it only knows the old numbers.

## v0.14.0

- New ReShade page. One press downloads ReShade 6.4.1 from reshade.me with the standard and SweetFX effects, puts it into FiveM and accepts FiveM's crash warning for your PC.
- If you already have another ReShade, it is kept. Remove and Undo all bring it back. Your presets and ReShade settings stay.
- 0.08v shows this version as 0.13v, because it only knows the old numbers.

## v0.13.1

- See causes shows the highest CPU, RAM, graphics memory and drive use of the fight, and says what couldn't be read.
- Before and after shows the fights you already have, even before you press Set up for me.
- Above 300 FPS, a graphics card that never rests is no longer called balanced with the CPU.
- 0.08v shows this version as 0.12v, because it only knows the old numbers.

## v0.13.0

- New Tools page. The mouse test shows how often your mouse reports. FiveM loses FPS with 4000 and 8000 Hz mice.
- Clean the files FiveM keeps from servers. It frees space, it doesn't add FPS.
- See if Windows' memory integrity is on, and what it costs.
- Benchmark now records what was busy at each stutter: apps, the drive, RAM, graphics memory or the card. Press See causes.
- Self-check shows the mouse and memory integrity too.
- 0.08v shows this version as 0.11v, because it only knows the old numbers.

## v0.12.1

- New look for every page, with a grouped menu and color icons. Overview is now called Home.
- Sharper text, drawn the way Windows draws its own.
- New logo: five FPS bars that form a V.
- Click your graphics card on Home to see your PC's parts.
- The first start switches dark themes to the new gray and blue one. You can switch back at the bottom left.
- 0.08v shows this version as 0.10v, because it only knows the old numbers.

## v0.11.0

- Benchmark says what holds FPS back: the CPU, the graphics card, your FPS limit or the screen.
- Before and after: once you use Set up for me or Import, Benchmark compares your fights from before and after. If it got slower, Undo all is right there.
- Graphics levels now fit the speed of the card and the size of the screen, not only its memory. An old 8 GB card no longer gets Strong.
- After three fights, Vasquez suggests a lighter level when the graphics card can't keep up.
- If you already use a level Vasquez picked, it stays.
- 0.08v shows this version as 0.09v, because it only knows the old numbers.

v0.9.0 to v0.10.1 were test builds. Everything in them is part of v0.11.0.

## v0.10.1

- Removed the rock artwork. Play setup is now laid out like Overview.

## v0.10.0

- Set up for me: picks what fits your PC, shows every change first, then applies it in one go.
- A summary after setup and import: what was done, what was skipped and why.
- Self-check has a Windows side: Game Mode, background recording, windowed games, screen and RAM speed, drive space, LAN speed and battery. Three of them can be fixed in the app and undone again.
- New Overview layout, and a fourth theme called Midnight.

## v0.9.0

- New Backups page: go back to your graphics from any earlier date, or back them up yourself. What you had is always kept first.
- New QoS option on the Network page, off by default. It marks FiveM's traffic as urgent and helps only if your router sorts traffic.
- Self-check also covers QoS, and Undo all removes it.
- New version numbers.

## 0.08v

- Vasquez finds and installs new versions itself, and can go back to the version before.
- A new version that doesn't open is undone automatically.

## 0.07v

- New Overview page with your PC, on and off switches and things to look at.
- Three themes and a clearer font.
