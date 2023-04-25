The inventory is a collection of items that the player will acquire during the game. It is accessed through a menu system and includes weapons, consumables, quest items, and collectibles. The items can be equipped, unequipped, used, or discarded. The space is the inventory is limited at 16 cases.

# Json
## Player
The player inventory is define before the launch of the game in a .JSON which is the save file:
```json
[...]
"inventory": {
	"items": [
		8,
		9,
		42,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1,
		-1
	]
}
[...]
```

The numbers represent the id of the different items, and the -1 represent the empty cases.


## Items
Our items are stored in a .JSON file like the following: 
```json
[...]
    "hachoir": {
        "name": "hachoir_name",
        "id": 48,
        "description": "hachoir_description"
    },
    "couteau_de_chasse": {
        "name": "couteau_de_chasse_name",
        "id": 49,
        "description": "couteau_de_chasse_description"
    },
    "couteau_suisse": {
        "name": "couteau_suisse_name",
        "id": 50,
        "description": "couteau_suisse_description"
    },
[...]
```
The items are all linked to their relatives description in an another .JSON file like the following:
```json
    "bandage_name": {
        "en": "Bandage",
        "fr": "Bandage"
    },
    "bandage_description": {
        "fr": "un bandage qui peut etre utilise pour se soigner.",
        "en": "A bandage that can be used to heal."
    },
```
## Functions


### Examples
```c
[...]
    for (int i = 0; i < INVENTORY_SIZE; i++) {
        if (RP->inventory->items[i] >= 0 && RP->inventory->items[i] <= 114) {
            sfSprite_setTexture(RP->inventory->items_sprite[i],
            RP->assets->items_texture
            [RP->inventory->items[i]], sfFalse);
            sfSprite_setPosition(RP->inventory->items_sprite[i],
            items_pos);
            sfRenderWindow_drawSprite(rpg->glib->window->window,
            RP->inventory->items_sprite[i], NULL);
        }
        if ((i + 1) % 4 == 0) {
            items_pos.y += 35.3;
            items_pos.x = view_pos.x - 70;
        } else
            items_pos.x += 35.2;
    }
[...]
```
This function is use to print the sprite in the inventory in terms of their id.
### Call actions

```c
[...]
    rpg_t *rpg = (rpg_t *)main;
    int item = RP->inventory->items[RP->inventory->pos];
    if (item == 57 || item == 106)
        RP->hp += 4;
    if (item == 44 || item == 56 || item == 81 || item == 93 || item == 105)
        RP->hp += 8;
    if (item == 82 || item == 94)
        RP->hp += 14;
    if (item == 83 || item == 95)
        RP->hp += 20;
    if (RP->hp > 100)
        RP->hp = 100;
    remove_item_to_inventory(rpg, RP->inventory->pos);
[...]
```
This function is a call action use to give heal when precise items is use.