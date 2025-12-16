# Preamble

In what follows, we assume that the user has a GAMA model adapted to VR and a Unity project with at least one scene containing the prefabs needed to connect to GAMA. See the [tutorial](https://github.com/project-SIMPLE/simple.toolchain/wiki/02-Tutorial-%E2%80%90-From-GAMA-model-to-Virtual-Universe-%E2%80%90-case-of-a-traffic-model) for more information on designing this GAMA model and the Unity project.

# General information
The model can be launched in two different ways: from a headset or directly from Unity in Play mode.
In the following sections, we describe both options. In all cases, the middleware connected to GAMA must be running before starting the Unity application.

The middleware can be downloaded [here](https://github.com/project-SIMPLE/simple.webplatform/archive/refs/heads/main.zip). All the information about the running of the middleware can be found in the [middleware wiki](https://github.com/project-SIMPLE/GamaServerMiddleware).

Note that when the SIMPLE tool generates a VR Gaml file, it also produces two additional files: settings.json, which contains information about the model to run and its execution conditions, and a .env file, which allows the modeler’s workspace to be added to the middleware. For this second file (which is hidden in the project folder), the user must copy it into the middleware folder.

# Running the model/game

## From Unity
To run the model/game from Unity, follow the following steps:
1. Run GAMA 

2. Run the middleware: information about installing and running the middleware can be found [here](https://github.com/project-SIMPLE/simple.webplatform?tab=readme-ov-file#getting-started-%EF%B8%8F)
<img width="682" alt="Capture d’écran 2025-12-16 à 13 43 35" src="https://github.com/user-attachments/assets/c214e66f-8395-43dd-9d8c-20ae274c742f" />

3. Open the page: [http://localhost:8000/](http://localhost:8000/)
4. Choose the game in the middleware interface

For example, to run the game of the tutorial (Traffic and Pollution-VR.gaml), click on "Traffic and Pollution-VR".
<img width="1454" alt="Capture d’écran 2025-12-16 à 13 45 03" src="https://github.com/user-attachments/assets/414a0309-2519-4bc6-b704-6a78f86d876d" />

**5. Push on the Unity Play button**

Open the Scene that you want to run (it has to contain a Connection Manager and a Game manager). For example, in linked to the model "Send Static data.gaml" we will open in the "UnityVRTemplate" the Scene "Scenes/Code Examples/Receive Static Data". Then, clicks on the Play button.

![Unity - Play](https://github.com/user-attachments/assets/836a87b0-eef2-4d48-be25-397c0872c5a4)

## From a headset
Connecting a headset to GAMA is the same as running Unity with GAMA. The only difference is the need to set the correct IP and build and export the application on the headset.

Go to "Managers/Connection Manager" from the Scene and in the "Default IP" field, set the IP of the PC running GAMA (to replace "localhost"). Note that the headset and the PC must use the same WiFi network to work. Be sure as well that "Fixed Properties" is checked as it allows to use the IP defined in "Default IP".

In the File Menu, choose "Build Settings...".

![Build-setting_menu](https://github.com/user-attachments/assets/d1168b79-5cad-4f0b-a128-1b3f2dd2a167)

In this panel, select "Android" then click on "Switch platform". In the "Scene in Build" panel, select the Scenes that you want to export on the headset. For example, the Scene "Scene/Code Examples/Receive Static Data". If the Scene is not available, open the scene in Unity, then click on "Add Open Scene" in the "Build Settings..." panel.

Then click on "Build and Run". You will need to select a file for the application. If your headset is not connected, a pop-up will appear. You will need to connect your headset and click on "Retry". To connect the headset, simply plug your headset to the computer using a USB-C cable and accept any authorization that appears. Note that the headset must be in "[Developer Mode](https://knowledge.vr-expert.com/kb/how-to-activate-developer-mode-on-the-meta-quest-3/)" to export the application to it.

![Build-setting](https://github.com/user-attachments/assets/ffa8a531-4593-4594-87ca-8fea17f16a8a)

Once the application is exported, it should start right on the headset if you have already set up a boundary. If you don't see the application running, just click on the "Meta" button on the right controller, quit the application, and run it again. To run the application, in the application panel of the headset, select applications from "Unknown source" and you should be able to find your application.
