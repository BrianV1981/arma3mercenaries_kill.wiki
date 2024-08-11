# Installation Instructions

To integrate the **arma3mercenaries Killfeed, Reward, and Death Marker System** into your Arma 3 mission, follow these steps:

## 1. Download the Repository
* Clone or download the repository from GitHub:
  * [arma3mercenaries_kill](https://github.com/BrianV1981/arma3mercenaries_kill)

## 2. Integrate into Your Mission

### New Mission:
1. Merge the entire contents of the `arma3mercenaries_kill` repository folder into your mission folder.
2. Ensure that the files are placed in the appropriate directories (`your mission/scripts/kill/` folder).
3. Be careful not to try and use my description.ext and my init.sqf files. the ones in this repository are only examples of how to configure the respective files.

### Existing Mission:
1. Merge the contents of the `arma3mercenaries_kill` repository into your existing mission folder.
2. Verify that the `scripts/kill/` folder is correctly integrated with your existing mission folder.

## 3. Update Your Mission Files
1. Be careful not to overwrite your init.sqf file. the one in this repository is only an example of how to configure the respective files.

Add this line of code to your mission init.sqf in you main mission folder:
```cpp
#include "scripts\kill\arma3mercenaries_killCfg.hpp"
```

Add this line of code to your mission XEH_postInit.sqf in your main mission folder:
```cpp
execVM "scripts\kill\arma3mercenaries_kill_XEHCfg.sqf";"
```
