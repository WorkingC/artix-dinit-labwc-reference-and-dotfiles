# labwc, dinit

## main
	sudo pacman -S labwc wlr-randr swaybg dunst

## utilities
	sudo pacman -S wl-clipboard clipit wlopm
	
## media utilities
	sudo pacman -S playerctl mpv-mpris

## Screenshots
	sudo pacman -S grim 
### rc.xml
Screenshot the whole environment, Screenshot selection. 
```
 # Screenshot
<keybind key="Print"><action name="Execute" command="sh -c 'grim ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png'" /></keybind>
<keybind key="C-Print"><action name="Execute" command="sh -c 'grim -g &quot;$(slurp -b &quot;#00000088&quot;)&quot; ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png'" /></keybind>
```
If you want that second command in a readadble format:
```
grim -g "$(slurp -b '#00000088')" ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png
```
Select a screenshot, copy it to clipboard:
```
grim -g "$(slurp -b '#00000088')" - | tee ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png | wl-copy
```
## App Launcher
rofi? ehhh...

## Taskbar
sfwbar, needs hella tweaking to be comfortable.

	git clone https://aur.archlinux.org/sfwbar.git && cd sfwbar && makepkg -si

## Steam
### Steam Input fix.
	git clone https://aur.archlinux.org/extest.git cd extest && makepkg -si

Make a shell script. You'll launch steam with this instead of the standard steam command line or desktop app.

	#!/bin/bash
	LD_PRELOAD=/lib/libextest.so steam

Save it under /usr/local/bin as steam-extest. 

### gyro-to-mouse stutter fix
Inconsistently, some games have problems where the gamescope instance hitches, drops, or tears frames when using the extest fix. The workaround is to disable Explicit Sync.

	# cli
	mkdir -p ~/.config/gamescope/scripts

Make a file, "fix_stutters.lua"

	# contents
	function info(text)
	    gamescope.log(gamescope.log_priority.info, text)
	end

	info("Disabling explicit sync to work around mouse-motion stutter")
	gamescope.convars.drm_debug_disable_explicit_sync.value = true
  
Restart any gamescope instance. Be sure to use lower frame rates, because it might cause the frame rate to fluctuate wildly.

### Visual tearing and artifacts on side monitors
If you span your gamescope window and your side monitors start to tear or flash with static, you need to change an environment variable. 

In ~/.config/labwc/environment, add WLR_DRM_NO_ATOMIC=1. NOTE, when you do this, you'll disable HDR on any HDR compatible monitors.

### Reticle Overlay
https://github.com/marzeq/wlcrosshair/tree/dev

### Misc
```
# set Nemo as the file browser
xdg-mime default nemo.desktop inode/directory
```
```
# Toggle Blank Screens
wlopm --toggle 'HDMI-A-1' --toggle 'DP-1' --toggle 'DP-2' 
wlopm --toggle '*'
```
```
# Setup a bluelight filter.
sudo pacman -S wlsunset
wlsunset -t 4800 -T 6500 -S 08:00 -s 20:00 -d 1800 
```
