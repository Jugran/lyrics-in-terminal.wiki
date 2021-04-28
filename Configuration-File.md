
### Configuration

Config file is located in `~/.config/lyrics-in-terminal/lyrics.cfg`

<b>File Format</b>

```sh
# config structure
[SECTION]
option=value
```

<b>Default Config File</b>

```sh
#DEFAULT OPTIONS
[OPTIONS]
player=spotify
source=google
alignment=left
interval=1500
autodetect=on
# autodetect can be set to on/off, true/false, yes/no

[BINDINGS]
#scroll
up=arrow_up
down=arrow_down
step-up=arrow_left
step-down=arrow_right
step-size=5

#source switch key
google=R
azLyrics=r

#text alignment
left=j
center=k
right=l

delete=d
help=h
quit=q
```

### Changing default player
Change player name in config file
```sh
vim ~/.config/lyrics-in-terminal/lyrics.cfg
```
Change `player=spotify` to your favorite player