Documentation of Combat system, combat is based on game action, if you loose hp in the combat, you are going to loose hp in game

# System
## Functions
```c
    int combat(rpg_t *rpg);
    void wave(char **wave, zombies_t **zombies);
```

# Zombie Wave

This is a representation of a zombie wave in a game, where 'z' stands for zombie and '.' stands for an empty space.

```c
wave_zombie[0] = "z.....zzz";
wave_zombie[1] = ".z...z...";
wave_zombie[2] = "zz.z.zz..";
wave_zombie[3] = "......z..";
wave_zombie[4] = "zzzzzzzzz";
wave_zombie[5] = ".........";
wave_zombie[6] = ".........";
wave_zombie[7] = ".........";
wave_zombie[8] = ".........";
wave_zombie[9] = NULL;
```

## Legend

- `z` : Zombie
- `.` : Empty space

## Description

This is a 2D array `wave_zombie` of size 10x10 that represents a zombie wave in a game. Each row of the array is a string of length 10, where 'z' represents a zombie and '.' represents an empty space. The array can be visualized as follows:

```
z . . . . . z z z z
. z . . . z . . . .
z z . z . z z . z z
. . . . . . . z . .
z z z z z z z z z z
. . . . . . . . . .
. . . . . . . . . .
. . . . . . . . . .
. . . . . . . . . .
```

The first row has three zombies in the middle and the rest of the spaces are empty. The second row has two zombies at the corners and an empty space in the middle. The third row has three pairs of zombies separated by one empty space each. The fourth row has one zombie at the end and the rest of the spaces are empty. The fifth row has all spaces filled with zombies. The remaining rows are completely empty.

This representation can be used to initialize the state of a game level or to simulate the behavior of a zombie wave in a game.
## Zombies
<center>
<img src="https://cdn.discordapp.com/attachments/1016838090888843356/1098835392792375397/ezgif.com-gif-maker.gif" alt="A zombie walking animation" width="300" />
</center>

This is the in-game zombie animation, the zombie can walk, attack and die

## HUD

| Zombies | Player |
|------|------|
| ![image combat](https://cdn.discordapp.com/attachments/1016838090888843356/1098842400090230805/image.png) | ![image combat](https://cdn.discordapp.com/attachments/1016838090888843356/1098842243583983707/image.png) |


## Experience