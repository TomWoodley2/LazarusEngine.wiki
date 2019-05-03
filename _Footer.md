[Home](https://github.com/TomWoodley2/LazarusEngine/wiki/)

# Setting Up the Nav Mesh
To set up a navigation mesh all you need to do is include the wander.h file and instantiate it. From here add the Move() function to an update loop and RenderNav() to a Render loop.

Although it may not work as it does set up tiles correctly and fails when trying to get a point on the nav mesh. If you want to alter the nav mesh you can change the numbers around in the NavMesh.cpp file under the m_settings variable. 

If you want to change the navigation mesh you can add a obj or the terrain in the assets/Mesh folder. Then change the pathobj string and the pathSet string in the NavMesh.h file to the mesh name. The pathobj has to have .obj and the pathSet has to have the .gset on the end of the string as they are used to load the mesh and geometry settings used for the navigation mesh.  