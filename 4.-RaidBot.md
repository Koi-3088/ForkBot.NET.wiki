**RaidLog** - If set to `True`, will make a text file with raid info for OBS.

**AirplaneQuitout** - If set to `True`, it will enable airplane mode toggle for hosting raids. `USB-Botbase` required. 

If `AutoRoll` is disabled, the bot will alternate between airplane and closing out, depending if players ready up in time.

If `AutoRoll` is enabled, the bot will close out the game instead, because we want to keep rolling.

If `AutoRoll` is enabled and `AutoRollSpecies` is specified, and the bot rolled that species, bot will quit out a lobby if players don't ready up in time and exclusively use airplane mode to exit raids because we want to keep the soft lock.

**AutoRoll** - If set to `True`, the bot will skip three days before hosting a raid.

**AutoRollSpecies** - If specified, and `AutoRoll` is enabled, the bot will soft lock on the selected species once rolled. Airplane mode required.

**Note: Airplane hosting (and, by extension, Soft Lock hosting) requires usb-botbase at the moment. Also, as of DenBot's release, you need to use a modified sys-botbase or usb-botbase for AutoRoll to work correctly (both are linked in page 9).**