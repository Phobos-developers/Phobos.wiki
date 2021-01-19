This page lists all user interface additions, changes, fixes that are implemented in Phobos.

## Bugfixes and misc.

- Fixed a bug when switching build queue tabs via QWER didn't make tooltips disappear as they should, resulting in stuck tooltips.

## Hide health bars

![](https://cdn.discordapp.com/attachments/773636942775582720/800924566808428564/healthbar.hide.png)  
*Health bars hidden in [CnC: Final War](https://www.moddb.com/mods/cncfinalwar)*

- Health bar display can now be turned off as needed, hiding both the health bar box and health pips.

In `rulesmd.ini`:
```ini
[SOMENAME]         ; TechnoType
HealthBar.Hide=no  ; boolean
```

## Tooltips

### Extended sidebar tooltips

![image](https://user-images.githubusercontent.com/17500545/104979482-0fbc3780-5a0d-11eb-910f-cee76da7f2ed.png)  
*Extended tooltips used in [CnC: Final War](https://www.moddb.com/mods/cncfinalwar)*

- Sidebar tooltips can now display extended information about the TechnoType/SWType when hovered over it's cameo. In addition the low character limit is lifted when the feature is enabled via the corresponding tag, allowing for 1024 character long tooltips.
- TechnoType's tooltip would display it's name, cost, power and description (when applicable).
- SWType's tooltip would display it's name, cost,  and recharge time (when applicable).
- Extended tooltips don't use `TXT_MONEY_FORMAT_1` and `TXT_MONEY_FORMAT_2`. Instead you can specify cost, power and time labels (displayed before correspoding values) with the corresponding tags. By default characters `$ U+0024`, `⚡ U+26A1` and `⌚ U+231A` are used.

> If you use the vanilla font in your mod, you can use the improved font v3 and higher which among everything already includes the mentioned icons.

In `uimd.ini`:
```ini
[ToolTips]
ExtendedToolTips=no ; boolean
CostLabel=          ; CSF entry key
PowerLabel=         ; CSF entry key
TimeLabel=          ; CSF entry key
```
In `rulesmd.ini`:
```ini
[SOMENAME]     ; TechnoType or SWType
UIDescription= ; CSF entry key
```