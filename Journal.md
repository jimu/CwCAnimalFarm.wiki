# Description

This is my development journal for Unity's [Create with Code course](https://learn.unity.com/course/create-with-code-live-summer-2020) -  [Unit 2](https://learn.unity.com/tutorial/week-2-basic-gameplay-jul-20-jul-24) Feed the Animals

## 2020-07-20

* [Lesson 2.1](https://learn.unity.com/tutorial/lesson-2-1-control-player-bounds-with-if-then-statements)  
Import course assets by downloading, not from unity asset store.  Asset store version seems to add incompatible package manager editor script to Unity  2019.4.4f1

* [Lesson 2.2](https://learn.unity.com/tutorial/lesson-2-2-launch-projectiles-by-instantiating-prefabs) - Stampede  
    - Implemented firing at mouse pointer instead of firing straight up on SPACEBAR.  I had to set the ground-plane with a Box Collider for Raycast to detect the mouse click. Would it be faster to use some kind of camera orientated plane or UI panel for the hit detection?
    - player turns toward mouse click

* [Lesson 2.3](https://learn.unity.com/tutorial/lesson-2-3-random-animal-stampede) - Spawner  
I put spawner functionality into GameManager object instead of a feature specific Spawner object.  Minimizing the number of null objects with dedicated game functionality will improve speed by minimizing the number of Update() calls per frame.

* [Lesson 2.4](https://learn.unity.com/tutorial/lesson-2-4-collision-decisions) - Collision detection  
I used tags to identify ammo (aka food) and enemies (aka animals)

## 2020-07-20 11:11

* Easy Bonus Feature - Allow the player to move forward and backward - already implemented in lesson 2.1
* Medium Bonus Feature 1 - animals spawn from left and right of screen.  The spawn randomly right now, but not from the sides of the screen, they just appear from nowhere.  spawning from the sides of the screen makes much more sense.  I'll do this and  implement enemy pooling.
* Medium Bonus Feature 2 - If one hits you, game over console message.
* Document code using DocFX. See [Documenting code](https://github.com/jimu/CwCAnimalFarm/wiki/Visual-Studio-Code-DoxFX-Documentation)
* Using StartCoroutine seems to require the calling class be subclassed from Monobehavior

* Editor Exception
> NullReferenceException: Object reference not set to an instance of an object  
> UnityEditor.Graphs.Edge.WakeUp () (at <9061962f637f4c89b5332c95b2cf7751>:0)  
> UnityEditor.Graphs.Graph.DoWakeUpEdges (System.Collections.Generic.List`1[T] inEdges, System.Collections.Generic.List`1[T] ok, System.Collections.Generic.List`1[T] error, System.Boolean inEdgesUsedToBeValid) (at <9061962f637f4c89b5332c95b2cf7751>:0)  
> UnityEditor.Graphs.Graph.WakeUpEdges (System.Boolean clearSlotEdges) (at <9061962f637f4c89b5332c95b2cf7751>:0)  
> UnityEditor.Graphs.Graph.WakeUp (System.Boolean force) (at <9061962f637f4c89b5332c95b2cf7751>:0)  
> UnityEditor.Graphs.Graph.WakeUp () (at <9061962f637f4c89b5332c95b2cf7751>:0)  
[What is this big error I'm getting?](https://forum.unity.com/threads/what-is-this-big-error-im-getting.324597/)  
> This is an error in Unity's code, which is located in UnityEditor.Graphs.DLL.  
> The C: in the error message refers to the Unity developer's environment when that DLL was built, not your computer. Judging from older forum posts and unityAnswers, it seems to occur most frequently when deleting and recreating animator controllers that don't have any transitions.

Opening my chicken prefab and clicking on it's animation controller opens an empty graph for Assets/Course Library/_Source_Files/Misc/SA_Animal_Birds.  
All of the animation controllers are empty even though they are clearly walking on the screen...

* Medium bonus feature complete - animals enter from left top and right sides. Colliding with player logs GAME OVER
* Added score and ammo
* Added Health bars  
Health bar notes: [[link](https://answers.unity.com/questions/985005/whats-an-efficient-method-for-drawing-hundreds-of.html)]
> calling Camera.main essentially searched for the camera tagged appropriately every time and is INCREDIBLY slow. Caching the main camera in a public field of a manager class fixed the problem completely 

I overloaded OnGUI() and used GUI.DrawTexture to make the bars.  The key concepts I had to figure out were:
  - cache the camera as Camera.main is expensive
  - how to make and cache the two textures: black and green
  - using Camera.main.WorldToScreenPoint to get screen coordinates
  - convert screen y coordinates to GUI coordinates with Screen.height - y because the screen coordinates are bottom to top and GUI uses top to bottom
* Assigning the various enemies maxHits, speed, and score-value.
* assign maxHits to enemies OnEnable so pooled enemies start healthy
* Sound effects added
## 2020-07-22 
* I opened a scene from another project (Pong) and now there is an animation graph window open with states.  Before this, the animation grid was empty and I was receiving non-stop animation-grid warning messages even when the game wasn't playing.  The animation grid is now displaying properly with states and errors are gone.
* When animals are fed, they now sink through the ground. Now their pooled instance is released only after they fall down far enough.
* TODO: need animations showing score increase (i.e., "+2"), life lost (expanding heart), animal escape (particle effect) and player death (animation)
* Now controlling animal animations using SetFloat and SetBool and Interval

* Game over panel with score
* Text objects can be prefabs, but they must be parented to a Canvas
* Pause screen & pause button
* Score increase gizmos (from center of screen)
* Implement GameState to control GUI panels and time scale
* Implementing a UI Panel as a loadable resource or prefab has complications related to maintaining references outside of the prefab

* Start Menu
* Highscores Panel (not functional)
* Demo Mode button (not functional)
* Tool Tips on Start Menu - easy! [IPointerEnterHandler and IPointerExitHandler for panel images tooltip management](https://forum.unity.com/threads/ipointerenterhandler-and-ipointerexithandler-for-panel-images-tooltip-management.295870/)

## 2020-07-23
* Leaderboard server implemented using php & mysql

### Construct Tutorial - Highscores
[Construct Tutorial Link](https://www.construct.net/en/tutorials/creating-own-leaderboard-1032)
- note: php files have txt extension  
`sudo dnf install mariadb mariadb-server`  
`sudo systemctl start mariadb`  
`sudo systemctl enable mariadb`  
* client uses UnityWebRequest  
* It seems OnEnabled() can fire before Awake() or Start() if GameObject starts inactive
* Player name for high scores saved in playerprefs
* WebGL Build caused Awake order to change. I mustn't assume the order objects are initialized in Awake and Start
* Published v0.0.2 webgl build to gh-pages
* [Tips](https://stackoverflow.com/questions/45362628/github-pages-site-not-detecting-index-html) for getting github pages to use index.html:  
    - If you don't use Jekyll, the workaround is to place a file named .nojekyll in the root directory.
    - Pushing a second commit fixed this for me.
    - Add `<!DOCTYPE html>`
   - If you are not using Jekyll, delete the _config.yml file from the repository
* Input validation on player name input field (name must be 3+ characters and not start with blank)
* Limit character names to 15 characters
* Pressing ENTER submits highscore. uses listener.
## 2020-07-24
* Added EventSystem.current.IsPointerOverGameObject() to player fire projectile to prevent firing when pause button pressed.
* Added control/instruction panel
* Added quote and periodic cycling
* Moved tips to status bar and added game version to middle of start screen
## 2020-07-26
* Added terrain - hills, trees, grass, stones, buildings...
* Game objects follow the terrain height
* Easter egg & hints
