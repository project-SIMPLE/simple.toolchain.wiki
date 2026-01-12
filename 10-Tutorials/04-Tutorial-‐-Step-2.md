# Step 2: Creation of the Unity basic game

## Creation and setting of the project
To start the creation of the Unity game, a first step consists in cloning or just downloading the [Simple template Unity](https://github.com/project-SIMPLE/simple.toolchain/archive/refs/heads/Unity-6.zip) and add it in the Unity Hub (Unzip the file and add the contents of the "Unity Template" folder to the Unity Hub). You can then open it.


The first step consists in creating a new scene. In our case, we want to have a “decision maker” view from the sky. We will then create a new scene using the "Main Scene - Sky View Player" template. To create such a scene, first choose "New Scene" in the "File" Menu.

![New Scene](https://github.com/user-attachments/assets/1b3f02ce-5aac-4c68-8227-d4c276876037)

Then select the "Main Scene - Sky View Player" template.

![Main Scene - Sky View Player](https://github.com/user-attachments/assets/6b407147-61eb-49b8-923c-1045cb040eac)

Then save your current scene (choose "Save" in the "File" Menu).

### Scene Loading and Middleware Connection Verification

First, ensure that the entire scene has been correctly loaded by inspecting the Manager / Game Manager object in the scene.
If no objects are assigned to the Player and Ground fields, this indicates that the scene was not loaded properly.

<img width="1510" alt="issue with scene loading" src="https://github.com/user-attachments/assets/e0a33b6b-2a4d-489f-bdd1-b977fd5d8cb8" />

To fix this issue:
1. Open another scene (for example: Assets/Scenes/Code Examples/Limit Player Movement).
2. Reopen the scene you originally created.

This process usually resolves scene import or loading errors.


Additionally, verify that the connection to the middleware is properly configured by inspecting the Manager / Connection Manager object in the scene. Make sure that the Fixed Properties attribute is enabled; otherwise, the connection will not function correctly.

<img width="1466" alt="Capture d’écran 2026-01-12 à 13 59 07" src="https://github.com/user-attachments/assets/37cd909d-8c66-4e72-86f8-7b377a1deee1" />

## Game manager settings
An important point to note concerns the tags used in the model, particularly those sent with the geometries: these must have already been defined in the Unity project. To define a new tag, just inspect any game object in the scene, then in "Tag", select "Add Tag". Then click on the "+" at the end of the tag list and define the new tag.

<img width="1022"  alt="add Tag" src="https://github.com/user-attachments/assets/38542af2-47f6-4ba1-827b-630e7d232c2d" />

In this tutorial, we will just add a new tag called "road" for the road agents.

<img width="1725" alt="add road tag" src="https://github.com/user-attachments/assets/9fe51940-4b3b-4927-9e89-12ddd98184a2" />

## SkyViewPlayer
In this tutorial, we'll be using the a game object to represent the player, which allows the player to move horizontally with the right joystick and vertically with the left. We will use the default value for this game object except for the movement speed. We will change  the movement speed to make it faster. To do this, inspect the "Locomotion" game object inside the "SkyViewPlayer" game object and set the "Move Vertical" script speed to 20 and the "Move Horizontal" script speed to 20 and the rotation speed to 10.

<img width="1250"  alt="Locomotion" src="https://github.com/user-attachments/assets/894aa50e-5071-48a0-a429-f5b12a972449" />

## Test of the model
The model can be launched in different ways: either from a headset or directly from Unity in Play mode. If the model is launched in Unity’s Play mode, a simulator can be used to move the player and interact with objects.

all the information about running model can be found [here](https://github.com/project-SIMPLE/simple.toolchain/wiki/01-Running-a-model-game).


You can now proceed to [Step 3](https://github.com/project-SIMPLE/simple.toolchain/wiki/05-Tutorial-%E2%80%90-Step-3)
