We have created a complex modular Quest system. Quests are created using a .JSON config file.

# Json
Here you can see an example of a Quests.
```json
{
    "go_to_annia": {
        "name": "go_to_annia_name",
        "description": "go_to_annia_description",
        "type": "go_to",
        "function": "go_to_annia"
    },
    "jack_quest": {
        "name": "jack_quest_name",
        "description": "jack_quest_description",
        "type": "collect",
        "function": "jack_quest"
    }
}
```

# System
## Types
Quests can have 3 types:
- `talk` The player need to talk to someone.
- `collect` The player need to collect something.
- `go_to` The player need to go to somewhere.

Quests types change quest icon on popup.

## Init
At the launch of the game we creating all Quests.

Quests strings are not initialized at this time because we used [language system](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Languages).
```c
void init_quests(rpg_t *rpg)
{
    [...]
    while (data->next != NULL) {
        add_quest(rpg, data->value.p_obj, data->name);
        data = data->next;
    }
}
``` 

## Functions
These functions permit us to start/stop a quest.
```c
void start_quest(rpg_t *rpg, char *id);
void stop_quest(rpg_t *rpg, char *id);
```


## In-Game
With a function we can draw quest pop-up. In and out of the inventory.
```c
void draw_quests(rpg_t *rpg)
```
| In Inventory | Out Inventory |
|----|------|
| ![image](https://user-images.githubusercontent.com/114762819/232166079-d76c9fef-fc46-49db-b5af-54877961f6c2.png) | ![image](https://user-images.githubusercontent.com/114762819/232165451-7c377d28-00c4-4cfa-8d45-33b05849b849.png)|