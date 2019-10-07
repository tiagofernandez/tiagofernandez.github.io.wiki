## System

* [Docker](http://docs.docker.io/installation/mac/)
* [Paragon NTFS](http://www.paragon-software.com/home/ntfs-mac/download.html)
* [Scroll Reverser](http://pilotmoon.com/scrollreverser/)
```
defaults write com.apple.finder AppleShowAllFiles YES
defaults write -g ApplePressAndHoldEnabled -bool false
```

## Design

* [Balsamiq](http://balsamiq.com/download)
* [ImageAlpha](http://pngmini.com)
* [ImageOptim](http://imageoptim.com)
* [Wasted](http://wasted.werk01.de)

## Tools

* [Charles Proxy](http://www.charlesproxy.com/download/)
* [Commander One](http://mac.eltima.com/terminal-emulator-mac.html)
* [Cyberduck](http://cyberduck.io)
* [Flycut](https://itunes.apple.com/us/app/flycut-clipboard-manager/id442160987?mt=12)
* [HexFiend](http://ridiculousfish.com/hexfiend/)
* [iTerm 2](http://www.iterm2.com/downloads.html)
* [Itsycal](https://www.mowglii.com/itsycal/)
* [LICEcap](http://cockos.com/licecap/)
* [Postman](https://www.getpostman.com/app/download/osx64)
* [SourceTree](http://www.sourcetreeapp.com/)
* [SVG2Keynote](http://www.christianholz.net/keynote_utilities.html#svg2keynote)
* [Spectacle](https://www.spectacleapp.com/)
* [Transmission](http://www.transmissionbt.com/download/)
* [VLC](http://www.videolan.org/vlc/download-macosx.html)

## Development

* [FiraCode](https://github.com/tonsky/FiraCode/wiki)
* [Xcode + Command Line Tools](http://developer.apple.com/technologies/xcode.html)
* [ksdiff](https://www.kaleidoscopeapp.com/ksdiff2)
* [Homebrew](http://mxcl.github.com/homebrew/)
```
    brew update
    brew cask install java sublime-text
    brew install curl wget p7zip ssh-copy-id gettext denisidoro/tools/navi thefuck

    brew install fish
    echo "/usr/local/bin/fish" >> /etc/shells
    chsh -s /usr/local/bin/fish
    set -U fish_user_paths /usr/local/Cellar/gettext/0.19.8.1/bin $fish_user_paths

    pip install --upgrade pip
    pip install virtualenv autoenv pyenv
    git config --global credential.helper osxkeychain

    ln -sv "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" /usr/local/bin/subl
```

## More

* [Open-Source](https://github.com/serhii-londar/open-source-mac-os-apps)