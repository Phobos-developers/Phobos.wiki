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

- Warheads can now give credits to the owner of the TechnoType firing it.

In `rulesmd.ini`:
```ini
[WARHEAD]                 ; Warheads
TransactMoney=yes         ;(integer - credits)
```