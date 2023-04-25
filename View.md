Our bigger map is `152 tiles * 109 tiles` (16px * 16px per tiles) so we need to zoom in to have a better display for the player.

Our player is center on this view.

# Optimization
For game optimization we don't displaying 16568 tiles, we only drawing visible tiles.

Read [drawing map](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Map-System#drawing) page to see how we drawing only visible tiles.

# Animation
Zoom-in/out are used during dialogues. For introduce a dialogue we using a zoom-in.
![simplescreenrecorder-2023-04-14_23 30 54](https://user-images.githubusercontent.com/114762819/232158584-9d07323c-5520-4f2f-adf9-90ed2cc83567.gif)

## Function

This function is used for view animation.

```c
void zoom_view(rpg_t *rpg, float value, float time)
```

`value` is the value of the zoom.

`time` is the zoom duration.