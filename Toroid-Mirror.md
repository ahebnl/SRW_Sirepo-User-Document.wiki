# Toroid Mirror
Toroidal mirrors are focusing devices having two different radii whose axes are oriented perpendicularly. They are utilized in instances where a beam must be focused and folded. Rather than using both a spherical mirror and a plane mirror for this purpose, both functions may be combined in one element. Toroidal mirrors also correct for the astigmatism that result when a spherical mirror is used off axis.([toroidal mirror](http://www.standaphotonics.com/off-axis-mirrors/toroidal-mirrors.php))

## Geometry
In the local frame of the mirror, tangential direction is X, sagittal direction is Y, mirror normal is along Z.

In the "Sirepo_Toroid Mirror_Geometry" field, "Tangential" and "Sagittal" is related to the toroid mirror, "Horizontal" and "Vertical" is related to the frame of the incident photon beam.
### Tangential plane: 
* Radius [m]: tangential (major) radius [m]
* Size [m]: size in tangential direction [m]
### Sagittal plane:
* Radius [m]: sagittal (minor) radius [m]
* Size [m]: size in sagittal direction [m]

![toroid geometry](https://github.com/ahebnl/SRW_Sirepo-User-Document/blob/master/toroid_1.PNG)
## Orientation
The mirror orientation is defined in the frame of the incident photon beam.
### Grazing Angle
* Grazing Angle [mrad]: the angle between input optical axis and mirror/grating plane. In this example, the grazing angle is theta=19.635[mrad].
### Coordinates of Central Normal Vector
* horizontal coordinate of the toroid mirror's central normal vector (eg. cos(theta))
* vertical coordinate of the toroid mirror's central normal vector (eg. cos(90 degree))
* longitudinal coordinate of the toroid mirror's central normal vector (eg. cos(theta + 90 degree))

### Coordinates of Central Tangential Vector
* horizontal coordinate of the toroid mirror's central tangential vector (eg. cos(90 degree - theta))
* vertical coordinate of the toroid mirror's central tangential vector (eg. cos(90 degree))

![toroid orientation](https://github.com/ahebnl/SRW_Sirepo-User-Document/blob/master/toroid_2.PNG)

## Height Profile
Orientation of Reflection Plane: the orientation of the reflection (deflection) plane in the frame of the incident photon beam. It can be 'x' or 'y'.

![toroid height profile](https://github.com/ahebnl/SRW_Sirepo-User-Document/blob/master/toroid_3.PNG)

