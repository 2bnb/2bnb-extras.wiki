It is possible to change the names of certain locations on a map! For instance, the city "Kavala" on Altis could be renamed to "Spirit of the Winds" and would then be shown as that on the player's map.

# Steps to renaming a location

## Find out the name of the place
First we need to find out the name, and the classname of the place that we want to rename. If you're looking to change the name of an Altis location, for instance, then look for the `altis_map.pbo` file, under `Arma 3/Addons/map_altis.pbo` and check the `config.bin` file for the `Names` class. All the location names are inside that.

> Note: You'll need to convert the `.bin` file to a readable format using the "CfgConvert" tool from "Arma 3 Tools" (download from Steam).

## Add the names to the 2BNB Extras mod
In `2bnb-extras/addons/maps` you'll need to make an `*.hpp` file with the new name of the map you want to make changes on. Then just fill in the blanks of the below format:

```c
class CfgWorldList {
	class [New_Name];
};

class CfgWorlds {
	class [Original_Name];
	class [New_Name] : [Original_Name] {
		author = "[Your name, for the credit]";
		description = "[New Name]";

		class Names {
			class [Classname of existing city] {
				name = "[New City Name]";
			};
		};
	};
};
```

In the `Names` class, you can add renames to the map locations. Add the names in this format:

```c
class Kavala {
	name = "My new awesome name!";
};
```

This should eventually look like this example:

```c
class CfgWorldList {
	class New_Altis;
};

class CfgWorlds {
	class Altis;
	class New_Altis : Altis {
		author = "Arend";
		description = "New Altis";

		class Names {
			class Kavala {
				name = "New Kavala";
			};
			class Neochori {
				name = "Neochorianus";
			};
		};
	};
};
```

Then in the `config.cpp` file, you MUST put a reference to the file you just made:

```c
class CfgPatches {
	class bnb_ex_maps {
		name = "2BNB Extras - Maps";
		units[] = {};
		weapons[] = {};
		requiredAddons[] = {
			"map_altis",
			"[original map PBO name]"
		};
		author = "2nd Battalion, Nord Brigade";
		authors[] = {
			"Arend"
		};
	};
};

#include "new_altis.hpp";
#include "[new map name].hpp";
```

(Replace all square brackets `[]` with the appropriate details)