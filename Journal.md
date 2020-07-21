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
* Medium Bonus Feature 2 - If one hits you, game over console message. Did this in lesson 2.4. I'll add a real game-over screen.
* Document code using DocFX. See [Documenting code](https://github.com/jimu/CwCAnimalFarm/wiki/Visual-Studio-Code-DoxFX-Documentation)
* Using StartCoroutine seems to require the calling class be subclassed from Monobehavior