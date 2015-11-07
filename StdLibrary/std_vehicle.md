# Fully Qualified Name
`::std::vehicle`

# Uses
* [[::std::array|std_array]]
* [[::std::config|std_config]]
* [[::std::context|std_context]]
* [[::std::String|std_String]]

# Functions
* _Constructor_ ([[string|Native_Types]] typeName, [[scalar|Native_Types]] positionX, [[scalar|Native_Types]] positionY, [[scalar|Native_Types]] positionZ)
* _Constructor_ ([[::std::String|std_string]] typeName, [[scalar|Native_Types]] positionX, [[scalar|Native_Types]] positionY, [[scalar|Native_Types]] positionZ)

 > Creates a new instance of this object
* [[void|Native_Types]] **setDirection** ([[scalar|Native_Types]] heading)

 > Changes the current direction of the vehicle.
* [[void|Native_Types]] **setPosition** ([[scalar|Native_Types]] positionX, [[scalar|Native_Types]] positionY, [[scalar|Native_Types]] positionZ)

 > Changes the current position of the vehicle relative to the ground
* [[void|Native_Types]] **setPositionASL** ([[scalar|Native_Types]] positionX, [[scalar|Native_Types]] positionY, [[scalar|Native_Types]] positionZ)

 > Changes the current position of the vehicle relative to the sea level
* [[void|Native_Types]] **setVelocity** ([[scalar|Native_Types]] velX, [[scalar|Native_Types]] velY, [[scalar|Native_Types]] velZ)

 > Changes the current velocity of the vehicle
* [[void|Native_Types]] **setDamage** ([[scalar|Native_Types]] damage)

 > Alters how much damage the vehicle currently has.
 > _damage_ Range: 0 - 1 where 0 means nothing and 1 means dead
* [[scalar|Native_Types]] **getDamage** ()

 > Returns current vehicle damage
* [[scalar|Native_Types]] **getDirection** ()

 > Returns current vehicle direction
* [[::std::array<scalar>|std_array]] **getPosition** ()

 > Returns current vehicle position relative to the ground
* [[::std::array<scalar>|std_array]] **getPositionASL** ()

 > Returns current vehicle position relative to the sea level
* [[::std::array<scalar>|std_array]] **getVectorDir** ()

 > 
* [[::std::array<scalar>|std_array]] **getVectorUp** ()

 > 
* [[::std::array<scalar>|std_array]] **getVelocity** ()

 > 
* [[scalar|Native_Types]] **getSpeed** ()

 > Returns current vehicles speed in meter/s
* [[::std::String|std_String]] **getType** ()

 > returns the vehicles config name
* [[::std::config|std_config]] **getConfigEntry** ()

 > returns the config entry of the current vehicle
* [[::std::context|std_context]] **getContext** ()

 > returns the variable context of the current vehicle
* [[bool|Native_Types]] **isKindOf** ([[string|Native_Types]] typeName)
* [[bool|Native_Types]] **isKindOf** ([[::std::String|std_String]] typeName)

 > Checks if this vehicle is kind of given vehicle type
* [[bool|Native_Types]] **isAlive** ()

 > Checks if this vehicle is still alive (kinda equal to `getDamage() != 1`)