# Gaming Arrangement
Alright, there is a lot of ground to cover here. What's gonna follow is a set of instructions for installing Steam, gamescope, gamemode, and libextest. I'm also running on the assumption that you know how to pull packages from the AUR. 

## Prerequisites
# First, you'll need to enable the lib32 repository in pacman.conf
```
sudo nano /etc/pacman.conf
```

Scroll and find [lib32], remove the # on these two lines
```
[lib32]
Include = /etc/pacman.d/mirrorlist
```

Resync the repositories, then install steam, gamemode, and gamemode. 
```
sudo pacman -Sy
sudo pacman -S steam gamemode gamescope
```

## Gamescope
Open a terminal, send this command:
```
gamescope -w 1920 -h 1080 -W 1920 -H 1080 -r 60 -f --force-grab-cursor --display-index=0
# Launches gamescope
# with an internal resolution (w/h) of 1920x1080
# with a window resolution (W/H) of 1920x1080
# at 60hrz for 60 fps
# fullscreen
# And captures the cursor as long as the window is active. 
```

Now, watch the terminal read out for this line:
```
[gamescope] [Info]  wlserver: [xwayland/server.c:107] Starting Xwayland on :1
```

DISPLAY=:1 is an environment variable we'll take advantage of in Steam. Leave the terminal with gamescope up. 

## Steam
Log into Steam, install a game. Go to its library page. Clear the gear on the right side of the page, click properties. In the Launch Options field, add this line:
```
DISPLAY=:1 gamemoderun %command%
# If you're using .dll mods in a game, add WINEDLLOVERRIDES="nameof.dll=n,b" before %command%
```

<img width="834" height="592" alt="image" src="https://github.com/user-attachments/assets/e57af0ee-64c4-4413-bb63-d0cb8c97d6c4" />

Test and see if the game launches. 

## Automatic, Persistent gamescope
Optionally, we want this gamescope instance to be setup automatically, and we also want gamescope to persist. When windows inside gamescope exit unusually, they'll take gamescope with it. We'll write a .sh script, then launch it as part of the autostart. Save it to /usr/local/bin and call it persistent-gamescope.sh

```
#!/bin/sh
	while true; do
    notify-send -t 750 "Gamescope Instnace Start"
		gamescope -w 1920 -h 1080 -W 1920 -H 1080 -r 60 -f --force-grab-cursor --display-index=0
		echo "gamescope exited, restarting in 1 second..." >&2
		sleep 1
	done
```
```
chmod +x /usr/local/bin/persistent-gamescope.sh
```

The first instance of gamescope should consistently throw "Starting Xwayland on :1", so once you set your DISPLAY=:1 variable in a game's launch options, you should never need to change it. 

## Proton GE
Proton is what handles playing your Windows games on Linux. However, its development and fixes are slow to roll out. GE is an unaffiliated fork that merges many patches and fixes from other developers into a single Proton layer that can be applied instead of the ones Steam provides. 

The main reason this (might) be of interest to us is that it introduces a number of fixes, including to input. 

Download the .tar.gz file from here:
https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-34

Unpack the whole folder into:
~/.steam/steam/compatibilitytools.d/

Restart Steam, and then it'll appear as an option in a game's properies under the Compatibility tab. Or, you can go to Steam preferences and set it there for all games. 

## Steam Input fix.
labwc is a Wayland display server, not an X display server. In practical terms, this means that you won't be able to send mouse movement through Steam Input. This is a problem if you use Mouse-to-Gyro or any mouse region on your controller's trackpad. The fix is [extest](https://github.com/Supreeeme/extest). 
```
yay -S extest
```
Add your user to the input group: 
```
sudo usermod -a -G input <your username>
```
Exit Steam. The yay package installs extest to /lib/libextest.so. Run steam from the command line with:
```
LD_PRELOAD=/lib/libextest.so steam
```
You can also save that as a quick launch script for use in autostart:
```
#!/bin/bash
steam-extest.sh
LD_PRELOAD=/lib/libextest.so steam -silent %U
```
## Gaming Across Spanned Monitors
What gamescope does is create a virtual compositor for a single window, acting internally as an isolated display. When an application is sent to that display, it appears as a window. To configure this in labwc, we'll need wlr-randr and a set of keybinds in rc.xml. Your monitor arrange can be put in autostart or put in its own shell script. 

The example given here will be for a set of 1080p monitors running at 120hrz each, for a spanned resolution of 5760x1080.
```
# Monitor Arrange
wlr-randr --output HDMI-A-1 --mode 1920x1080@74.973000 --pos 0,0 --adaptive-sync disabled --scale 1
wlr-randr --output DP-1 --mode 1920x1080@74.973000 --pos 1920,0 --adaptive-sync disabled --scale 1
 --preferred 
wlr-randr --output DP-2 --mode 1920x1080@74.973000 --pos 3840,0 --adaptive-sync disabled --scale 1
```
```
# rc.xml
<keyboard>
	<keybind key="W-Z">
      <action name="Raise" />
      <action name="SetDecorations" decorations="none" forceSSD="no" />
      <action name="Unmaximize" />
      <action name="ResizeTo" width="5760" height="1080" />
      <action name="MoveTo" x="0" y="0" />
    </keybind>
</keyboard>
```
```
# gamescope
gamescope -w 5760 -h 1080 -W 5760 -H 1080 -r 117 -b
```

Run a game out of Steam with the DISPLAY= variable set in the Launch Options. Wait for the game window to appear, then press Super (Windows Key) + Z. This key ensures that when the gamescope window appears, it has no window borders or titlebar, and it is moved to the left monitor in the span. 

Note the -r 117. We've set the refresh rate of the spanned window 3 frames below the 3 monitors. This gives the monitors time to keep up with frame pacing and should help avoid any tearing or judders. 

### Bezel Compensation

### Supersampling (Kind of)
