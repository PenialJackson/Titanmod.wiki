# **Extracting Titanmod**

Extracting the gamemode (or installing it locally in any manner) is going to be required to do almost anything that you find in the guides below. This is relatively simple to do:

1. Go to the `Program Files (x86)\Steam\steamapps\workshop\content\4000\3002938569` directory  and select `gmpublisher.gma` (this is the Titanmod addon file.)
2. Go to your Garry's Mod local files (either by right-clicking GMOD on Steam and selecting 'Manage -> Browse local files', or by navigating to `Program Files (x86)\Steam\steamapps\common\GarrysMod` directory.
3. Go to the `bin` folder in the GMOD local files, and scroll down until you see `gmad.exe`.
4. Drag and drop the `gmpublisher.gma` file from step 1 onto `gmad.exe`, this will generate a folder with the contents of the gamemode, rename this folder to `Titanmod`
5. Return to your GMOD local files and open the `garrysmod/addons` folder, move the Titanmod folder that you generated into this directory.
6. Launch Garry's Mod and disable/uninstall the Titanmod gamemode (**NOT** the content or map addons) from the Addons menu

Congratulations, you have now installed a local version of Titanmod, and are now able to freely modify the code.

*When Titanmod has an update, you will need to repeat this process to receive the new features and changes, this will revert any changes that you made, so keep a backup of the specific things that you changed*.

*This method was tested on a Windows 10 22H2 machine, but this should work on any other operating system*.



# **Adding/removing weapons**

If you want weapons from other addons to appear in loadouts, you will need to fill out a entry for the weapon in the config:

1. Open the config file (`gamemodes/titanmod/gamemode/config.lua`)
2. Navigate to the **WEAPONS** portion of the config file (this is easy to spot, just look out for a bunch of code that starts with `weaponArray`)

To add a weapon:
1. Copy the last line of the weaponArray table and paste it below said line, increase the ID by 1 from its previous number (if `weaponArray[132]` was the copied line, the line below it that you pasted should be `weaponArray[133]`.)
2. Fill out all of the required keys (item ID, print name, loadout slot, and category)
- Item ID: This is the ID of the weapon, you can get this by right clicking a weapon in the spawn menu and pressing 'Copy to clipboard'.
- Print Name: This is the actual name of the weapon, just use that.
- Loadout Slot: You **NEED** to pick between `primary`, `secondary`, `melee` or `gadget`, this should be self explanitory.
- Category: Not required, but allows your weapon to be used in gamemodes like Shotty Snipers, find a category that a similar preinstalled weapon uses and copy that.

To remove a weapon:
1. Delete the line for the weapon that you do not want to appear in loadouts


