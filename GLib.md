# Graphical Libraries
We created a graphical lib for this project. We tested it during my_paint project.

Our lib permit us to do simple things more easily

## Buttons
```c
int gl_create_button(GLib_t *glib, buttons_t *button);
void gl_delete_buttons(GLib_t *glib);
void gl_delete_button(GLib_t *glib, int id);
void gl_draw_button(int id, buttons_t *buttons, window_t *window);
void gl_buttons_hovered(buttons_t *buttons, window_t *window, void*);
void gl_button_change_state(int id, buttons_t *buttons, sfBool state);
```
### Example:
```c
buttons_t *my_btn = malloc(sizeof(buttons_t));
my_btn->id = 12;
my_btn->pos = (sfVector2f){ 160, 500 };
my_btn->rect = (sfIntRect){0, 0, 70, 70};
my_btn->call_action = e_start_game;
my_btn->sprite = sfSprite_create();
my_btn->texture = sfTexture_createFromFile("ressources/my_btn.png", NULL);
my_btn->sb_hover = NULL;
my_btn->sb_click = NULL;
gl_create_button(glib, my_btn);
```
### Main:
```c
while (sfRenderWindow_isOpen(window)) {
    gl_draw_button(12, glib->buttons, window);       // Draw button by ID
    gl_buttons_hovered(glib->buttons, window, rpg);  // Update buttons rect/call button function
}
```
![Resume](https://user-images.githubusercontent.com/114762819/232103997-deaa4709-08e9-4175-ba05-adcc9bf0044b.png)


***

## Texts
```c
int gl_create_text(GLib_t *glib, text_t *text);
void gl_delete_text(GLib_t *glib, int id);
void gl_delete_texts(GLib_t *glib);
void gl_draw_texts(GLib_t *glib);
void gl_draw_text(GLib_t *glib, int id);
```
### Example:
```c
text_t *my_text = malloc(sizeof(text_t));
my_text->id = SETTINGS_VOLUME_TEXT;
my_text->pos = (sfVector2f){rpg->glib->window->mode.width / 2.4, 350};
my_text->font = gl_get_font(rpg->glib, MINECRAFT_FONT);
my_text->scale = (sfVector2f){0.1, 0.1};
my_text->color = sfWhite;
my_text->string = "Volume";
my_text->size = 300;
gl_create_text(rpg->glib, my_text);
```
### Main:
```c
while (sfRenderWindow_isOpen(window)) {
    gl_draw_text(rpg->glib, SETTINGS_VOLUME_TEXT)
}
```
![image](https://user-images.githubusercontent.com/114762819/232114877-5e707c87-060f-4633-a71e-3e1a44b8b8c6.png)

***

## Events
```c
void gl_check_events(window_t *window, events_t *events, void *main);
void gl_delete_event(GLib_t *glib, int id);
void gl_delete_events(GLib_t *glib);
```
### Example:
```c
gl_create_event(rpg->glib, EVENT_WINDOW_CLOSE, sfEvtClosed, e_close);
```
In file `src/events/e_close.c`
```c
void e_close(window_t *window, void *main)
{
    rpg_t *rpg = (rpg_t *)main;
    sfRenderWindow_close(rpg->glib->window->window);
}
```

### Main:
```c
while (sfRenderWindow_isOpen(window)) {
    gl_check_events(rpg->glib->window, rpg->glib->events, rpg);
}
```

***

## Fonts
```c
int gl_create_font(GLib_t *glib, int id, char *path);
void gl_delete_font(GLib_t *glib, int id);
void gl_delete_fonts(GLib_t *glib);
sfFont *gl_get_font(GLib_t *glib, int id);
```
### Example:
```c
gl_create_font(rpg->glib, MINECRAFT_FONT, "resources/fonts/Minecraft.ttf");
```

***

## Sounds
```c
int gl_create_sound(GLib_t *glib, sound_t *sound);
void gl_play_sound(GLib_t *glib, int id);
sound_t *gl_get_sound(GLib_t *glib, int id);
```
### Example:
```c
my_sound->id = XP_SOUND_ID;
my_sound->sound = sfSound_create();
my_sound->buffer = sfSoundBuffer_createFromFile(XP_SOUND_PATH);
gl_create_sound(glib, my_sound);
```

```c
void start_quest(rpg_t *rpg, char *id)
{
    [...]
    gl_play_sound(rpg->glib, XP_SOUND_ID);
    [...]
}
```