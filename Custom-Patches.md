This page covers how to add a custom patch to the 2BNB Extras mod.

Firstly you will need a tool to modify textures of Arma assets. We recommend using [ArmA 3 Tools](https://store.steampowered.com/app/233800/Arma_3_Tools/) for this.

Once you have a suitable program installed, use it to open a .png file that you want to make into a patch, and save it as a .paa file. It's important that the size of the image is 512x512px.

When you have the file ready, you must upload it to Github under the 2BNB repository. One way to upload it is to use GitKraken. 

For the next step you'll have to clone the 2BNB Github repository.
Upload the .paa file into the `2bnb-extras/addons/custom_patches/img/`-folder in your cloned repository. Once it's uploaded, you will have to modify the config.cpp file located in `2bnb-extras/addons/custom_patches/` to include the patch you created. 
Once you have done this, you can commit your cloned repository and next time the mod updates your patch will be in game.
