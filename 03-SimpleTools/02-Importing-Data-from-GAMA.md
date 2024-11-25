# Importing Data from GAMA

The Unity template allows you import data from GAMA into Unity and use them to create gameobjects. It works in the same way as VR templates, with static data being sent: the user will need to define Unity properties in a GAMA model, and define which agents/geometries with which Unity properties she/he wishes to send data. The particularity of this tool is that it allows this import to be carried out from the Unity editor, thus preserving the geometries sent in the scene.

![ExportDataFromGAMAToUnity](../Resources/Images/ExportDataFromGAMAToUnity.png)

Using this tool requires to follow 4 steps:

1. **First step**: open the model « Plugins models/LinkToUnity/Models/Utilities/SendGeometriesToUnity.gaml », and modify it to select the data to send to Unity as well as the unity properties attached to them. All the geometries that will be sent to GAMA have to be added by using the **add_background_data_with_names** action.

![LoadingGeometries - GAMA](../Resources/Images/LoadignGeometries_-_GAMA.png)

2. **Second step**: run the experiment SendGeometriesToUnity.

3. **Third step**: In Unity, "_GAMA menu_ -> _Load Geometries from GAMA_", define the parameter and click on **Import**

![LoadingGeometries - panel](../Resources/Images/LoadingGeometries_-_panel.png)

4. **Fourth step**: click « **Ok** » on the pop-up that appears and immediately add the player to the middleware. If you are too slow to add the player, it will be disconnected and the data will not be imported.

![LoadGeometriesFromUnity - popup](../Resources/Images/LoadingGeometries_-_popup.png)

![LoadGeometriesFromUnity - middleware](../Resources/Images/LoadingGeometries_-_middleware.png)
