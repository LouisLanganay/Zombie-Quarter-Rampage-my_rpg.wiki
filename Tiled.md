![image](https://user-images.githubusercontent.com/114762819/233455464-a97f45dc-09bc-409b-bb34-551461d68ba5.png)
# Tiled - How to use it
Tiled is a free and open source, easy to use, and flexible level editor. Flexible Object Layers. Annotate the level with rectangles, ellipses or polygons. Place, resize and rotate tiles freely.
![image](https://user-images.githubusercontent.com/114762819/232117062-99cbf3bd-595f-4be9-909b-965a1ec6d6b6.png)

## Create a map
![image](https://user-images.githubusercontent.com/114762819/232117435-2880a8cd-ae64-48e5-8e47-cec5a0a5a0f9.png)

`file->new->new_map` or `CTRL+N`.
Choose your settings. In our RPG we use:
- Orthogonal
- CSV
- Right Down
- 16px * 16px
- Fixed map size

## Edit a map
### Tools
![image](https://user-images.githubusercontent.com/114762819/232117958-7bfc3fd9-95a3-4dda-9156-61e48cfa6661.png)

![image](https://user-images.githubusercontent.com/114762819/232117998-dc584d21-89de-4bfe-ba83-f1f92a492364.png)
The brush permit you to paint on a layer. `B`

![image](https://user-images.githubusercontent.com/114762819/232118219-923c60ba-e624-40d5-aa58-7f8c42044912.png)
The bucket permit you to paint a big zone with the same texture. `F`

![image](https://user-images.githubusercontent.com/114762819/232118421-573b3671-9cd9-4b3c-a7e7-e88443297407.png)
The fill tool permit you to paint a big zone with a rectangle. `P`

![image](https://user-images.githubusercontent.com/114762819/232118587-8cea56e3-0000-49f9-8f37-85a8ebd5c6a7.png)
The eraser permit you to erase on a layer. `E`

![image](https://user-images.githubusercontent.com/114762819/232118726-9a943386-a0ab-48f1-9de7-f1acdaebe63d.png)
The rectangle permit you to select on a layer some tiles. `R`

![image](https://user-images.githubusercontent.com/114762819/232118881-9908839e-17a5-49d1-9e0e-b582e15cf2cf.png)
The random mode permit you to random painting when you select multiples textures on a tileset. `D`

### Interface
![image](https://user-images.githubusercontent.com/114762819/232119142-62725946-35aa-45e9-8209-a82ba7666c1c.png)

On the left you can have information like:
- layer properties
- tiles properties

![image](https://user-images.githubusercontent.com/114762819/232120319-e68f8eb1-2bfc-4bcb-8896-dddf2f28d900.png)

On the right you can have information like:
- layers (objects, tiles, images, groups)
- objects
- mini-map
- tilesets

Under both blocks you can edit layers and tilesets. You can create/delete/modify.

## Collisions
You can create collisions on a map using `collision editor`. Go to edit tileset. Then `tileset->tile_collisions_editor` or `CTRL+SHIFT+O`.
Select your texture then draw your collision. Our system handle only rectangle shapes.
![image](https://user-images.githubusercontent.com/114762819/232147976-de8dfbd0-d1b3-4338-abd4-1ff29170b6fc.png)

| :information_source: | If you drawing a collision for a texture, this collision is applied to all tiles with this texture |
|----|------|



## Save a map
`file->save_as` or `CTRL+ALT+S` to save a map. When you save it you can chose format file (json, xml, ...)
