<u>Creating a Physics Element</u>

To create an object with physics enabled, the level JSON file must be edited.The first item that must be set is the GameObject physics value.

`{"name": "gnd", "model": "ground4.obj", "position": [0.0,0.0,0.0], "type":"static",`**_"physics" : 0_**`},`

This value represents the item within the Physics data set that this model will use. A value of **-1**  means that the object does not have physics properties.

Currently, the type of object also has to be set to certain properties to allow physics

`{"name": "gnd", "model": "ground4.obj", "position": [0.0,0.0,0.0],`**_"type":"static"_**`,"physics" : 0},`

"type" = "static" -- A static physics component

"type" = "collision" -- A dynamic physics component

"type" = "trigger" -- A static physics component used as a gameplay trigger

"type" = "dynamic" -- An object with a rotational movement

"type" = "player" -- The player character - must be set to the 2nd value in the array

The physics data set currently consists of the following properties:
* Mass - mass of the object - response with varying mass currently not calculated perfectly
* Velocity - Initial x, y and z velocity of the object
* Bounce - the bounce coefficient of the object (should be set between 1 and 0, 1 being a perfect bounce)
* Gravity - weather gravity has an effect on the object (1 = yes, 0 = no)
* Locked - if the object is locked in positon (1 = yes, 0 = 0) NOT CURRENTLY IN USE

`{"num": 0, "mass" : 1.0, "velocity" : [0.0,0.0,0.0], "bounce" : 1.0, "gravity" :0, "locked": 0},`