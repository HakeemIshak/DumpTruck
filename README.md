# DumpTruck

Dotfiles and setup notes for daily-use software.

| Path | What |
|---|---|
| `ghostty/config` | Ghostty terminal |
| `vscode/settings.json` | VS Code user settings |
| `zed/settings.json` | Zed settings |
| `sketchybar/` | SketchyBar config and plugins (with AeroSpace) |
| `linux/app.desktop` | Template `.desktop` launcher; install steps at the bottom |

## Post-Installation Setup for Linux & Mac

### Linux-specific (Fedora)
- Install GNOME extensions:
  ```
  sudo dnf install gnome-extension-app gnome-tweaks
  ```

### Firefox Setup
1. Install Firefox
2. Update settings:
   - General:
     - Disable "Check your spelling as you type"
     - Disable "Picture-in-Picture"
     - Disable "Recommendations"
   - Home:
     - Disable "Sponsored shortcuts"
   - Search:
     - Disable all search suggestions
   - Privacy & Security:
     - Disable data collection
     - Disable ad measurement
3. Install add-ons:
   - uBlock Origin
   - Dark Reader
4. Update all shortcuts for Firefox Home

### Git & SSH Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
git config --global init.defaultBranch master
git config --global core.editor "nano"
```

### Software Installation
Prefer Flatpak over Snap when possible:

1. 1Password
2. Zed
3. Spotify
4. zsh & oh-my-zsh
5. Speedtest CLI
6. FiraCode font
7. Postman
8. MongoDB & Studio 3T
9. PostgreSQL & pgAdmin
10. Redis & RedisInsight
11. ModernCSV (Linux only)
12. nvm (Node Version Manager)
13. pyenv (Python Version Manager)
