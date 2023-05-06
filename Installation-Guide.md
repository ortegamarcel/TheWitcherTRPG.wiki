# Replace original with development version
Here is an installation guide on how to use this "development" version of The Witcher TRPG system by replacing the original version.

1. If you have the original version installed, you need to delete it. `<root*>/systems/TheWitcherTRPG`. Otherwise you can skip this step.
    1.1 Alternatively, you can also rename it (that will show an error when you start foundry), which means this version won't work anymore or
    1.2 `Ctrl-x` + `Ctrl-v` to move it to a different location outside your foundry-folder*, so you have a backup if something goes wrong.
2. [Download the ZIP-file](https://github.com/ortegamarcel/TheWitcherTRPG/archive/refs/heads/develop.zip) of the development version
3. Unpack it and put the `TheWitcherTRPG-develop`-folder into `<foundry-folder*>/systems`.
4. Rename the systems folder from `TheWitcherTRPG-develop` to `TheWitcherTRPG`.

**All your old world should still work, but they will use the new develop version now.** To go back to the original version you can always delete the folder from systems and put back the old one (if you used step 1.2) or reinstall it via the Foundry Setup. You might loose some settings you have changed if you reinstall it.

# Install TheWitcherTRPG-Develop as own system

1. On Foundry VTT's Configuration and Setup screen, go to Game Systems
2. Click Install System
3. In the Manifest URL field, paste: https://github.com/ortegamarcel/TheWitcherTRPG/releases/latest/download/system.json
4. Click Install next to the pasted Manifest URL

------------------------------------------------------------------------------------------------------------------------

*The location of all your foundry files and data. Here you should have at least a `modules`, `systems` and `worlds` folder.