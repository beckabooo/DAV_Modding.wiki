## **✦ Blender Cheat Sheets ✦**

* [**Keyboard Shortcuts**](https://quickref.me/blender.html)
* [**Blender 3.6 UI Layout Guide**](https://www.youtube.com/watch?v=xpo0mpy5BHs)

## **✦ Tutorials ✦**

![Tutorial](https://github.com/user-attachments/assets/d8bbe400-27ec-4fff-b0ef-d9542a97a317)

[**Blender & Mesh Editing for DAV**](https://www.youtube.com/watch?v=6jqCoe1mr2c&t=106s)


## Nodes for Opening Textures in Blender

(should work for every appearance/armor in the game)
![image](https://github.com/user-attachments/assets/612397c8-3dd6-4747-99b7-d3a0a9bb2708)

these normal nodes in Blender look good on Solas' outfit, however after copying them to Inky outfit it seems there are some minor issues. 
one part of the pants is different shade ("normal fix" fixes this)
triangles are visible on the armor (only in cycles, "normal fix" fixes this, but armor detail disappears, not sure how to fix it)

## BetterFBX Export Settings

For those that use Better FBX ( https://blendermarket.com/products/better-fbx-importer--exporter )

NOTE: These settings are for those that use Meters when exporting from Frosty.

![image](https://github.com/user-attachments/assets/141f0b1a-afa0-42e8-9583-4e0763b51c90)
![image](https://github.com/user-attachments/assets/14deea8f-6feb-40a5-87a6-002f30459557)
![image](https://github.com/user-attachments/assets/f866a9c8-ac7e-459f-b2fd-2ba8a219e4ca)

## Default Blender FBX Export Settings

0.01 scale is if you export from frosty in metres, if you export in CM you want to keep it at 1.0

![image](https://github.com/user-attachments/assets/dc873ead-fecf-413a-a9a8-6fa0630a19ff)

## MeshSet Editor (ERROR)

[MeshSet Editor] (ERROR) There was a mismatch in the amount of LODs defined in the imported file and existing mesh

this error means you don't have enough LODs for the mesh you're trying to import over
when viewing the mesh in the editor go to the Mesh tab on the right, this will tell you how many LODs the mesh is expecting

![image](https://github.com/user-attachments/assets/652c0638-7f91-4c55-a194-e39af50634cc)

[MeshSet Editor] (ERROR) Index was out of range. Must be non-negative and less than the size of the collection. Parameter name: index

this error means vertice(s) in your mesh has 0 weights.
to fix this error make sure your whole mesh is weighted.


## Preventing Mesh From Moving

If there's a part of the mesh you don't want moving, just put a weight of 0.01. It's enough for the part not to move and let Frosty import.


