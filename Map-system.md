# Tiled
## Tiles layers
![image](https://user-images.githubusercontent.com/114762819/232140500-0faf9d1e-db79-4e08-890f-c2bd18f56821.png)

For our game use perspective. So we need to draw layers in a certain order to create this effect.
Tiles layers are separated in 3 types:
- top
- mid
- down

**DOWN** layers are always draw before the players and others layers (used for floors)

**MID** layers are draw using their `z-index` order. So with a while loop we check all layers `z-index` and if the value is < than player `z-index` we drawing these layers. Then the player is draw and we doing the same for all layers than `z-index` is > than player.

![image](https://user-images.githubusercontent.com/114762819/232141783-61028d26-606e-4712-a8fd-caa69e4c6554.png)


**TOP** layers are always draw after the players and others layers (used for roofs)
![Untitled drawing(2)(1)](https://user-images.githubusercontent.com/114762819/232141720-0cdc360f-ba52-4a7f-9e68-889bb933c06c.png)


On tiles, we drawing our objects with the same `z-index` on the same layer.
![Untitled drawing(3)(1)](https://user-images.githubusercontent.com/114762819/232141460-87dcdfd2-e475-46d1-b460-400a622e82b3.png)

## Objects layers
Objects are using in our game to create interactions. Objects don't have a texture.

![image](https://user-images.githubusercontent.com/114762819/232142137-eda827d8-84fc-4d0e-8c93-477a8ed590dc.png)

![image](https://user-images.githubusercontent.com/114762819/232142202-f527d9b7-6d93-445f-97a9-a6a42b9505ce.png)

For example in this map, you can see in blue, interactions zones.

![image](https://user-images.githubusercontent.com/114762819/232142482-92f7432c-0efe-48bb-a98d-10189dbff23b.png)
```c
draw_layer_by_class(tmp, rpg, "down");
draw_layer_by_order(tmp, rpg, 0);
draw_player(rpg);
draw_layer_by_order(tmp, rpg, 1);
draw_layer_by_class(tmp, rpg, "top");
```

Objects have properties:
- name
- x,y
- width, height

`name` is used to call an action when the player enter and exit a zone.

```c
interactions_t *get_interactions_array(void)
{
    interactions_t inte_array[] = { [...]
        {"s_grocery", s_grocery, s_grocery_exit} // { "OBJECT_NAME", FUNC_ENTRY, FUNC_EXIT }
    [...] };
    interactions_t *inte = malloc(sizeof(interactions_t) *
        (sizeof(inte_array) / sizeof(interactions_t)));
    for (long unsigned int x = 0; x < sizeof(inte_array) /
        sizeof(interactions_t); x++) {
        inte[x].name = inte_array[x].name;
        inte[x].func = inte_array[x].func;
        inte[x].on_exit = inte_array[x].on_exit;
    }
    return inte;
}

void exe_interaction_functions_entry(tiled_object_t *tmp, rpg_t *rpg)
{
    interactions_t *interactions = get_interactions_array();

    for (int i = 0; interactions[i].name; i++) {
        if (my_strcmp(tmp->name, interactions[i].name) == 0) {
            interactions[i].func(rpg, tmp->pos);               // FUNC EXECUTION
            return;
        }
    }
}
```

### Interaction types
We have 3 types of interactions:
- `sounds` to play a sound when a player enter and stop it when player exit it
- `lore` to display a lore text
    - `paper`
    - `narrative`
- `action` to call another type of action: chests, doors, ect..

| Name | Screen Zone | Screen Result |
|---|---|---|
| Paper | ![image](https://user-images.githubusercontent.com/114762819/233784973-70ab8e46-2170-45e6-8c16-e71238d2ecf7.png) | ![image](https://user-images.githubusercontent.com/114762819/233784982-d41171a5-b518-46b0-a3c7-80db49ac65ee.png) |
| Narrative | ![image](https://user-images.githubusercontent.com/114762819/233785002-f8abbf75-2b08-41e4-b274-1aea7c3078d3.png) | ![image](https://user-images.githubusercontent.com/114762819/233785012-bed0a81b-270a-4aef-a5d4-211e952ece87.png) |
| Sound | ![image](https://user-images.githubusercontent.com/114762819/233785069-a1b3f44a-1bee-4b1b-b71c-939f2a9c2792.png) | Playing a sound |
| Action | ![image](https://user-images.githubusercontent.com/114762819/233785103-b1c0b492-6f85-4497-9208-41d48bd887f0.png) | Calling an action |






# System
## Collisions
| :information_source: | [How to create collisions on tiles](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Tiled#collisions) |
|----|------|

### Init

Our collisions depend on a tileset. When we creating a map we creating a linked list of all our textures.
```c
void create_colision(parsed_data_t *tmp_arr, tile_t *tile)
{
    tiled_object_t *tmp = malloc(sizeof(tiled_object_t));
    if (!tmp)
        return;
    tmp->id = jp_search(tmp_arr, "id")->value.p_int;
    tmp->pos = (sfVector2f){
        jp_search(tmp_arr, "x")->value.p_float,
        jp_search(tmp_arr, "y")->value.p_float
    };
    tmp->width = jp_search(tmp_arr, "width")->value.p_float;
    tmp->height = jp_search(tmp_arr, "height")->value.p_float;
    tmp->next = tile->colisions;
    tile->colisions = tmp;
}
```

### Checking
When the player is moving, we not checking all collisions but only the tile where the player are going.

```c
int check_tile_colisions(tile_t *tile, rpg_t *rpg, map_t *map, int index)
{
    tiled_object_t *tmp = tile->colisions;
    sfVector2f pos2;
    sfRectangleShape *col = sfRectangleShape_create();
    sfFloatRect rect1 = sfRectangleShape_getGlobalBounds(RPH);
    sfFloatRect rect2;

    while (tmp) {
        pos2.x = (index % map->map_width) * map->tile_width + tmp->pos.x;
        pos2.y = (index / map->map_width) * map->tile_height + tmp->pos.y;
        sfRectangleShape_setPosition(col, (sfVector2f){pos2.x, pos2.y});
        sfRectangleShape_setSize(col, (sfVector2f){tmp->width, tmp->height});
        rect2 = sfRectangleShape_getGlobalBounds(col);
        check_tile_colisions_draw(rpg, col);
        if (sfFloatRect_intersects(&rect1, &rect2, NULL))
            return 1;
        tmp = tmp->next;
    }
    sfRectangleShape_destroy(col);
    return 0;
}
```

You can draw collisions using `-d` option.
![simplescreenrecorder-2023-04-14_22 43 58](https://user-images.githubusercontent.com/114762819/232151351-f138650a-2688-445f-a795-61dff66f58c8.gif)

## Drawing
To draw a map we using a command with map path.
```c
void draw_map(map_t *maps, char *to_find, rpg_t *rpg)
```
This command draw layers by order, described [above](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Map-System#tiles-layers).
Each tile's (16px * 16px) sprite are draw starting by top left. We drawing only visible sprites with the following function.
```c
void draw_layer(rpg_t *rpg, layer_t *layer)
{
    sfVector2f center = sfView_getCenter(rpg->player->view->view);
    sfVector2f size = sfView_getSize(rpg->player->view->view);
    sfFloatRect rect = {
        (center.x - size.x / 2) - 16, (center.y - size.y / 2) - 16,
        size.x + 16, size.y + 16
    };
    int x;
    int y;

    for (int i = 0; i < layer->height * layer->width; i++) {
        x = i % layer->width * 16;
        y = i / layer->width * 16;
        if (sfFloatRect_contains(&rect, x, y) == sfTrue)         // CHECK IF THE SPRITE IS VISIBLE BY THE PLAYER
            sfRenderWindow_drawSprite(rpg->glib->window->window,
                layer->sprites[i], NULL);
    }
}
```
