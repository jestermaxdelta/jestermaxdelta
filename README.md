<img src="banner.png" width="100%" alt="jestermaxdelta and a pixel cat in a jester hat at sunset">

I make Windows apps and tools for Roblox. Everything on this page is free. I also make Discord bots and video tools, but those aren't public.

## Windows apps

### [Compurr](https://github.com/jestermaxdelta/licompress)

A file compression app for Windows, built in Rust. It does the same job as making a ZIP, but the result is smaller. You drop files on a little cat that sits on your desktop, and it packs them into one file. Drop that file back on the cat and you get your files back, exactly as they were.

- 212 MB of test files came out at **45 MB**. The ZIP that Windows makes was 68 MB.
- That took 26 seconds, against 8 for Windows. The fast mode took **0.8 seconds** and still came out a bit smaller than the ZIP.
- It's a 3 MB download with nothing to install.

Anyone you send a packed file to needs Compurr to open it.

**[Download Compurr](https://github.com/jestermaxdelta/licompress/releases/download/v0.1.0/Compurr-0.1.0-windows-x64.zip)** for Windows 11 · [All test results](https://github.com/jestermaxdelta/licompress#results)

### [Kiln](https://github.com/jestermaxdelta/kiln-windows-optimizer)

An app that cleans up Windows settings, built in Python. It turns off things like ads, tips, animations and background recording, so you don't have to dig through menus to find them all.

- It starts you off with a checklist of **12 changes**. Untick anything you want to keep.
- You see every change before it happens, and you can put the settings back later.
- It can measure your PC before and after, so you can check if it helped.

It can also delete Store apps and old files. Those don't come back.

**[Download Kiln](https://github.com/jestermaxdelta/kiln-windows-optimizer/releases/download/v2.3.1/Kiln-2.3.1-win-x64.zip)** (43 MB)

### [Hyper-V Off Tool](https://github.com/jestermaxdelta/hyper-v-off-tool)

Hyper-V is the part of Windows that runs virtual machines. While it's on, other programs that do the same job, like VirtualBox and VMware, can have trouble running. This app, built in PowerShell, turns it off completely.

- It makes a restore point before it changes anything.
- Your PC restarts up to two times, then the app checks that it worked.

**Read the page before you use it.** It makes Windows less secure, it removes your PIN, and there is no undo button.

**[Download Hyper-V Off Tool](https://github.com/jestermaxdelta/hyper-v-off-tool/releases/download/v1.0.2/HyperV-Off-Tool-v1.0.2.zip)** · [How to turn Hyper-V back on](https://github.com/jestermaxdelta/hyper-v-off-tool#turn-it-back-on)

## Roblox tools

### [Game Dumper](https://github.com/jestermaxdelta/Roblox-Game-Dumper)

A script that saves a Roblox game to your PC as text files, so you can see how it was made. You get the objects, the scripts that run on your side, and the ids of pictures and sounds. Use it to find the script behind a button, or to see what changed after an update.

- It saved a game with 71,721 objects in **8.3 seconds**.
- It can't save the code that runs on the game's server, because your PC never gets it.

**[Get Game Dumper](https://github.com/jestermaxdelta/Roblox-Game-Dumper#set-it-up)** · [More times](https://github.com/jestermaxdelta/Roblox-Game-Dumper#how-long-it-takes)

### [Script Builder](https://github.com/jestermaxdelta/roblox-script-builder)

An add-on for Claude Code, the AI coding tool. Give it a game you saved with Game Dumper, and it writes a script that plays that game for you. The script farms, buys upgrades and rejoins if you get disconnected.

- The first version for a real game took **about 17 minutes**.
- That script passed its tests on a PC, but nobody has played it in the live game yet.

**[Install Script Builder](https://github.com/jestermaxdelta/roblox-script-builder#install)**

> Game Dumper and Script Builder both need an executor, a program that runs your own scripts inside Roblox. Roblox doesn't allow those, so using one can get your account banned.

### [Lua Script Obfuscator](https://github.com/jestermaxdelta/lua-script-obfuscator)

A Windows program that scrambles your Roblox scripts, so they still work but are hard for other people to read or copy. It's built in C++ and works offline, so your code stays on your PC.

- It does one script or a whole folder at a time, and never touches your originals.
- There are three levels. The strongest turns a 1.5 KB script into 7 KB and makes it run slower.

It slows people down, but it can't fully hide your code. Never put passwords in a script.

**[Download the obfuscator](https://github.com/jestermaxdelta/lua-script-obfuscator/releases/latest/download/lua-script-obfuscator-windows-x64.zip)** (0.5 MB)

### [Roblox Game Design](https://github.com/jestermaxdelta/roblox-building-skill)

An add-on for the AI coding tools Claude Code and Codex that teaches them how to make better Roblox games. You ask things like "why do players leave after one day?" or "my shop is broken on phones", and it works on your game to fix it.

- It has guides for **24 kinds of games**, such as tycoons, obbies and tower defense.
- It also breaks down 28 hit games and what made them work.

It edits your game directly, so try it on a copy first.

**[Install Roblox Game Design](https://github.com/jestermaxdelta/roblox-building-skill#install)** · [Read the guides online](https://jestermaxdelta.github.io/roblox-building-skill/)
