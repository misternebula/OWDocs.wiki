A class that every major astrological object has.

### Serialized fields :
- AstroObject.Type `_type` - Type of the AstroObject. **[REQUIRED]**
- AstroObject.Name `_name` - Name of the AstroObject. **[REQUIRED]**
- string `_customName` - Custom string name of the AstroObject.
- AstroObject `_primaryBody` - Which AstroObject this AstroObject moves around. **[REQUIRED]**
- AstroObject `_moon`- Which AstroObject is the moon of this AstroObject.
- AstroObject `_satellite`- Which AstroObject is the satellite of this AstroObject.
- Sector `_rootSector` - What is the main sector of this AstroObject.
- [GravityVolume](https://github.com/misternebula/OWDocs/wiki/GravityVolume) `_gravityVolume` - The GravityVolume component attached to the body. **[REQUIRED]**
- [SandLevelController](https://github.com/misternebula/OWDocs/wiki/SandLevelController) `_sandLevelController` - The SandLevelController component attached to the body.

### Requirements : 
- Attached GameObject must have a [OWRigidBody](https://github.com/misternebula/OWDocs/wiki/OWRigidBody) component.

### On Awake :
- [Locator.RegisterAstroObject(this)](https://github.com/misternebula/OWDocs/wiki/Locator#void-registerastroobjectastroobject-astroobject)

## [OWRigidBody](https://github.com/misternebula/OWDocs/wiki/OWRigidBody) _GetOWRigidBody()_
Returns the OWRigidBody attached to the AstroObject.

## AstroObject.Type _GetAstroObjectType()_
Returns the type of the AstroObject.

## AstroObject.Name _GetAstroObjectName()_
Returns the name of the AstroObject.

## string _GetCustomName()_
Returns the custom name of the AstroObject.

## AstroObject _GetPrimaryBody()_

## void _SetPrimaryBody()_

## AstroObject _GetMoon()_
Gets the AstroObject that is this AstroObject's moon.

## AstroObject _GetSatellite()_
Gets the AstroObject that is this AstroObject's satellite.

## [Sector](https://github.com/misternebula/OWDocs/wiki/Sector) _GetRootSector()_

## [GravityVolume](https://github.com/misternebula/OWDocs/wiki/GravityVolume) _GetGravityVolume()_

## [SandLevelController](https://github.com/misternebula/OWDocs/wiki/SandLevelController) _GetSandLevelController()_

## AstroObject.Type _GetType(AstroObject.Name name)_
Returns the type of the AstroObject based on it's name.

## string _AstroObjectNameToString(AstroObject.Name name)_
Returns the localized string name of the AstroObject from it's name.

## AstroObject.Name _StringIDToAstroObjectName(string str)_
Returns an AstroObject's name from it's ID.