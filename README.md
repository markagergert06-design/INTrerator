INTrerator v4.3 Pro

INTrerator is a modern, high-level scripting and application development language designed for Windows by INTS RCS. Built with simplicity and speed in mind, it enables developers to create native GUI applications, modern game launchers, hardware-accelerated 60 FPS 2D arcade games, system automation scripts, and console utilities using clean, human-readable syntax.

Key Highlights

• Zero Boilerplate Syntax: Write expressive code without complex setup or heavy dependencies.
• Native GUI & Launcher Engine: Create dark-themed desktop windows, animated progress bars, info cards, input fields, and interactive clickers out of the box.
• 60 FPS 2D Game Engine: Build smooth arcade games with built-in keyboard handling (WASD / Arrow keys), collision detection, HUD counters, and audio feedback.
• Built-in Code Studio (IDE): Launch a full-featured, dark-themed IDE (INTrerator Studio Pro) directly from a 6-line script with live syntax highlighting, file explorer, and instant F5 execution.
• Deep Windows Integration: Native support for UAC Admin elevation, multi-layer .ico icon generation, clipboard control, shell execution, and automated .vsix extension packaging.
• Official VS Code Extension: Comes with rich tmLanguage syntax highlighting, custom .int file icons, and context-aware IntelliSense snippets triggered on :.

Installation


1. Windows Installer (Recommended)

1. Download INTrerator_Setup.exe from the official website or the Releases page.
2. Run the installer to automatically register the int CLI command in your system PATH and associate .int files with custom icons.
3. Verify the installation in Command Prompt (cmd):int --version

2. Visual Studio Code Extension

1. Download intrerator.vsix.
2. Open VS Code and press Ctrl + Shift + X.
3. Click the ... menu in the top-right corner of the Extensions panel and select Install from VSIX....
4. Choose intrerator.vsix and reload the window (Ctrl + Shift + P → Reload Window).

Quick Start Examples


1. Console Typewriter & Colored ASCII Banners

create console
from console create time, ConsoleAsciiText
CAS:console.ascii.text.format("INTS RCS", font="ansi_shadow"),(color:cyan)
console:type("Welcome to INTrerator v4.3 Pro!", 0.03)

2. Interactive Branching & User Input

create console
from console create time, inputer, ifs
console:input("Launch system diagnostics? (y/n):")
console:if y:
console:type("Running diagnostics... All modules nominal.", 0.03)
console:ift n:
console:print("Operation aborted by user.")
console:ifn:
console:print("Invalid input. Please enter y or n.")

3. Modern Game Launcher with Animated Progress Bar

create window
from window create style, launcher
window:header("INTS RCS — Game Launcher v4.3")
window:size(480, 440)
window:color("#181825")
window:image("logo.png", 88, 88)
window:card("Engine Ready", "All 60 FPS modules and assets verified.")
window:inputbox("Enter player nickname...")
window:progress("Verifying game files...", 100)
window:launch("PLAY NOW", "int game.int")
window(open)

4. 60 FPS 2D Arcade Game

create game
game:screen(600, 420, "#11111b", "INTS RCS — Star Catcher")
game:player(280, 350, 42, "#89b4fa", 7)
game:target("#f38ba8", 24, 4)
game(start)

5. Built-in Code Studio (INTrerator Studio Pro)

create window
from window create style, ide
window:header("INTS RCS — INTrerator Studio Pro")
window:size(1160, 720)
window:color("#11111b")
window:ide()
window(open)

Module Reference


Module	Sub-features	Description
console
	time, inputer, ifs, ConsoleAsciiText	Terminal printing, typewriter effects, conditional branching, and FIGlet ASCII banners.
window
	style, launcher, clicker, calc, ide	Desktop GUI builder supporting cards, images, progress bars, calculators, and the embedded IDE.
game
	—	Hardware-accelerated 60 FPS 2D canvas with WASD/Arrow movement, collision detection, and sound effects.
system
	shell, clip	UAC Admin elevation (system:admin()), .ico generator (system:ico), shell commands, and .vsix packaging.
files
	—	Create, read, copy, and delete local text and binary files (files:write, files:read, files:copy).
net
	—	Download remote files and fetch HTTP/HTTPS text responses (net:download, net:get).
json
	—	Persistent local key-value configuration storage (json:save, json:load).
archive
	zip	Pack project directories into .zip archives (archive:pack).
audio
	—	Frequency-based sound synthesis and UI feedback beeps (audio:beep).
math / clock
	—	Square roots, powers, rounding, random number generation, and system date/time formatting.


Running Scripts

• Double-click: Simply double-click any .int file in Windows Explorer.
• Command Line:int my_app.int
• Interactive REPL Mode: Run int without arguments to test commands live in the terminal.

License & Credits

Developed and maintained by INTS RCS.
All rights reserved.
