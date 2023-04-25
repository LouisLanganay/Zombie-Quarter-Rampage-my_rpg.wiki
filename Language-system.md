Our game is fully translated into French and English. We use a JSON containing all the texts used in the game. The player can change the language of the game in the options.

# Json Example
```json
{
    [...]

    "paper_interact": {
        "en": "read the paper.",
        "fr": "lire le papier."
    },
    "close_paper": {
        "en": "close the paper.",
        "fr": "fermer le papier."
    },

    [...]
}
```

# Function
This function permit us to get a string in the good language.
So we don't initialize all text string at the start of the game but during the game we getting strings with the good language.
```c
char *get_language(rpg_t *rpg, char *name, language_type_t language)
```
## Example
```c
void change_texts(rpg_t *rpg, dialog_t *next)
{
    [...]
    sfText_setString(my_text, get_language(rpg, next->options[0]->text, rpg->settings->language));
    [...]
}
```
If a text is used many times in our code and we want to correct it we just need to change it one time in JSON file.