# What's different from vanilla Arx Libertatis

[view commits](https://github.com/arx-insanity/ArxLibertatis/compare/master...arx-insanity:ArxLibertatis:insanity)

- increased precast spell slots from 3 to 9, can be activated with `number keys 1 to 9`
- the default key for cancelling an active spell have been changed from `number key 4` to `number key 0` and the `middle mouse button`
- added a 3rd options page in the main menu for the additional hotkeys
- invulnerable equipment icons on the HUD have a blue tint
- equipment damage immediately starts changing the color on the HUD as opposed to just when damage is 50% or more
- single arrows can now be fired with a bow
- single arrows are used up first before starting to use quivers
- added `durability_loss` script event which gets triggered when an equipment gets damaged
- raised the maximum number of bags the player can have from `3` to `10`
- raised the number of player face skins from `4` (`0..3`) to `10` (`0..9`) -- changed the internal id of the cheat face from `4` to `10`
- added `^buyprice` and `^sellprice` script variables for reading an entity's prices for buying and selling. `^price` only reads the buying price.
- added `setbuyprice` and `setsellprice` to set the buying and selling prices of an entity. `setprice` from the original set of commands sets both prices to the same value.
- replaced hardcoded dimensions and positions for HUD elements with some dynamic calculation allowing larger images to be used

## Changes in the save format

These changes make insanity's save files incompatible with vanilla Arx or even previous insanity versions when a new line is added to this list

- 6 additional precast spell slots for the player
- every Entity has 2 numbers stored for separate buy and sell prices instead of the single price field

## Credits

Capalin - who made a lot of research and the original set of fixes for the insanity demo using Arx Libertatis 1.21 as the base