# Part Mechanics
**Base Description:** Each weapon is broken down into basic parts:
1. Handle - Each weapon has **ONE MAIN** handle, these can basically be broken down to consist of One-Handed, Two-Handed, or One-and-a-half-Handed.
2. Sharp - Sharp parts mostly consist of points or blades, for either a Piercing Attack (Points, Blades if they are the last part) or a Slash Attack (Blade)
3. Blunt - Blunt parts mostly consist of Handles (Not including the handle the player holds), Clubs, and Balls, most of which use a Blunt Attack.
4. Extra - Extra parts consist of Bindings, Chains, Leather, etc.. Extra parts main purpose is to grant additional stats to the weapon.

Each Weapon has a minimum requirement of a Handle, and atleast one of the other parts (including a second handle).
These Combinations can be used to make weapons such as:
1. Dagger = 1H Handle + Blade
2. Sword = 1H Handle + Blade + Blade
3. Greatsword = 2H Handle + Blade + Blade
4. Ball and Chain = 2H Handle + Chain + Ball
5. Axe-Sword-Combo? = 1H Handle + Blade + Blade + Axe Head
***

# Crafting Mechanic
**Base Description:** The Crafting Menu would consist of:
1. A Inventory Tab: Shows all available parts that are present in your inventory.
2. A Build Grid: Allows the player to Drag-and-Drop parts from the Inventory Tab, which then can be organized and placed on the Build grid, using a Snapping feature to connect parts.
3. Zoom Buttons: For people who decide 100+ Blade long swords is a good idea.
4. ?WIP Builds: If you do not have all the parts to complete your weapon, it will save a blueprint to resume crafting.
***

# Stat Mechanics
**Base Description:** Each Weapon, depending on the parts used and how many used, will affect the given stats of a weapon. These stats will also be modified based on the Players stats. Here is a table of some of the Weapon Stats:

| **STATS** | **DESCRIPTION** |
| -------- | --------------- |
| ATK | Attack [ATK] is the _computed_ damage number that the weapon will inflict on hit. |
| BLK | Some weapons will come with Guards that can sometimes block damage. Block [BLK] represents a % of receiving no damage. |
| RNG | From the handle to the longest point on your weapon will determine the Range [RNG] stat. Multiple range stats may be on your weapon if multiple length arms of your weapon are built. |
| SPD | Speed [SPD] is the _computed_ stat that is based off the players strength [STR], and the number of parts on your weapon.
| PIER* | Pierce [PIER] Type for your weapon will allow you to damage all enemies in range on a linear path in front of your weapon. |
| SHRP* | Sharp [SHRP] Type for your weapon will allow you to damage the closest enemies to you, from a wide angle in front of your enemies (angled AOE). |
| BLNT* | Blunt [BLNT] Type for your weapon will allow you to damage the closest enemy in front of you, but has a higher ATK stat. |

_* Is not a stat on all weapons._
***

# Technical Information / Requirements
**_These are not finalized!_**

**CRAFTING:**
* [BEYOND PROTOTYPE] Each joint of a part can have multiple additional parts/arms attached to them.
* [BEYOND PROTOTYPE] Each part can be angled before/after attaching to a joint
* Free-Form Placement for Crafting only for the Main Handle.
* Parts dragged onto the Build section and not snapped to a previous part will return to inventory.

**STATS:**
* ATK will be computed based on how many arms a weapon has (I.E. Bopples Two Bladed Sword Demonstration), and SPD stat.
* Weapons that are 2H will slow SPD, but will double ATK (since STR will be doubled due to two hands).
* SPD is computed from the STR stat divided by the # of parts.
* Multiple RNG stats represents multiple length blades, such as a greatsword with a dagger blade attached to the handle as well.
* PIER type weapons will have a hitbox of a narrow cylinder, length based on RNG. This weapon has average damage.
* SHRP type weapons will have a hitbox of a wide cone, length based on RNG, but rather than damaging everyone in the hitbox, only attacks nearest enemies in that range. This weapon has average damage.
* BLNT type weapons will have a rectangular hitbox, length based on RNG, but stops swinging on the first contact. This weapon has the highest damage.
***