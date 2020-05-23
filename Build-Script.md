The build script allows us to pack the mod into the appropriate format, with bisign keys and any extra files, by simply typing a command.

Check installation instructions [here](https://github.com/2bnb/2bnb-extras#install).

## How to use it
### To build the mod
1. Double click on the file `tools\make.ps1`
    This should open a powershell console that does stuff. It will give feedback on what it's doing and if there are any errors.
1. Load the mod (now located in `.build\@2BNB Framework`) into the Arma 3 launcher by dragging it in.

### To remove things
The build script allows the flag `-remove [category]`, where `[category]` can be anything from this list:
1. all - All files within the `.build` folder
1. extras - All files that are not keys or addons
1. addons - All addon files within `.build\@2BNB Framework\addons`
1. cache - The cache within `.build\cache`

However, this requires going into a powershell console, finding the `tools\make.ps1` file and then typing `.\make.ps1 -remove [x]`.

E.g. to remove all
```
.\make.ps1 -remove all
```