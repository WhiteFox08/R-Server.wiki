## Important Types
| Path                      | Description                                                                         |
|---------------------------|-------------------------------------------------------------------------------------|
| /obj/item                 | Anything you can pick up and hold.                                                  |
| /obj/structure            | Inert structures in the world, like girders and machine frames and crates/lockers.  |
| /obj/machinery            | Machines in the world, such as computers, pipes, and airlocks.                      |
| /mob/living/carbon/human  | Humans, Plasmamen, Lizards... Any humanoid (non-Xeno) mob.                          |
| /mob/living/simple_animal | Simple, (mostly) AI controlled critters. Pets, bots, and drones are included here.  |
| /turf/simulated           | Any floor or wall with atmospherics simulation. What makes up the station.          |

## Important Helpers
- **get_turf**(atom/A) - Returns the turf A is ulitmately located in. Use this instead of A.loc in most situations to avoid issues with containers.
- **get_line**(turf/A,turf/B) - Returns line of turfs from A to B as a list.
- **pick_n_take**(list/L) - Picks random element and removes it from the list.
- **do_after**(mob/user, delay,) - returns TRUE after the delay if the user didn't interrupt the action by moving or changing hold items.
```
if(do_after(user,300))
    user << "Congratulations on standing still"
```
- **is_mob**(A) - returns TRUE if A is a mob. You can find whole set of is_type helpers in [_DEFINES/is_helpers.dm](https://github.com/tgstation/-tg-station/blob/master/code/__DEFINES/is_helpers.dm)

### `/obj/item`(s)
#### Common Variables
| Variable Name  | Description                                                                                           |
|----------------|-------------------------------------------------------------------------------------------------------|
| name           | The name that appears in the world (and on mouseover if no description is defined).                   |
| desc           | Flavor text which appears on mouseover and on examine.                                                |
| icon           | The icon file to use for the map/inventory appearance of an atom.                                     |
| icon_state     | The icon state name to be used (if the `icon` file has multiple).                                     |
| lefthand_file  | The icon file to use for the in-hand apperance (defaults to 'icons/mob/inhands/items_lefthand.dmi').  |
| righthand_file | The icon file to use for the in-hand apperance (defaults to 'icons/mob/inhands/items_righthand.dmi'). |
| item_state     | The icon state to be used for both the left and right hand in-hand icon files.                        |

#### Common Procs
| Proc Name/Signature                                                         | Called when...                                                                                        |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| pickup(mob/living/user)                                                     | ...a mob picks up an item.                                                                            |
| dropped(mob/living/user)                                                    | ...a mob drops an item.                                                                               |
| equipped(mob/living/user, slot)                                             | ...a mob equips an item to an inventory slot (note that hands count as slots).                        |
| attack_self(mob/living/user)                                                | ...a mob activates an item/clicks on it in their inventory.                                           |
| attack_hand(mob/living/user)                                                | ...a mob clicks something with an empty hand.                                                         |
| attackedby(obj/item/I, mob/user, click_parameters)                          | ...something is attacked with item `I`.                                                               |
| attack(atom/target, mob/living/user, def_zone)                              | ...`src` is used to attack (click on while holding) `target`.                                         |
| afterattack(atom/target, mob/living/user, proximity_flag, click_parameters) | ...`target` is attacked with `src`. `proximity_flag` is `TRUE` when the user is adjacent to `target`. |

### Common mob/living variables and functions
#### Variables
#### Procs
- **AdjustBruteLoss**(amount) - Deals amount of brute damage or heals if the amount is negative. Other damage types have corresponding procs : AdjustFireLoss/AdjustToxLoss/AdjustOxyLoss/AdjustCloneLoss/AdjustBrainLoss/AdjustStaminaLoss
- **visible_message**(message) - Shows the message to the mob and all viewers nearby.