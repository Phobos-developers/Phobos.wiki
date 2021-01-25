This page describes all the engine features that are either new and introduced by Phobos or significantly extended or expanded.

## Buildings

### Extended building upgrades logic

![](https://media.moddb.com/cache/images/mods/1/35/34805/thumb_620x2000/powersup.owner.png)

*Upgrading own and allied Power Plants in [CnC: Final War](https://www.moddb.com/mods/cncfinalwar)*

- Building upgrades now can be placed on own buildings, on allied buildings and/or on enemy buildings. These three owners can be specified via a new tag, comma-separated. When upgrade is placed on building, it automatically changes it's owner to match the building's owner.
- One upgrade can now be applied to multiple buildings via a new tag, comma-separated.
  - Currently Ares-introduced build limit for building upgrades doesn't work with this feature. This may change in future.

In `rulesmd.ini`:
```ini
[UPGRADENAME]       ; BuildingType
PowersUp.Owner=Self ; list of owners (Self, Ally and/or Enemy)
PowersUp.Buildings= ; list of BuildingTypes
```

## Vehicles

### Customizable disk laser radius

![](https://media.discordapp.net/attachments/773636942775582720/803077894988759050/disklaser_radius_values.gif)

- You can now set disk laser animation radius using a new tag.

In `rulesmd.ini`:
```ini
[SOMEWEAPON]          ; WeaponType
DiskLaser.Radius=38.2 ; floating point value
                      ; 38.2 is roughly the default saucer disk radius
```

### Remember target when deployed

![image](https://cdn.discordapp.com/attachments/773636942775582720/803068359721091082/remember_target_after_deploying.gif)  
*Vehicle keeping target after deployed to building in [C&C: Reloaded](https://www.moddb.com/mods/cncreloaded/)*

- Vehicle to building deployers can now keep their target when deploying.

In `rulesmd.ini`:
```ini
[SOMEVEHICLE]              ; TechnoType
Deployed.RememberTarget=no ; boolean
```

## Warheads
### Generate credits on impact

![image](https://media.moddb.com/cache/images/mods/1/30/29781/thumb_620x2000/hackerfinallyworks.gif)  
*TransactMoney used in [Rise of the East](https://www.moddb.com/mods/riseoftheeast) mod*

- Warheads can now give credits to its owner at impact.

In `rulesmd.ini`:
```ini
[SOMEWARHEAD]   ; Warhead
TransactMoney=0 ; integer - credits added or subtracted
```

### Reveal map for owner on impact

![image](https://cdn.discordapp.com/attachments/773636942775582720/803047875944775680/revealwarhead.gif)

*SpySat=yes on [NUKE] warhead reveals the map when nuclear missile detonates*

- Warheads can now reveal the entire map on impact.
- Reveal only applies to the owner of the warhead.

In `rulesmd.ini`:
```ini
[SOMEWARHEAD] ; Warhead
SpySat=no     ; boolean
```

### Shroud map for enemies on impact

- Warheads can now shroud the entire map on impact.
- Shroud only applies to enemies of the warhead owner.

In `rulesmd.ini`:
```ini
[SOMEWARHEAD] ; Warhead
BigGap=no     ; boolean
```