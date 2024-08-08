#### Equipment Loadout Support for ModAccessory Slot

- Changing ModAccessorySlots to use equipment loadouts by default could be seen as a breaking change by some mod creators (and/or users of mods) if they actually want to offer a shared accessory slot. E.g. wing slot. How to handle?
- Should `ModAccessorySlot` have a flag for mod creators to choose whether the slot supports equipment loadouts or is shared between loadouts?
- Try to find a better architecture to support mods that add additional loadouts like this one https://github.com/pbone64/ExtraLoadouts
With this mod additional ModAccessorySlots are currently shared between loadout 1 and all loadouts added by the mod
- Multiplayer not yet tested