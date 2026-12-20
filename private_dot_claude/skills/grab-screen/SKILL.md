---
name: grab-screen
description: Use when the user asks you to look at, see, or check what is on their screen right now, or refers to something visible in an open app, window, or preview that they have not pasted in. Examples - "look at Bitwig", "can you see this", "what's on my screen", "check the mixer", "why does this look wrong", "look at what I have open". Skip it when they point you at a file path or URL you can open directly.
---

# Grab screen

Capture what is on the user's display and read it, instead of asking them
for a screenshot.

## Capture

Run the `grab-screen` script in this skill's directory. The base directory
is given to you when the skill loads, so call it by full path:

	<skill-dir>/grab-screen

It prints a PNG path. Read that file.

	grab-screen                 # Bitwig's window, 1600px wide
	grab-screen -w 2400         # bigger, for reading small text
	grab-screen -a Ableton      # a different app
	grab-screen -s              # whole screen
	grab-screen -o ~/shot.png

It grabs the app's window by window id, so it works when that window is
behind the terminal. Nothing is brought to the front and the user's focus
does not move.

The default app is the `APP` line at the top of the script.

## Which to use

Pass `-a` with the app name when the user names an app. Use `-s` when they
mean the desktop as a whole, or when you need to see how windows are
arranged.

Start at the default width. Raise `-w` and capture again only when
something is genuinely too small to read, since a wider image costs more
tokens.

## Rendered pixels vs text

Capture when the rendered state is the point: a GUI, a plugin window, a
waveform, a layout, a browser page as it actually renders, a Quick Look
preview.

Open it directly instead when the user hands you a path or a URL. Reading
a PDF, a log, or a page at the source is more accurate than reading a
picture of it, and costs less.

The signal is what they gave you, not the file type. A PDF open in Preview
with no path mentioned is a capture. The same PDF named by path is a read.

## When it fails

A minimized window cannot be captured. If the named app has no open window
the script falls back to the whole screen and says so on stderr.

A capture that fails with "could not create image from display" means
macOS has not granted Screen Recording to whatever is running Claude Code.
Tell the user to enable it in System Settings under Privacy & Security,
then quit and reopen that app. Do not retry until they have.
