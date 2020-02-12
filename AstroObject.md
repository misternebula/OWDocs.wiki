A class that every major astrological object has.

### On Awake :
- Locator.RegisterAstroObject(this)

## OWRigidBody `GetOWRigidBody()`
_Returns the OWRigidBody attached to the AstroObject._

## AstroObject.Type `GetAstroObjectType()`
_Returns the type of the AstroObject._

## AstroObject.Name `GetAstroObjectName()`
_Returns the name of the AstroObject._

## string `GetCustomName()`
_Returns the custom name of the AstroObject._

## AstroObject `GetPrimaryBody()`

## void `SetPrimaryBody()`

## AstroObject `GetMoon()`
_Gets the AstroObject that is this AstroObject's moon._

## AstroObject `GetSatellite()`
_Gets the AstroObject that is this AstroObject's satellite._

## Sector `GetRootSector()`

## GravityVolume `GetGravityVolume()`

## SandLevelController `GetSandLevelController()`

## AstroObject.Type `GetType(AstroObject.Name name)`
_Returns the type of the AstroObject based on it's name._

## string `AstroObjectNameToString(AstroObject.Name name)`
_Returns the localized string name of the AstroObject from it's name._

## AstroObject.Name `StringIDToAstroObjectName(string str)`
_Returns an AstroObject's name from it's ID._