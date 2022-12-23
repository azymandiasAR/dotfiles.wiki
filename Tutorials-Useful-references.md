### Resources
- [Catppuccin themes](https://github.com/catppuccin)
- [Dotfile management, pending](https://dev.to/jerrynsh/a-brief-guide-to-manage-dotfiles-1h59)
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