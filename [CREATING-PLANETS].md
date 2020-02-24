# Creating Planets - A guide / ramble.
## THIS GUIDE IS UNFINISHED. I WILL UPDATE AS I FIGURE OUT MORE THINGS.
**_This page will only make sense if you know the workings of OW quite well. You have been warned!_**

The first thing you want to do is look at a Unity project with OW exported. For example, the ``TimberHearth_Body`` GameObject. Let's look at the important GameObjects :
- TimberHearth_Body
   - GravityWell_TH
   - RFVolume_TH
   - OrbitLine_TH

### TimberHearth_Body
This is the main parent GameObject for the whole planet, so the general scripts are attached.
- AstroObject (Tells the game this is a planet, and which one.)
- RigidBody
- MapMarker (Gives the planet a marker and a UI name.)
- OWRigidBody
- InitialMotion (Gives the planet motion on awake, to make it orbit the Sun.)

Firstly, AstroObject. This is where the basic details of the object is given. Type is either None, Star, Planet, Moon, Comet, Space Station, or Satellite. Name is the name of the object. Use ``Custom String`` (and fill in the Custom Name field) to create a Minor AstroObject. Primary Body is what the AO is orbiting around. Moon is the AO's moon. Satellite is the AO's satellite. Root Sector is the main sector of the object. Gravity Volume is the GravityVolume component of the object.

One of the biggest problems in modding OW is the fact that the player is always at (0,0,0). On awake, every OWRigidBody adds a ``CenterOfTheUniverseOffsetApplier`` to themselves. This moves the OWRigidBody the opposite way to the player. Basically, everything moves _around_ the player. So, our custom planet needs an OWRigidBody. (And a RigidBody.) The OWRigidBody must have _Kinematic Simulation_ set to true, and RigidBody must have _Is Kinematic_ set to true. This ensures COTUOA uses the right method to move the rigidbody.
With those two scripts on your main GameObject, you should have a GameObject that floats in place relative to the Sun, like the WHS.

[INITIAL MOTION SECTION TO BE WRITTEN]

### GravityWell_TH