## Installation

> This application currently works only on Linux distros

### Requirements
* Python >= 3.6
* dbus-python
* curses


### From PyPi
```sh
pip install lyrics-in-terminal
```
**Install with MPD support**
```sh
pip install lyrics-in-terminal[mpd]
```
> If pip install fails, then try installing python-dbus package from your distribution's repository first.

### From Source
First install dbus-python from your distribution's repository.

##### Debian and Ubuntu
```sh
sudo apt install python-dbus
```
##### Arch Linux
```sh
sudo pacman -S python-dbus
```
Install from source
```sh
git clone https://github.com/Jugran/lyrics-in-terminal.git
cd lyrics-in-terminal
pip install . --user
```
### From AUR 
On Archlinux, an [AUR](https://aur.archlinux.org/packages/lyrics-in-terminal/) package is made available and maintained by [@Herbort11](https://aur.archlinux.org/account/Herbort11).
```sh
yay -S lyrics-in-terminal 
```
## Updating
> <b>Warning!</b>: if updating from version <= 1.1, please backup your custom config file as it will be overwritten.
```sh
pip install -U lyrics-in-terminal
```