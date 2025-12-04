# Step 2: Creation of the Unity basic game

## Creation and setting of the project
To start the creation of the Unity game, a first step consists in cloning or just downloading the [Simple template Unity](https://github.com/project-SIMPLE/simple.toolchain/archive/refs/heads/Unity-6.zip) and add it in the Unity Hub (Unzip the file and add the contents of the "Unity Template" folder to the Unity Hub). You can then open it.


The first step consists in creating a new scene. In our case, we want to have a “decision maker” view from the sky. We will then create a new scene using the "Main Scene - Sky View Player" template. To create such a scene, first choose "New Scene" in the "File" Menu.

![New Scene](https://github.com/user-attachments/assets/1b3f02ce-5aac-4c68-8227-d4c276876037)

Then select the "Main Scene - Sky View Player" template.

![Main Scene - Sky View Player](https://github.com/user-attachments/assets/6b407147-61eb-49b8-923c-1045cb040eac)

## Game manager settings
An important point to note concerns the tags used in the model, particularly those sent with the geometries: these must have already been defined in the Unity project. To define a new tag, just inspect any game object in the scene, then in "Tag", select "Add Tag". Then click on the "+" at the end of the tag list and define the new tag.

![TutorialAddTag1](https://github.com/user-attachments/assets/e9b18891-73b6-47c0-a803-997cae0e13f5)

![TutorialAddTag2](https://github.com/user-attachments/assets/a1303b0c-109b-457c-a453-d5111879c00b)

In this tutorial, we will just add a new tag called "road" for the road agents.

![TutorialAddTagRoad](https://github.com/user-attachments/assets/4234ad2f-b04e-41da-8283-dbc0363b769d)

## SkyViewPlayer
In this tutorial, we'll be using the a game object to represent the player, which allows the player to move horizontally with the right joystick and vertically with the left. We will use the default value for this game object except for the movement speed. We will change  the movement speed to make it faster. To do this, inspect the "XR Origin (XR Rig)" game object inside the "SkyViewPlayer" game object and set the "Move Vertical" script speed to 20 and the "Move Horizontal" script speed to 20 and the rotation speed to 10.

![SkyViewPlayer](https://github.com/user-attachments/assets/d4ebb26a-ab62-4366-b2fe-446142333881)

## Test of the model
The model can be launched in different ways: from a headset/directly from unity in play mode - with/without middleware. The middleware makes it possible to better manage the connections between GAMA and Unity and is mandatory in the context of a multi-player game. It is thus recommended to use it.

all the information about running model can be found [here](https://github.com/project-SIMPLE/simple.toolchain/wiki/Running-a-model-game).


You can now proceed to [Step 3](https://github.com/project-SIMPLE/simple.toolchain/wiki/05-Tutorial-%E2%80%90-Step-3)
