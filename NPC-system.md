We have created a complex modular NPC system. NPCs are created using a .JSON config file.

NPCs have double choice dialogues, so we can have as many endings as we want

# JSON
Here you can see an example of a NPC.
```json
"little_girl": {
        "name": "Annia",
        "map": "resources/maps/grocery_store.json",
        "pos": {
            "x": 160,
            "y": 65
        },
        "texture_path": "resources/assets/npc/annia.png",
        "default_dialog": "default",
        "one_time": true,
        "dialogues": [
            {
                "name": "default",
                "text": "annia_default",
                "options": null,
                "function": null
            },
            {
                "name": "discovery",
                "text": "annia_discovery",
                "options": [
                    {
                        "text": "annia_discovery_help",
                        "next": "help"
                    },
                    {
                        "text": "annia_discovery_ignore",
                        "next": "ignore"
                    }
                ],
                "function": null
            },
    [...]
```

# System
## Init
At the launch of the game we creating all NPC.

Dialogues strings are not initialized at this time because we used [language system](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Languages).
```c
void init_npcs(map_t *map, char *path, rpg_t *rpg)
{
    parsed_data_t *data = jp_parse(path);
    map->npcs = NULL;

    while (data->next != NULL) {
        if (my_strcmp(jp_search(data->value.p_obj,
            "map")->value.p_str, map->map_path) == 0)
            add_npc_to_linked_list(map, data->value.p_obj, rpg);
        data = data->next;
    }
}
```

## Functions
This function permit us to start a dialogue with a NPC.
```c
void start_dialogue(rpg_t *rpg, npc_t *npc)
```
And an other function permit us to change to the next dialogue.
```c
void next_dialogue(rpg_t *rpg, int choice)
```

## Call actions
In each dialogue we have a `function` option. This option permit us to call an action when is dialogue is finished.
### Json file
```json
{
    "name": "jack_discovery_nolisten_yes",
    "text": "jack_discovery_nolisten_yes",
    "options": null,
    "function": "jack_start_quest"
}
```
### Call action file
```c
void jack_start_quest(void *main)
{
    rpg_t *rpg = (rpg_t *)main;
    start_quest(rpg, "jack_quest");
}
```
Discover [quest system](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Quests-sytem).

## In-Game
In-game when you are in a dialogue we draw a popup with the NPC text.

And if a dialogue has options they are draw to. Else just an escape message is draw.
![image](https://user-images.githubusercontent.com/114762819/232161495-d9003112-e582-40d8-a676-6062b36e85ab.png)

### Without option
```json
{
    "options": null,
}
```
### With options
```json
"options": [
    {
        "text": "annia_discovery_help",
        "next": "help"
    },
    {
        "text": "annia_discovery_ignore",
        "next": "ignore"
    }
]
```
