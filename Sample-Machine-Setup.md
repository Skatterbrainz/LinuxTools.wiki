# LinuxMint Machine Setup

## Package Repositories

### APT Sources
```bash
# GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list

# .NET SDK
wget https://packages.microsoft.com/config/ubuntu/24.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb

# Warp Terminal
curl -fsSL https://releases.warp.dev/linux/deb/warpdotdev.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/warpdotdev.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/warpdotdev.gpg] https://releases.warp.dev/linux/deb stable main" | sudo tee /etc/apt/sources.list.d/warp.list

# CopyQ (clipboard manager)
sudo add-apt-repository ppa:hluk/copyq

# Terminator
sudo add-apt-repository ppa:mattrose/terminator
```

## APT Packages

### Development Tools
```bash
sudo apt install -y build-essential git gh rustc cargo dotnet-sdk-9.0 dotnet-sdk-10.0
sudo apt install -y code code-insiders vim-common
sudo apt install -y nala qterminal
```

### Desktop Environment
```bash
sudo apt install -y cinnamon cinnamon-common cinnamon-control-center cinnamon-session
sudo apt install -y cinnamon-screensaver cinnamon-settings-daemon
sudo apt install -y nemo nemo-emblems nemo-fileroller nemo-preview nemo-share
```

### System Tools
```bash
sudo apt install -y 7zip amd64-microcode intel-microcode
```

## Flatpak Applications
```bash
# Development & Productivity
flatpak install -y flathub app.devsuite.Ptyxis
flatpak install -y flathub io.github.shiftey.Desktop
flatpak install -y flathub com.github.IsmaelMartinez.teams_for_linux
flatpak install -y flathub md.obsidian.Obsidian

# Browsers & Communication
flatpak install -y flathub com.brave.Browser
flatpak install -y flathub com.bitwarden.desktop

# Media & Graphics
flatpak install -y flathub org.gimp.GIMP
flatpak install -y flathub org.kde.kdenlive
flatpak install -y flathub com.obsproject.Studio
flatpak install -y flathub io.github.celluloid_player.Celluloid
flatpak install -y flathub org.strawberrymusicplayer.strawberry
flatpak install -y flathub de.haeckerfelix.Shortwave
flatpak install -y flathub org.nickvision.tubeconverter

# Utilities
flatpak install -y flathub com.github.wwmm.easyeffects
flatpak install -y flathub org.localsend.localsend_app
flatpak install -y flathub org.qbittorrent.qBittorrent
flatpak install -y flathub com.jgraph.drawio.desktop
flatpak install -y flathub org.kde.kleopatra

# Viewers
flatpak install -y flathub org.gnome.Loupe
flatpak install -y flathub org.gnome.Papers

# Games
flatpak install -y flathub org.gnome.Mahjongg
flatpak install -y flathub org.kde.khangman
```

## Cinnamon Desktop Configuration

### Theme & Appearance
```bash
# Install custom theme
mkdir -p ~/.themes
# Adapta-Nokto theme (manual download/install required)

# Apply theme settings
dconf write /org/cinnamon/desktop/interface/gtk-theme "'Mint-Y-Dark-Blue'"
dconf write /org/cinnamon/desktop/interface/icon-theme "'Papirus-Dark'"
dconf write /org/cinnamon/desktop/interface/cursor-theme "'Bibata-Modern-Classic'"
dconf write /org/cinnamon/theme/name "'cinnamon'"

# Desktop
dconf write /org/cinnamon/desktop/interface/clock-use-24h false
dconf write /org/cinnamon/desktop/interface/clock-show-date true
dconf write /org/cinnamon/desktop/wm/preferences/titlebar-font "'Verdana 10'"
```

### Custom Keybindings
```bash
dconf write /org/cinnamon/desktop/keybindings/custom-list "['custom0', 'custom1', '__dummy__']"

# Super+T = QTerminal
dconf write /org/cinnamon/desktop/keybindings/custom-keybindings/custom0/name "'Q-Term'"
dconf write /org/cinnamon/desktop/keybindings/custom-keybindings/custom0/command "'qterminal'"
dconf write /org/cinnamon/desktop/keybindings/custom-keybindings/custom0/binding "['<Super>t']"

# Super+F = Nemo File Manager
dconf write /org/cinnamon/desktop/keybindings/custom-keybindings/custom1/name "'Files'"
dconf write /org/cinnamon/desktop/keybindings/custom-keybindings/custom1/command "'nemo'"
dconf write /org/cinnamon/desktop/keybindings/custom-keybindings/custom1/binding "['<Super>f']"
```

### Cinnamon Applets
```bash
# Download and install custom applets to ~/.local/share/cinnamon/applets/
# - Cinnamenu@json
# - weather@mockturtl
# - temperature@fevimu
# - vboxlauncher@mockturtl
# - sound150@claudiux

# Apply applet configuration (import from dconf backup or manually configure via UI)
```

