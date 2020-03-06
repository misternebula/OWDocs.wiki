Outer Wilds specialized RigidBody.

### Serialized fields :
- bool `_kinematicSimulation` - Run as a kinematic simulation?. **[REQUIRED]**
- bool `_autoGenerateCenterOfMass` - Auto-generate the COM? **[DEFAULT = true]**
- Vector3 `_centerOfMass` - The local position of the COM. **[DEFAULT = (0, 0, 0)]**
- bool `_isTargetable` - Should the rigidbody be targetable? **[DEFAULT = true]**
- bool `_maintainOriginalCenterOfMass` - Maintain COM from rigidbody? - **[DEFAULT = true]**
- Sector `_simulateInSector` - What sector should the rigidbody simulate in? Leave null for every sector.

### Requirements : 
- Attached GameObject must have a RigidBody component.

### On Awake :
- CenterOfTheUniverse.TrackRigidBody(this)
- Adds CenterOfTheUniverseOffsetApplier to attached GameObject.

## void _UpdateCenterOfMass()_
If `_maintainCenterOfMass` is true, reset rigidbody's COM back to what it was at Awake.