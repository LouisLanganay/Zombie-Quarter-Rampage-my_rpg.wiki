Our sound system use [glib](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki).

But with this upgrade we now be able to create a fade on it. This system permit us to create a linked list of sounds.

# System
With this system we know when the sound has be added. And we can create a loop and a fade with it.

## Functions
```c
void start_sound(rpg_t *rpg, int id);
void fade_sound(rpg_t *rpg, int id, float time);
void fade_all_sounds(rpg_t *rpg, float time);
```

## Examples

In this example we create a loop when the player trigger this interaction using [objects](https://github.com/EpitechPromo2027/B-MUL-200-REN-2-1-myrpg-louis.langanay/wiki/Map-system#objects-layers)
```c
void s_basement(rpg_t *rpg, sfVector2f pos)
{
    [...]
    sound_t *sound = gl_get_sound(rpg->glib, BASEMENT_SOUND_ID)->sound;
    if (sfSound_getStatus(sound) != sfPlaying)
        start_sound(rpg, BASEMENT_SOUND_ID);
}
```

And when the player exit the interaction zone, the sound fades.
```c
void s_basement_exit(rpg_t *rpg, sfVector2f pos)
{
    fade_sound(rpg, BASEMENT_SOUND_ID, 5);
}
```