Our system of saves allows us to save a game. So we can keep in memory the settings, the progression of the player, etc...

We using [json parser](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Json-Parser) to modify and read .JSON files.

# JSON
## Example
Our saves are written in a .JSON file like the following:
```json
{
	"save_file": {
		"path": "saves/save1.json",
		"format": "json",
		"name": "save1",
		"played": false
	},
	"settings": {
		"game_language": "fr",
		"window_mode": 1,
		"keys": {
			"up": 25,
                        [...]
		}
	},
	"player": {
		"pos": {
			"x": 189,
			"y": 191
		},
		"hp": 30,
        [...]
}
```

## Values saves
- save_file:
    - `path`
    - `format`
    - `name`
    - `played`
- settings:
	- `game_language`
	- `window_mode`
	- keys:
	    - `up`
		- `down`
		- `left`
		- `right`
		- `interact`
		- `choice1`
		- `choice2`
		- `inventory`
		- `escape`
- player:
	- pos:
		- `x`
		- `y`
	- `hp`
	- `hunger`
	- inventory:
		- `items`
- game:
	- `actual_map`
- game_timeline:
	- `npc_interactions`
	- `quests_in_progress`
	- `quests_completed`
	- `chests_opened`

# System
## Init
At the launch of the game we initialize all the value to a default value.
```c
void init_player(rpg_t *rpg)
{
    [...]
    player->pos = (sfVector2f){0, 0};
    [...]
}
```
Then when the player load a save, we modify all saved value to json file's values.
```c
int load_player(player_t *player, parsed_data_t *data)
{
    [...]
    player->pos.x = jp_search(data, "pos.x")->value.p_int;
    player->pos.y = jp_search(data, "pos.y")->value.p_int;
    [...]
}
```

## Functions
### Load
```c
int load_save(rpg_t *rpg, char *path);
```

### Save
```c
void save_game(rpg_t *rpg)
```

## Examples
### Game Timeline
If a player save the game, he need to comeback at the same point.

So if the player complete a quest, we need to save it in the file.

```c
void save_quests_completed(rpg_t *rpg)
{
    [...]
    jp_search(data, "game_timeline.quests_completed")->value.p_arr = my_arr;
    jp_write(rpg->save->path, data);
    [...]
}
```

```json
[...]
"quests_completed": [
	"quest"
],
[...]
```