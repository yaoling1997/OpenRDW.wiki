For passive haptics setting, you can check _**Global Configuration**_ -> _**Passive Haptics**_ -> _**If Passive Haptics**_. You also need to set the _**Physical Target Transforms**_ in advance, and each target responds to a specified avatar with the same id number. Therefore, the number of the targets should be no fewer than the number of avatars.

![Passive Haptics Setting](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Passive%20Haptics/Passive%20Haptics.png?raw=true)

When running, the physical target will be shown as a green arrow for each avatar.

![passive haptics walking demo](https://github.com/yaoling1997/OpenRDW/blob/main/Figures/Passive%20Haptics/passive%20haptics%20walking.png?raw=true)

Additionally, extra data like position error and angle error will be recorded in the final CSV file.