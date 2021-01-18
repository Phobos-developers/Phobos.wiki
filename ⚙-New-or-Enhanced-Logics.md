This page describes all the engine features that are either new and introduced by Phobos or significantly extended or expanded.

## TechnoTypes

## Buildings
### Extended building upgrades logic

`image stub`

- Building upgrades now can be placed on own buildings, on allied buildings and/or on enemy buildings. These three owners can be specified via the respective tag, comma-separated. When upgrade is placed on building, it automatically changes it's owner to match the building's owner.
- One upgrade can now be applied to multiple buildings via the respective tag, comma-separated.

```ini
; default values are specified to the right of equals sign
; value type is described in comment 
[BUILDINGTYPE]
PowersUp.Owner=Self ; list of owners (Self, Ally and/or Enemy)
PowersUp.Buildings= ; list of BuildingTypes
```

to be continued