# Version 0.0.2 Feature List
* Complete project and source code available on [GitHub](https://github.com/jimu/CwCAnimalFarm)
* [Design Document](https://github.com/jimu/CwCAnimalFarm/wiki/Design-Document) available online
* [Project Journal](https://github.com/jimu/CwCAnimalFarm/wiki/Journal) available online
* Coroutines for animal spawning
* Object pooling for animal and food GameObjects
* Uses Canvas and text objects to report score and food
* Uses a heart sprite to display player lives  
The number of hearts displayed on the UI is controlled by setting the object width
* Course files adapted for the latest version of Unity (2019.4.4f1)
* Each animal owns these attributes:
  - Hits needed to feed animal
  - Animal speed
  - Score value
  - Hit sound
  - Fully fed sound (kill)
  - Escape from map sound effect
* Fed animals sink through floor
* Player throws food at mouse instead of always up
* Limited food inventory (i.e., ammo)
* Animals have hunger/health bars. Uses OnGUI()
* Animated score icons float up and expand to make scoring more rewarding
* Animal animations for walking and feeding are used
* Game over panel with score
* Pause screen with continue and restart buttons
* Start menu with start game and leaderboard buttons
* In-game leaderboard using UnityWebRequest
* [Online leaderboard](https://osaka.jimu.net/cwc/) with all player scores
* Tool tips on start menu
* Save player name using PlayerPrefs