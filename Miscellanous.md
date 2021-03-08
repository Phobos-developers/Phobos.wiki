This page describes every change in Phobos that wasn't categorized into a proper category yet.

## Developer tools

### Dump Object Info

![](https://cdn.discordapp.com/attachments/773636942775582720/817406651106721853/110129278-10940780-7dc8-11eb-862f-479ffbbc0c05.png)  
*Object info dump from [CnC: Reloaded](https://www.moddb.com/mods/cncreloaded/)*

- There's a new hotkey to dump selected/hovered object info on press. Available only when the debug tag is set.

In `rulesmd.ini`:
```ini
[GlobalControls]
DebugKeysEnabled=yes ; boolean
```