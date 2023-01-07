### Resources
- [Nord colourschemes](https://www.nordtheme.com/)
- [Dotfile management, pending](https://www.anishathalye.com/2014/08/03/managing-your-dotfiles/)
- [Alternative X packages for Wayland](https://github.com/swaywm/sway/wiki/i3-Migration-Guide)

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