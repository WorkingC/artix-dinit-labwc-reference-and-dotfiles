# Multi-Button Mouse, with per-application Mouse Profiles

## Prerequesites
```
sudo pacman -S wtype wlctrl wev
```

## Piper and ratbagctl
First, run:
```
ratbagctl list
```

This will give you the system-name for your mouse. For me, my mouse is listed as screaming-acouchy. 

Now, you'll want to do is one of two things. Either go back into Windows and use your Logitech software to set a default, on-board profile, or you set it up using Piper. 

![piper](https://github.com/WorkingC/artix-dinit-cinnamon-reference/blob/main/images/piper.png)

When you set your mouse buttons up in the GUI, the name that labwc sees them as will not match what Piper sees them as. Furthermore, labwc only allows for 10 total mouse buttons to be bound in rc.xml. Everything else is seen as unknown by wev. The list of mouse buttons you can bind are:
- Left
- Middle
- Right
- Side
- Extra
- Forward
- Back
- Task

You can also bind the four scroll directions:
- Up
- Down
- Left
- Right


```
wev
```
Press your mouse buttons in the square and watch the terminal output. 
```
wl_pointer] button: serial: 120118; time: 7921991; button: 272 (left), state: 1 (pressed)
wl_pointer] button: serial: 122152; time: 7970346; button: 282 (unknown), state: 1 (pressed)
```
On the third line, where you see button 1, that is my left mouse button. But in that same output, button 12 correlates to Button 7 click in Piper's GUI. Yes, you're really going to have to manually map out each one of your mouse buttons to the event they send. Note that the button and number is not spaced. So here's mine, as an example. Once you've set your Piper profile up, keep the window up while you test your buttons in the xev window and make a reference in a text editor. 

```
# Piper Reference
# task > Button 7 click
# Left, Scroll > Wheel Left
# Right, Scroll > Wheel Right
# side > Backward
# extra > Forward
# forward > Button 5 click
# back > Button 6 click
# 282 (unknown) > Button 10 click
```

## rc.xml setup, a single set of buttons
I'm going to take this slow and guide you through setting up a basic profile of hotkeys in sxhkd before getting into the per-application setup. You saw my reference above from the keys in xev to what they are in Piper. Make another reference sheet, but this time it's what you want those event keys to reference:
```
# Browser Layout
# task > space 
# wheel left > left
# wheel right > right
# extra > End
# side > Home
# forward > Screenshot
# back > Double Click  
# unknown > "We can't do anything with this"
```

Okay, now that I know what I want to do, I need to add my mousebinds to rc.xml. Set up some static binds with wtype. 
```
<mouse>
  <context name="Frame">
	  # Per-Application Buttons (Static) 
      <mousebind direction="Left" action="Scroll"><action name="Execute" command="wtype -k Left" /></mousebind>
      <mousebind direction="Right" action="Scroll"><action name="Execute" command="wtype -k Right" /></mousebind>
      <mousebind button="Extra" action="Press"><action name="Execute" command="wtype -k Home" /></mousebind>
      <mousebind button="Side" action="Press"><action name="Execute" command="wtype -k End" /></mousebind>
      <mousebind button="Task" action="Press"><action name="Execute" command="wtype -k Space" /></mousebind>
      <mousebind button="Forward" action="Press"><action name="Execute" command="grim -g "$(slurp -b '#00000088')" ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png" /></mousebind>
      <mousebind button="Back" action="Press"><action name="Execute" command="wlrctl pointer click && sleep 0.1 && wlrctl pointer click" /></mousebind>
  </context>
</mouse>
```
Test your keys. Rather than what I use, set all of them to send numbers. The sample set I provide is primarily for web browsers. 

## wlr-mouse-button.sh for per-application binds. 

```
# /usr/local/bin/wlr-mouse-button.sh

#!/bin/bash
# usage: wlr-mouse-button.sh <button-label>
# Requires: wlrctl 

# Get Active Top Level (reports active window in wlroots)
get_active_identifier() {
    wlrctl toplevel list state:focused 2>/dev/null | head -n1 | cut -d: -f1
}
button="$1"
identifier=$(get_active_identifier)

# ------------------------------------------------------------
# Global default button actions (used when no identifier matches,
# or when a identifier doesn't override a particular button)
# ------------------------------------------------------------
default_action() {
    case "$button" in
    	w-left)   # Wheel Left -> Left arrow
            wtype -k Left
            ;;
        w-right)   # Wheel Right -> Right arrow
            wtype -k Right 
            ;;
        extra)   # Forward / Page Up
            wtype -k Page_Up
            ;;
        side)   # Backward / Page Down
            wtype -k Page_Down
            ;;
        task)  # Space
            wtype -k Space
            ;;
        forward)  # Screenshot (Ctrl+Print)
        	grim -g "$(slurp -b '#00000088')" ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png
            ;;
        back)  # Double click
        	wlrctl pointer click && sleep 0.1 && wlrctl pointer click
            ;;
        *)
            echo "Unknown button: $button" >&2
            ;;
    esac
}

# ------------------------------------------------------------
# Per-application overrides
# ------------------------------------------------------------
case "$identifier" in
	"librewolf"|"fooyin"|"foobar2000.exe")
 	case "$button" in
 	   	w-left)		wtype -k Left ;;
        w-right)	wtype -k Right ;;
		extra)  	wtype -k Home ;;
	 	side) 		wtype -k End ;;
		task)  		wtype -k Space ;; 
		forward)  	grim -g "$(slurp -b '#00000088')" ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png ;;
        back)  		wlrctl pointer click && sleep 0.1 && wlrctl pointer click ;;
        *) default action ;;
    esac
    ;;
	"Brave-browser"|"Tor Browser") # Browsers running in X11 mode
 	case "$button" in
 	   	w-left)		xdotool key --clearmodifiers Left ;;
        w-right)	xdotool key --clearmodifiers Right ;;
		extra)  	xdotool key --clearmodifiers 0xff50 ;; #Home
	 	side) 		xdotool key --clearmodifiers 0xff57 ;; #End
		task)  		xdotool key --clearmodifiers space ;; 
		forward)  	grim -g "$(slurp -b '#00000088')" ~/Pictures/$(date +%Y-%m-%d_%H-%M-%S).png ;;
        back)  		wlrctl pointer click && sleep 0.1 && wlrctl pointer click ;;
        *) default action ;;
    esac
    ;;
 	"XnView")
  	case "$button" in
  		middle)   	wtype -k 0x002f ;; # /
		w-left)		wtype -k Left ;;
        w-right)	wtype -k Right ;;
		extra)  	wtype -k Home ;;
	 	side) 		wtype -k End ;;
		task)  		wtype -k 0xffaa ;; # Multiply
		forward)  	wtype -k 0x002f ;; # /
		# forward)  wtype -M ctrl -k 0x002f -m ctrl ;; # Ctrl + /
        back) 		wtype -M ctrl -M shift -k o -m ctrl -m shift ;; # Ctrl + /
        *) default action ;;
    esac
    ;;
     	"mpv")
  	case "$button" in
	  	w-left)		wtype -k Left ;;
        w-right)   	wtype -k Right ;;
        extra)  	wtype -k Page_Up ;;
        side)  		wtype -k Page_Down;;
        task)  		wtype -k Space ;;
		forward)  	wtype -M alt -k i -m alt ;; 
		back)  		wlrctl pointer click && sleep 0.1 && wlrctl pointer click ;;
        *) default action ;;
    esac
    ;;
    	*)
		# No specific identifier matched – use global defaults
        default_action
        ;;
esac
```
```
# ~/.config/labwc/rc.xml
<mouse>
  <context name="Frame">
	  # Per-Application Mouse Bindings. 
      <mousebind direction="Left" action="Scroll"><action name="Execute" command="'wlr-mouse-button.sh' w-left" /></mousebind>
      <mousebind direction="Right" action="Scroll"><action name="Execute" command="'wlr-mouse-button.sh' w-right" /></mousebind>
      <mousebind button="Extra" action="Press"><action name="Execute" command="'wlr-mouse-button.sh' extra" /></mousebind>
      <mousebind button="Side" action="Press"><action name="Execute" command="'wlr-mouse-button.sh' side" /></mousebind>
      <mousebind button="Task" action="Press"><action name="Execute" command="'wlr-mouse-button.sh' task" /></mousebind>
      <mousebind button="Forward" action="Press"><action name="Execute" command="'wlr-mouse-button.sh' forward" /></mousebind>
      <mousebind button="Back" action="Press"><action name="Execute" command="'wlr-mouse-button.sh' back" /></mousebind>
  </context>
</mouse>
```
## Getting your Mouse Profiles on Startup
If you looked closely at the early Piper screenshot, you noticed that it said Profile 4. By default, the system returns Profile 0 when you log into your system. Make a simple .sh script - we'll use ratbagctl to set the mouse's active profile to 4, and then launch our sxhkd with the profile we setup. Note that I directly load the config with -c, this is a trick that comes up in game macros later. 
```
# ~/.config/labwc/autostart
ratbagctl screaming-acouchy profile active set 4
notify-send -t 750 "Mouse Profile Set"
```

## Quirks
So, wtype doesn't send modifier keys with the keys you press, like you'd expect a similar solution using xdotool to do. This is to do with the way wtype works - it's sending input from a virtual device without reference to your physical keyboard or any key states. To get around this, you'll have to manually duplicate every mousebind and add the modifier to it in rc.xml. 

<img width="885" height="607" alt="rc.xml" src="https://github.com/user-attachments/assets/714aca15-bd07-4c5c-a916-a1ace23fbbec" />
<img width="940" height="1055" alt="wlr-mouse-button.sh" src="https://github.com/user-attachments/assets/c2dba711-f0e4-4394-9008-223e1fe3dca8" />

The screenshots provided show it as a work in progress. I'm only adding the necessary mousebinds and cases in rc.xml and wlr-mouse-button.sh as I need them and no sooner. Do and use only what you need. 

## Reference
https://labwc.github.io/labwc-config.5.html#mouse
https://gitlab.com/nokun/gestures/-/wikis/xdotool-list-of-key-codes