### Multi-Monitor Setup
```bash
# Three 1920x1080 monitors @ 60Hz in horizontal arrangement (5760x1080 total)
# DP-1-5.1 (primary) + DP-1-5.3 + DP-1-1
# Configuration stored in ~/.config/cinnamon-monitors.xml

# Three panels enabled (one per monitor)
dconf write /org/cinnamon/panels-enabled "['1:0:bottom', '2:1:bottom', '3:2:bottom']"
dconf write /org/cinnamon/panels-autohide "['1:false', '2:true', '3:true']"
dconf write /org/cinnamon/panels-height "['1:40', '2:40', '3:40']"
```

### Wallpaper & Screensaver
```bash
# Wallpaper (spanned across all monitors)
dconf write /org/cinnamon/desktop/background/picture-uri "'file:///home/ds0934/Pictures/wallpaper/ultrawide/Lavender-Hillside_7675x2159.png'"
dconf write /org/cinnamon/desktop/background/picture-options "'spanned'"
dconf write /org/cinnamon/desktop/background/slideshow/delay 15
dconf write /org/cinnamon/desktop/background/slideshow/image-source "'directory:///home/ds0934/Pictures/wallpaper/ultrawide'"

# Screensaver & Power
dconf write /org/cinnamon/desktop/screensaver/lock-enabled true
dconf write /org/cinnamon/desktop/screensaver/lock-delay "uint32 15"
dconf write /org/cinnamon/desktop/session/idle-delay "uint32 900"
```

## Shell Configuration

### Bash (~/.bashrc)
```bash
# Custom history settings
HISTTIMEFORMAT="%F %T "

# Custom functions
function update-computer() {
    echo "Checking for system updates..."
    sudo nala upgrade -y
    echo "Checking for FlatPak updates..."
    flatpak upgrade -y
}

function stop-computer() {
    echo "Stopping computer..."
    sudo systemctl poweroff
}

# Rust cargo environment
. "$HOME/.cargo/env"
```

### Git Configuration (~/.gitconfig)
```bash
git config --global user.email "dstein2017@gmail.com"
git config --global user.name "skatterbrainz"
git config --global credential."https://github.com".helper ""
git config --global credential."https://github.com".helper "!/usr/bin/gh auth git-credential"
git config --global credential."https://gist.github.com".helper ""
git config --global credential."https://gist.github.com".helper "!/usr/bin/gh auth git-credential"

# Git LFS
git lfs install
```

### QTerminal Configuration (~/.config/qterminal.org/qterminal.ini)
```ini
[General]
AskOnExit=false
colorScheme=Linux
fontFamily=DejaVu Sans Mono
fontSize=10
Term=xterm-256color
UseCWD=true
HistoryLimited=true
HistoryLimitedTo=1000

[Shortcuts]
Add Tab=Ctrl+Shift+T
Close Tab=Ctrl+Shift+W
Copy Selection=Ctrl+Shift+C
Paste Clipboard=Ctrl+Shift+V
```

## Additional Setup

### Rust/Cargo
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

### Default Terminal
```bash
# Set Ptyxis as default terminal
dconf write /org/cinnamon/desktop/applications/terminal/exec "'/usr/bin/flatpak run --branch=stable --arch=x86_64 --command=ptyxis app.devsuite.Ptyxis'"
```

### System Preferences
```bash
# Sound
dconf write /org/cinnamon/desktop/sound/allow-amplified-volume true
dconf write /org/cinnamon/desktop/sound/event-sounds false

# Keyboard
dconf write /org/cinnamon/desktop/peripherals/keyboard/delay "uint32 500"
dconf write /org/cinnamon/desktop/peripherals/keyboard/repeat-interval "uint32 30"

# Notifications
dconf write /org/cinnamon/desktop/notifications/notification-duration 4
```

## PowerShell
```bash
# Download and install PowerShell .deb package
wget https://github.com/PowerShell/PowerShell/releases/download/v7.5.4/powershell_7.5.4-1.deb_amd64.deb
sudo dpkg -i powershell_7.5.4-1.deb_amd64.deb
sudo apt-get install -f  # Fix any dependencies
```

## Notes
- API keys and secrets should be stored in environment variables (see .bashrc)
- Wallpaper directory: `~/Pictures/wallpaper/ultrawide`
- Custom Cinnamon applets require manual download from Cinnamon Spices
- Bibata-Modern-Classic cursor theme may require separate installation
- Papirus-Dark icon theme: `sudo apt install papirus-icon-theme`
- Monitor configuration file: `~/.config/cinnamon-monitors.xml` (automatically generated by display settings)
- Current setup: 3x 1920x1080 monitors (Sceptre F27) in horizontal layout = 5760x1080 total resolution
