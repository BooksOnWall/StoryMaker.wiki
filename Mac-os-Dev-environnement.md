We presume there that you want to compile the ios version of the BooksOnWall Mobile application , but you can also compile the andoid one.
## What we need 

* Xcode (https://xcodereleases.com/)
* HomeBrew
* NVM 
* NPM v12.x
* Yarn

### Install Xcode

First of All you need to install Xcode from the app store Apple, this will be needed to compile the Mobile IOS version and also install usefull command as Git

Note: You need to open Xcode and validate the licenses in order to complete the installation 

### Install HomeBrew
open a Terminal

```
tom@Mac-mini ~ % /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Install NVM

```
brew install nvm
mkdir ~/.nvm

```

Now add these lines to ~/.bash_profile ( or ~/.zshrc for macOS Catalina or later)

```
export NVM_DIR=~/.nvm
source $(brew --prefix nvm)/nvm.sh
```

Now install the version of nodejs you want 

```
nvm install 12
```

### Install yarn 

```
npm i -g yarn 

```
### Install Watchman
```
brew install watchman
```
