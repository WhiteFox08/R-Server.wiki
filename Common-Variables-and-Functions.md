## Important Types

| Path                      | Description                                                                         |
|---------------------------|-------------------------------------------------------------------------------------|
| /obj/item                 | Anything you can pick up and hold.                                                  |
| /obj/item/weapon          | The vast majority of items: generally speaking anything you can smack someone with. |
| /obj/structure            | Inert structures in the world, like girders and machine frames and crates/lockers.  |
| /obj/machinery            | Machines in the world, such as computers, pipes, and airlocks.                      |
| /mob/living/carbon/human  | Humans, Plasmamen, Lizards... Any humanoid (non-Xeno) mob.                          |
| /mob/living/simple_animal | Simple, (mostly) AI controlled critters. Pets, bots, and drones are included here.  |
| /turf/simulated           | Any floor or wall with atmospherics simulation. What makes up the station.          |

## Common Functionality
### Common /obj/item variables and functions
#### Variables
| Variable Name 	| Description                                                                                                                         	|
|---------------	|-------------------------------------------------------------------------------------------------------------------------------------	|
| name          	| Item name                                                                                                                           	|
| desc          	| Item description                                                                                                                    	|
| icon          	| Icon file to use for **map/inventory** look                                                                                         	|
| icon_state    	| Icon state name from icon file to use for **map/inventory** look                                                                    	|
| lefthand_file 	| Icon file for **in hand** visual when held in left hand, same for righthand_file. Defaults to'icons/mob/inhands/items_lefthand.dmi' 	|
| item_state    	| Icon state name from left/righthand_file to use for **in hand** visual when held                                                    	|
#### Procs
- **pickup**(mob/user) - Called when item is picked up.
- **dropped**(mob/user) - Called when item is dropped. 
- **afterattack**(atom/target, mob/user, proximity_flag, click_parameters) - Called after clicking target with item inhand. proximity_flag is TRUE when the user is adjacent to the target. Will **not** be called if attackedby returns TRUE.
- **attackedby**(obj/item/I, mob/user, click_parameters) - Called when the item is attacked by item I.
- **attack**(mob/living/M, mob/living/user, def_zone) - Called when mob M is clicked with item in hand. Including ..() here is important.
- **attack_hand**(mob/user) - Called when the item is clicked with empty hand.
- **attack_self**(mob/user) - Called when the item is clicked/activated in users hand.
- **equipped**(slot) - called when item is equipped, slot is the new location.

### Common Helpers
- **get_turf**(atom/A) - Returns the turf A is ulitmately located in. Use this instead of A.loc in most situations to avoid issues with containers.
- **get_line**(turf/A,turf/B) - Returns line of turfs from A to B as a list.
- **pick_n_take**(list/L) - Picks random element and removes it from the list.
- **do_after**(mob/user, delay,) - returns TRUE after the delay if the user didn't interrupt the action by moving or changing hold items.
```
if(do_after(user,300))
    user << "Congratulations on standing still"
```
- **is_mob**(A) - returns TRUE if A is a mob. You can find whole set of is_type helpers in [_DEFINES/is_helpers.dm](https://github.com/tgstation/-tg-station/blob/master/code/__DEFINES/is_helpers.dm)

### Common mob/living variables and functions
#### Variables
#### Procs
- **AdjustBruteLoss**(amount) - Deals amount of brute damage or heals if the amount is negative. Other damage types have corresponding procs : AdjustFireLoss/AdjustToxLoss/AdjustOxyLoss/AdjustCloneLoss/AdjustBrainLoss/AdjustStaminaLoss
- **visible_message**(message) - Shows the message to the mob and all viewers nearby.