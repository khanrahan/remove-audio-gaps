# Remove Audio Gaps

Plugin for [Autodesk Flame software](http://www.autodesk.com/products/flame).

Remove silent audio gaps from selected sequences.  These are created, for example, when using Desktop > Tools > Utilities > Desktop Utilities > Copy/Duplicate > Audio.

![screenshot](screenshot.png)

## Compatibility
|Release Version|Flame Version|
|---|---|
|v3.X.X|Flame 2025 and newer|
|v2.X.X|Flame 2022 up to 2024.2|
|v1.X.X|Flame 2021 up to 2021.2|

## Installation
Download the latest release from [Github](https://github.com/khanrahan/remove-audio-gaps/releases).

Extract the zip and copy the `remove-audio-gaps-#.#.#/` folder to the appropriate location below:

### Flame 2025 and newer
To make available to all users on the workstation, copy the folder to `/opt/Autodesk/shared/python/`

For specific users, copy the folder to the appropriate path below...
|Platform|Path|
|---|---|
|Linux|`/home/<user_name>/flame/python/`|
|Mac|`/Users/<user_name>/Library/Preferences/Autodesk/flame/python/`|

**Upgrading from an earlier release?** Delete the old single `remove_audio_gaps.py` from your python folder first.  Otherwise Flame loads both copies and the menu item shows up twice.

### Last Step
Finally, inside of Flame, go to Flame (fish) menu `>` Python `>` Rescan Python Hooks

## Menus
- Right-click selected sequences on the Desktop `>` Edit... `>` Remove Audio Gaps
- Right-click selected sequences in the Media Panel `>` Edit... `>` Remove Audio Gaps

## Acknowledgements
Many thanks to [pyflame.com](http://www.pyflame.com)
