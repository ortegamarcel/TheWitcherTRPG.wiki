# Improved Inventory
![improved-inventory](https://user-images.githubusercontent.com/9929801/235156844-09998680-f499-4eb3-b3db-c90d8a85135f.png)
![improved-inventory-v2](https://user-images.githubusercontent.com/9929801/235195962-3e905e60-a842-4fcb-8656-59bbb2656159.png)
![improved-inventory-diagrams-and-formulae](https://user-images.githubusercontent.com/9929801/235448816-b73b1e51-7eac-4727-9f06-79a7cae36ba6.png)

* fixed columns of Valuables in inventory (no longer misaligned)  (see screenshot)
* reorganized inventory  (see screenshot)
    - introduced new sub types for valuables: quest-item and alchemical-item
    - disabled sub types of valuables: service and lodging (In my opinion they shouldn't be visible in the inventory, therefore I don't need them)
    - valuables are now organized into several sections: quest items, general, food and drinks, toolkits, clothing & containers, mounts, mount accessories
    - added new section "Alchemy" to the right column" with following sub sections: Alchemical Items, Oils, Witcher Potions & Mixtures, Mutagens, Alchemical Treatments, Substances  (see screenshot)
    - Alchemical Treatmenst are no longer shown at the Components section
* improved details panels for items (see screenshot)
    - descriptions and effects are no longer centered but left-aligned
    - added toxicity to potions and decoctions
    - fixed "Time" of potions, decoctions and oils, it is acutually the duration and not the crafting time
* Added subsections to "Components" (see Screenshot)
* Mutagens now show "Effects" and "Minor Mutations" instead of "Type" (Color) and "Source".
* If a sub section does not contain an item, the section won't appear.
* Added subsections for formulae: Alchemical Item Formulae, Witcher-Potion Formulae, Witcher-Decoction Formulae, Oil Formulae
    - showing description, if it has one
    - aligned icons (craft, edit, delete) at the top
    - showing level
* Added subsections for diagrams: Component Diagrams, Weapon Diagrams, Armor Diagrams, Elderfolk Weapon Diagrams, Elderfolk Armor Diagrams, Ammunition Diagrams, Bomb Diagrams and Trap Diagrams
    - showing level
* All "+"-icons work again
    - also when migrating "old" character sheets, some valuables and diagrams could have an empty subtype. There are now also shown
* fixed critical issue where some character sheets would not open

It comes with english and german translation.

-------------------------------------------------------------------------------

# Zoomable Images
![settings](https://user-images.githubusercontent.com/9929801/235980327-d3b409d7-22be-4613-9235-15da6a7dfab8.png)
![checkbox](https://user-images.githubusercontent.com/9929801/235980345-a876deea-5c6a-4085-9bc8-a4e6a0ba65f8.png)
![mouse-hover](https://user-images.githubusercontent.com/9929801/235980348-654d1c0a-080c-462e-b613-67a0d2afbfd7.png)
![zoom-in](https://user-images.githubusercontent.com/9929801/235980338-1b5e1e73-dd63-46a2-952e-40ac961f2457.png)

**Problem:**

Some of my players have quest items in their inventory with an relevant image. Unfortunately, there is no option for them to make it bigger.

**Changes:**

* On some item sheets there is a new "Zoomable"-checkbox. If checked, the players can click on the item image in their inventory to open it in a larger dialog.
* The dialog is resizeable and the image scales with the dialog width.
* On which item sheets the checkbox appears can be configured in the game settings. There is also the option, that only the GM can see it. (Players can still "zoom in".)
* You can also completely disable this by leaving the settings value empty
* By default it applies to "Valuable"-items and only the GM can decide, if an image is zoomable or not.
* Showing a visual indication that an item image is clickable/zoomable.
* Supports english and german

--------------------------------------------------------------------------------

# Compatibility with Token Action HUD TheWitcherTRPG
[Token Action HUD TheWitcherTRPG](https://github.com/ortegamarcel/fvtt-token-action-hud-TheWitcherTRPG) is the implementation of [Token Action HUD Core](https://foundryvtt.com/packages/token-action-hud-core) module for TheWitcherTRPG system. Unfortunately, it is not fully compatible with the [original version](https://github.com/AnthonyMonette/TheWitcherTRPG) of the system. So this feature here is a compatibility patch, if you want to use the Token Action HUD module.

---------------------------------------------------------------------------------

# Mounts do not contribute to the carried weight
![carried-weight](https://user-images.githubusercontent.com/9929801/235451350-74bc1631-8880-4b1f-9da8-114ec6b7fc01.png)
