This page covers how to add a custom patch to the 2BNB Extras mod.

1. Choose your image! - It's important that the size of the image is 512x512px. Make it slightly darker than how you want it to be displayed, because Arma 3 will automatically make it a bit brighter for some stupid reason.
1. Convert your image - make it worthy for Arma 3, by converting the image into .PAA format, which Arma 3 understands. You can use the online [Image to PAA converter by GRAD](https://paa.gruppe-adler.de/).
1. Either [make an issue](https://github.com/2bnb/2bnb-extras/issues/new) or upload directly to the 2BNB Extras Github repository:  
    a. Make an issue - If you make an issue, it'll take longer to implement, and one of the developers will need to implement it for you  
    b. Upload directly - This will involve you downloading the 2BNB Extras code repository, editing a couple of things, adding the image, and then uploading the changes in a "commit". Instructions for all this is below.  
1. Notify a developer that you've done whatever you did

### If Uploading directly
1. [Clone](https://github.com/2bnb/2bnb-extras.git) the 2BNB Extras respository using either [Github for Desktop](https://desktop.github.com/) or [GitKraken](https://www.gitkraken.com/download)
1. Find the place that the software cloned the 2BNB Extras repository to
1. Place the `.paa` version of the image file into the `2bnb-extras/addons/custom_patches/img/` folder
1. Modify the `config.cpp` file located at `2bnb-extras/addons/custom_patches/config.cpp` and add this code, changing the relevant parts to what you need:  
```c
	class BNB_ES_[capitalised name]
	{
		displayName="[capitalised name]";
		author="[Your name]";
		texture="x\bnb_es\custom_patches\img\[lowercase filename.paa]";
	};
```
for example:  
```c
	class BNB_ES_Wales
	{
		displayName="Wales";
		author="Arend";
		texture="x\bnb_es\custom_patches\img\wales.paa";
	};
```
5. "Commit" the changes you made - this is essentially just saving it to the repository on your computer
5. "Push" the changes to "remote" - this is uploading the "commits" you made, to the server ("remote")
Once you have done this, the next time the mod updates your patch will be in game.
