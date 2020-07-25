# NavMesh Learning Resources
Before using NavMesh on Unity, it’s necessary to adjust a few settings. The first one is to enable the display of the Navigation window, so you can have access to all the navigation resources. To do this, select the options Window in the upper right corner, and then click on AI and select Navigation.

| Title | Source | UVer | Date | Description |
|-------|--------|------|------|-------------|
| [NavMesh Baking](https://learn.unity.com/tutorial/navmesh-baking) | Learn Unity Premium | 2019.3 | 2020-06-26 | Included in Mega Bundle AI Pack which requires the purchase of DarkTree FPS v1.4 $30 and InControl $35. Refers to Premium course Artificial Intelligence for Beginners, which supports  v2019.3 |
| [Unity NavMesh](https://learn.unity.com/tutorial/unity-navmesh)   | Learn Unity         | 2017.3 | 2020-02-25 | Produced by Brackeys on [YouTube](https://www.youtube.com/watch?v=CHV1ymlw-P8) dated 2018-03-14 with 530k views |
| [NavMesh Unity Tutorial - PRIMEROS PASOS](https://www.youtube.com/watch?v=G6OTzfcdyNc) | YouTube | 2019.2.17f1 | 2020-01-30 | Spanish |
| [Unity-Technologies/NavMeshComponents](https://github.com/Unity-Technologies/NavMeshComponents/tree/2019.3) | Github | 2019.3 | 2020-01 | 
| [Artificial Intelligence for Beginners](https://learn.unity.com/course/artificial-intelligence-for-beginners) | Learn Unity Premium/  | 2019.3 | 2020-06-22 | Dr Penny de Byl / holistic3d.com |

## [NavMesh Baking](https://learn.unity.com/tutorial/navmesh-baking)

* Refers to using "scene geometry" to affect navigation, but does not cover requirements of such geometry
* Does not include any assets that could be inspected to discover these requirements

## [Unity NavMesh](https://learn.unity.com/tutorial/unity-navmesh) Brckeys
* Running Unity 2017.3
* Does not cover requirements of geometry, but some information can be gleaned from screenshots  
Ground cube has 2 components (other than Transform):
- Ground (Mesh Filter) [EXPANDED] Mesh: Ground
- Mesh Renderer [COLLAPSED] Ground: Shader: Standard  
Walls have two components (other than Transform):
- Walls (Mesh Filter): [EXPANDED] Mesh : Walls
Mesh Renderer [COLLAPSED] Walls: Shader: Standard
* "Now the improved high level NavMesh components are available now... I've included them in my project":  
Project panel includes: NavMeshComponents 
* Includes links to:
  - NavMeshComponents (for 2017???)
  - His example scene
* Steps
  1) Bake a navmesh.  Create an empty object called "NavMesh" and add the "NavMeshSurface" Component.  
Unfortunately, there is no such thing in unity 2019. There's "Nav Mesh Agent" and "Nav Mesh Obstacle". The NavMeshSurface has these parameters:
     - Agent Type: Humanoid
     - Collect Objects All
     - Include Layers Everything
     - Use Geometry Render Meshes
     - Advanced
     - Bake button
  He hits Bake and all the walls and floors are decorated with blue navigable triangles.  Nothing happens in unity 2019 when I hit bake on the Navigation tab. So... done here.

# [Unity-Technologies/NavMeshComponents](https://github.com/Unity-Technologies/NavMeshComponents/tree/2019.3)
 - clone github repository for 2019.3 fork
- Download and install Unity 5.6 or newer.

# [Artificial Intelligence for Beginners](https://learn.unity.com/course/artificial-intelligence-for-beginners)
- source: holistic3d.com
Instructor is running 2018.2.11f1 :(
1. Tutorial Cartesian Coordinates. Grade school geometry
2. Vectors Part 1 - recommends using LateUpdate because it occurs after all the physics have occurred.

# Solution
Turn Gizmo's on to see nav mesh