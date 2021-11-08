If `SoftLockSpecies` is not set to None, the bot will stop rolling and host the specified species and softlock via airplane mode.

If `HardLockSpecies` is not set to None, the bot will save the game to hardlock and host the specified species.

If `GmaxLock` is `True` and `SoftLockSpecies` or `HardLockSpecies` is not None, the bot will look for the specified form.

**Note: If hosting a `HardLockSpecies` and you wish to host indefinitely, set `RolloverPrevention` to `True` and set `DaysToRoll` to `0`.**

**AirplaneQuitout** - If set to `True`, it will enable airplane mode toggle for hosting raids. `USB-Botbase` required. 

**RaidLog** - If set to `True`, will make a text file with raid info for OBS.
