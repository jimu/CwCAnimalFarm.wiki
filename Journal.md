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
## 2020-07-22 12:52
* I opened a scene from another project (Pong) and now there is an animation graph window open with states.  Before this, the animation grid was empty and I was receiving non-stop animation-grid warning messages even when the game wasn't playing.  The animation grid is now displaying properly with states and errors are gone.
* When animals are fed, they now sink through the ground. Now their pooled instance is released only after they fall down far enough.
* TODO: need animations showing score increase (i.e., "+2"), life lost (expanding heart), animal escape (particle effect) and player death (animation)
* Now controlling animal animations using SetFloat and SetBool and Interval
### 14:25
* Game over panel with score
* Text objects can be prefabs, but they must be parented to a Canvas
* Pause screen & pause button
* Score increase gizmos (from center of screen)
* Implement GameState to control GUI panels and time scale
* Implementing a UI Panel as a loadable resource or prefab has complications related to maintaining references outside of the prefab
### 23:36
* Start Menu
* Highscores Panel (not functional)
* Demo Mode button (not functional)
* Tool Tips on Start Menu - easy! [IPointerEnterHandler and IPointerExitHandler for panel images tooltip management](https://forum.unity.com/threads/ipointerenterhandler-and-ipointerexithandler-for-panel-images-tooltip-management.295870/)

## 2020-07-23

High Score server here: [comx highscore-server](https://github.com/coxm/highscore-server)

Steps to implement on Centos 8:
- Clone the repository  
    `git clone https://github.com/coxm/highscore-server.git`  
    `cd highscore-server`

- Install the dependencies  
    `npm install`
    `npm install sqlite3`
    `npm install knex`

- Install knex cli tool.  This is a generic database interface between javascript and any number of SQL database backends  
    `sudo npm -g install knex`

- Install sqlite3
  `sudo dnf install sqlite`

- Construct the database  
    `cd example`
    `sqlite dev.sqlite3` -- database file defined in ./knexfile.js
    sqlite> `create table context (id int, name varchar(16), api_key varchar(16));`
    sqlite> `insert into context values (1, 'My Game Title', 'keyx3422xyza3445');`
    Ctrl+D
    `ln -s ../migrations migrations`
    `knex migrate:latest --env=development`

- Start the server on port 8080 and listen for requests to osaka.jimu.net
    `PORT=8080 HOST=osaka.jimu.net node index.js`

- Open firewall port 8080  
    `firewall-cmd --zone dmz --add-port 8080/tcp`
    `firewall-cmd --zone dmz --add-port 8080/tcp --permanent`

- Test fetching the highscores  
    ` (echo "GET /scores?ctx=my-compo-2018";echo;echo;sleep 0.5 ) | nc osaka.jimu.net 8080`  
  - `GET /scores?ctx=mycompo-2018` is the URI to fetch scores associated with key "mycompo-2018"
  - `nc` is netcat, a telnet replacement
  - `echo;echo;` sends a couple blank lines to the server to let it know the HTML header has been sent and there is no POST data
  - `sleep 0.5` waits for half a second to give the server enough time to respond before we close the connection
  - `8080` is the port the server is listening on

- Better: curl http://osaka.jimu.net:8080/scores?ctx=my-compo-2018
- Post:  
    `curl http://osaka.jimu.net:8080/scores?ctx=my-compo-2018 -d '{"player":"Jim","score":99,"proof":"optional proof"}' --header "Content-Type: application/json"`
- Bugs:
  - Server.js: saveScore(scoreObj) should be `saveScore(score)`
  - index.js: var bodyParser = require('body-parser');
  - index.js: app.use( bodyParser.urlencoded({ extended: true }) );
  - Error: SQLITE_MISUSE: not an error
  - "optional proof" is surrounded by quotation marks for some reason:  
`try saveScore:   score={"error":"","value":{"context":1,"player":"Jim","value":99,"trust":0.5,"proof":"\"optional proof\""}}`

 schema:
CREATE TABLE `score` (`id` integer not null primary key autoincrement, `player` varchar(32) not null, `context` integer, `value` float not null, `trust` float null, `proof` undefined, `created_at` datetime not null default CURRENT_TIMESTAMP, `updated_at` datetime not null default CURRENT_TIMESTAMP, foreign key(`context`) references `context`(`id`));
CREATE INDEX `score_player_index` on `score` (`player`);


 | context | integer | json |
 |---------|---------|------|
 | id      | integer | no   |
 | player  | varchar(32) | * |
 | context | int     | no   |
 | value   | float   | no=score |
 | trust   | float   | none     |
 | proof   | undefined | "optional proof" |
 | created_at | datetime | no
 | updated_at | datetime | no
 | foreign key(context) | | no


