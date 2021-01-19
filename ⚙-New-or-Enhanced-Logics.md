This page describes all the engine features that are either new and introduced by Phobos or significantly extended or expanded.

## TechnoTypes

## Buildings
### Extended building upgrades logic

`image stub`

- Building upgrades now can be placed on own buildings, on allied buildings and/or on enemy buildings. These three owners can be specified via the respective tag, comma-separated. When upgrade is placed on building, it automatically changes it's owner to match the building's owner.
- One upgrade can now be applied to multiple buildings via the respective tag, comma-separated.

In `rulesmd.ini`:
```ini
[UPGRADENAME]       ; BuildingType
PowersUp.Owner=Self ; list of owners (Self, Ally and/or Enemy)
PowersUp.Buildings= ; list of BuildingTypes
```

## Vehicles
### Deployed.RememberTarget= - Remember target when deployed

- Vehicle to building deployers will keep their target when deploying.

In `rulesmd.ini`:
```ini
[TECHNOTYPE]                 ; VehicleType
Deployed.RememberTarget=yes  ; boolean
```

## Warheads
### TransactMoney= - Generate credits on impact

![image](https://media.moddb.com/cache/images/mods/1/30/29781/thumb_620x2000/hackerfinallyworks.gif)  
*TransactMoney [CnC: Rise of the East](https://www.moddb.com/mods/riseoftheeast)*

- Warheads can now give credits to its owner at impact.

In `rulesmd.ini`:
```ini
[WARHEAD]                ; Warhead
TransactMoney=0          ;integer - credits
                         ;This many credits are added to warhead owner's credits when the warhead detonates.
                         ;Use a negative number to subtract credits.
                         ;Defaults to 0
```
### SpySat= - Reveal map for owner on impact

- Warheads can now reveal the entire map on impact.
- Reveal only applies to the owner of the warhead.

In `rulesmd.ini`:
```ini
[WARHEAD]                 ; Warhead
SpySat=yes                ;boolean
                          ;Reveals the map to the warhead owner when the warhead detonates.
                          ;Defaults to no
```
### SpySat= - Shroud map for enemies on impact

- Warheads can now shroud the entire map on impact.
- Shroud only applies to enemies of the warhead owner.

In `rulesmd.ini`:
```ini
[WARHEAD]                 ; Warhead
BigGap=yes                ;boolean
                          ;Shrouds the map for all opponents when the warhead detonates.
                          ;Defaults to no
```