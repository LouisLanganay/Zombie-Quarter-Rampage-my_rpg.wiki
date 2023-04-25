A particle system using some glsl shader made by us. We can use some visual effects like rain, snow, rain of fire, magic rain, torch light effect, fade, hearbeat...

## Functions
```c
    static void environemental_shader(rpg_t *rpg);
    void check_shader(rpg_t *rpg);
```


### Rain
Rain shader, it can be modified to display snow, fire rain, magic rain ...
![image](https://user-images.githubusercontent.com/71937391/233865804-43876fd8-23dc-4943-9f74-e245ecd01c6b.png)
This shader isn't active when we are in an house

### Heartbeat
When you are low hp, the Hearbeat is turn on.
![image](https://user-images.githubusercontent.com/71937391/233865845-ceadd922-bab8-46ea-ba6d-3867f39eb278.png)

### Torch Light
When you use the torch, light follow player movement and player direction, this shader isn't active when we are in an house.
![image](https://user-images.githubusercontent.com/71937391/233865881-0a3ee3ee-bb19-48dd-b944-30bc43320686.png)

### Transition
You can use fade shader, to make some transtion, you can choose if you want a smooth transtion or not and if the transtion come from the center of the screen or not.
