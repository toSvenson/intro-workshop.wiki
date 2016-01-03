# How to install Homebrew on OS X

#### Prerequisites
- [ ] XCode from the App Store
- [ ] XCode Command Line Tools (read instructions below)
- [ ] Homebrew (read instructions below)

First install the `XCode Command Line Tools`:
```
$ xcode-select --install
```

Next install `Homebrew`:
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```


#### To fix Homebrew on El Capitan if you see permission issues

##### If /usr/local exists already:
```
$ sudo chown -R $(whoami):admin /usr/local
```

##### If /usr/local does not exist:

First, try to create /usr/local the normal way:
```
  $ sudo mkdir /usr/local && sudo chflags norestricted /usr/local && sudo chown -R $(whoami):admin /usr/local
```
If you see permission issues instead try:

- Reboot into Recovery mode (Hold Cmd+R on boot) & access the Terminal.
- In that terminal run: `csrutil disable`
- Reboot back into OS X
- Open your Terminal application and execute:
```
  $ sudo mkdir /usr/local && sudo chflags norestricted /usr/local && sudo chown -R $(whoami):admin /usr/local
```
- Reboot back into Recovery Mode & access the Terminal again.
- In that terminal execute: `csrutil enable`
- Reboot back into OS X & you'll be able to write to `/usr/local` & install Homebrew.

#### Basic Homebrew commands
Apps and libraries installed using Homebrew are put in the Cellar: `/usr/local/Cellar`

Get started with the following commands:

- Search for an application using: `brew search`
- Install a new application using: `brew install <application-name>`
- List all apps installed by Homebrew: `brew list`
- Remove an app installed via Homebrew: `brew remove <application-name>`
- Update Homebrew inventory: `brew update`
- Upgrade an app installed via Homebrew: `brew upgrade <applictaion-name>`
- To discovery other Homebrew commands: `man brew`

#### To uninstall Homebrew

Empty the cellar and cleanup:
```
$ rm -rf /usr/local/Cellar /usr/local/.git && brew cleanup
```
