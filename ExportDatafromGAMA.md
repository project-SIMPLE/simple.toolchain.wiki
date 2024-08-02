## Exporting Data from GAMA 

1. First step: open the model « Template GAMA Model/Utilities/SendGeometriesToUnity.gaml », and modify it to select the data to send to Unity as well as the unity properties attached to them. All the geometries that will be sent to GAMA have to be added by using the add_background_data_with_names  action.

2. Second step: run the experiment SendGeometriesToUnity. 

3. Third step: In Unity, GAMA menu -> Load Geometries from GAMA, define the parameter and click on Import

4. Fourth step: click « Ok » on the pop-up that appears and immediately add the player to the middleware. If you are too slow to add the player, it will be disconnected and the data will not be imported.