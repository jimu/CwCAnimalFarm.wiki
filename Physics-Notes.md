Quaternion Quaternion.LookRotation(Vector3 forward, vector3 upwards)

LookRotation is *not* LookAt.

You have two positions, a and b, and you want a to look at b
a.rotation = Quaternion.LookRotation(b - a)

You have an object and you want it to look level with the x-z plane

