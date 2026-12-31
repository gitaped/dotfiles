# dotfiles

Start from the Terminal

Alacritty was disabled by Homebrew so install Alacritty manually from https://alacritty.org/

Remove the Gatekeeper quarantine flag placed on Alacritty

`xattr -r -d com.apple.quarantine /Applications/Alacritty.app`

Install Xcode Command Line tools for Mac

`xcode-select --install`

Install Homebrew

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Install dotfiles using this curl

`curl --proto '=https' -fsSL https://raw.githubusercontent.com/gitaped/dotfiles/master/install | bash`

Close Terminal after creating dotfiles for changes to take effect

Start up Alacritty

Add the SSH keys to Github. Check connectivity with `ssh -T git@github.com-gitaped`.
