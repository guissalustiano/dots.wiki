## Network packages
  - [netctl](https://wiki.archlinux.org/title/netctl) - network manager
  - [dialog](https://archlinux.org/packages/core/x86_64/dialog/) - `wifi-menu` to config wifi
  - [dhcpcd](https://wiki.archlinux.org/title/dhcpcd)
  - [wpa_supplicant](https://wiki.archlinux.org/title/wpa_supplicant)
  - [ifplugd](https://linux.die.net/man/8/ifplugd) - configure your ethernet device when a cable is plugged in and automatically unconfigure it if the cable is pulled.

## Audio
  - alsa-utils
  - pulseaudio
  - pulseaudio-alsa

## Multiple monitors
  - [autorandr](https://github.com/phillipberndt/autorandr) - Auto-detect the connected display hardware and load the appropriate X11 setup using xrandr
  - `xrandr --output HDMI-1 --auto --right-of eDP-1` to enable my second monitor
  - `xrandr --output HDMI-1 --off` to disable my second monitor
  - use [xrandr](https://wiki.archlinux.org/title/Xrandr) to list monitors names

## Terminal
  - Alacritty
  - Theme: [ayu](https://github.com/jesse-c/ayu-alacritty/blob/master/alacritty-ayu-dark.yml)
  - Font: [Meslo NF](https://aur.archlinux.org/packages/ttf-meslo-nerd-font-powerlevel10k/)

## Windows
  - Xmonad - tilling windows manager
  - Xmobar - windows bar
  - [RunOrRaisePrompt](https://hackage.haskell.org/package/xmonad-contrib-0.16/docs/XMonad-Prompt-RunOrRaise.html) - dmenu
  - [dunst](https://github.com/dunst-project/dunst) or [wired](https://github.com/Toqozz/wired-notify) - notification daemon
  - [batify](https://github.com/Ventto/batify) - batery notification