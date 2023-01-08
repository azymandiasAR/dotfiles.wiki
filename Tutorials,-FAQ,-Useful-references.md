### How to rice in a nutshell:
1) Choose a distro and install it. [I use Arch, by the way.]
2) Choose a shell, find a good theme and auto-completion plugins for it. [For me: `zsh`, [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh), and [powerlevel10k](https://github.com/romkatv/powerlevel10k)
3) Choose a colourscheme and match all of the following apps to it. Or alternatively, use [pywal](https://github.com/dylanaraps/pywal) [[Nord](https://nordtheme.com) for me]
(You can find some of the apps you need [here](https://github.com/swaywm/sway/wiki/Useful-add-ons-for-sway))
4) Choose a terminal (EX: `kitty`) and customize it with your colourscheme (EX: nord)
5) Do the same with application launchers, bars, etc.
6) Set fonts. 

### Resources
- [Nord colourschemes](https://www.nordtheme.com/)
- [Dotfile management, pending](https://www.anishathalye.com/2014/08/03/managing-your-dotfiles/)
- [Alternative X packages for Wayland](https://github.com/swaywm/sway/wiki/i3-Migration-Guide)
- [Font configuration: ArchWiki](https://wiki.archlinux.org/title/Font_configuration)
- [Font-config usage](https://www.reddit.com/r/swaywm/comments/ok2u68/change_default_font/)

### Setting environment variables
Use a file which is sourced by your shell (currently `bash` for me).
- [ArchWiki guide on setting them per user.](https://wiki.archlinux.org/title/Environment_variables#Per_user)
Environment variables I've set: 
```
export GTK_THEME=Catppuccin-Macchiato-Teal
export TERM=kitty
```

***

### Setting the default 'open in terminal' in `nemo`
```
gsettings set org.cinnamon.desktop.default-applications.terminal exec [name of your preferred terminal]
``` 

***

### Volume controls in Wayland (using `pipewire`)
Dependencies: `wireplumber`, `pipewire`, `pipewire-pulse`
Bind this line to your volume keys by checking the XF86keysyms (like XF86AudioRaiseVolume): [list of keysyms](https://wiki.linuxquestions.org/wiki/XF86_keyboard_symbols)
```
wpctl set-volume @DEFAULT_AUDIO_SINK@ [num%]+-
```

***

### Binding media/volume controls in Hyprland (see above as well)
Depends on `playerctl` for media controls.
```
# Media controls
bind=, XF86AudioPlay, exec, playerctl play-pause
bind=, XF86AudioPause, exec, playerctl play-pause
bind=, XF86AudioNext, exec, playerctl next
bind=, XF86AudioPrev, exec, playerctl previous

# Volume controls
binde=,XF86AudioMute, exec, wpctl set-volume @DEFAULT_AUDIO_SINK@ 0%
binde=, XF86AudioRaiseVolume, exec, wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
binde=, XF86AudioLowerVolume, exec, wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-

```

***

### Changing global