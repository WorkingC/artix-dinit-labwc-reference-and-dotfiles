# artix-dinit-labwc-reference-and-dotfiles
This is a reference of basic dotfiles to make a functioning, Windows-similar Linux environment. The initial .config files will provide a basic environment that you can git clone to your directory, install the requisite programs, and go to town. 

The reference is written from the perspective of a multi-monitor user. Labwc is chosen because it's a simple, mostly mature Wayland environment for use with gaming on spanned monitors. Labwc has a few quirks, mainly around using its keybinds to use wlr-randr and its headless displays, which you have to mind and work around. 

The numbered sections will discuss specific components, which means I'll double back to discuss specific things in autostart and rc.xml, your chief two configuration files, which will have been *trimmed* from the rc.xml files provided here. The provided files are for a user on a single monitor. Every person's multi-monitor setup and where they'll want their programs to immediately appear are going to be different. 

## What you need
```
sudo pacman -S labwc wlr-randr swaybg dunst
yay -S xfce-polkit sfwbar
```
