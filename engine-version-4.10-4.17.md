# Engine version 4.10 - 4.17

## **Input**

**Configure** the control like in the template first person

![](.gitbook/assets/8.png)

## Set Game mode

Set the game mode “VisGameMode”

![](.gitbook/assets/9.png)

## Setup furniture

Drag **“BaseFurniture”** blueprint on stage

![](.gitbook/assets/10.png)

If necessary, change the tag to **"Color"** to change only the color of the object. By default installed tag **"Material"**.

![](.gitbook/assets/11.png)

To change the color of the material should be a parameter, and the name **“Color”**

![](.gitbook/assets/12.png)

1. Select the mesh and material
2. Add or delete materials (if tag “Material”)
3. Add Icon for materials (if tag “Material”)
4. Choose color (if tag “Color”)
5. On / Off **“Simulate Physics”**
6. Change the size of the sphere overlap
7. On / Off **“Overlap sphere”** (for outline)

![](.gitbook/assets/13.png)

If the sphere is in the wrong place

![](.gitbook/assets/14.png)

add to a static mesh to a socket in the right place and the name **“Sphere”**

![](.gitbook/assets/15.png)

## Character Settings

Drag **“VisCharacter”** on stage

1. The range of interaction of the character with the object
2. The number of columns with the materials

![](.gitbook/assets/16.png)

1, 2 ,3, 4 columns respectively

![](.gitbook/assets/17.png)![](.gitbook/assets/18.png)

![](.gitbook/assets/19.png)![](.gitbook/assets/20.png)

## Hightlight setup

Put on the stage of the post process

1. Check unbound
2. In **“Blendables”**, place the material **“M\_Highlight”**

![](.gitbook/assets/21.png)
