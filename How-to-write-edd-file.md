# Project configuration
euddraft project file, extension: .edd

## Default
```
[main]
input: INPUT.scx
output: OUTPUT.scx

[prepl.py]
superuser: P1
superuser_mode: playerNumber
plugins:
bridge_mode: off

[freeze]
freeze: 0
```
:warning: Turning off freeze is recommended

# Options
## superuser
* `P1`, `P2`, ..., `P8` if `superuser_mode:playerNumber`
* id of superuser, (e.g. sixthMeat), if `superuser_mode:playerID`
## superuser_mode
* `playerNumber`
* `playerID`
## plugins
* `plugins.location`, etc.
* You may load multiple plugins seperated with space
    - `plugins.location plugins.memory plugins.unit`
## bridge_mode
* `off`, `on`, `blind`
