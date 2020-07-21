![Banner](https://github.com/jimu/CwCAnimalFarm/blob/master/images/banner.jpg?raw=true)
# Animal Farm Design Document
## Summary
You play Mr. Jones, owner of Manor Farm in this overhead 3D game.  You move across a scrolling map of your farm trying to keep your animals well-fed and thus happy by throwing food at them.  Hungry animals become vicious and will attack you.

## Project Concept
### Player Control
* You control a human 3D avatar in this top down game using the WASD keys to move around the map.
* Mouse controls aiming
* Left button fires.
* Switch food (ammo) with 1-2-3 keys

### Basic Gameplay
* Animals appear from the top and sides of the screen
* Fed animals move in a straight line
* Hungry animals move randomly
* Angry animals move toward player
* Player must avoid contact with animals
* Animals leaving screen may have negative consequences (score, health, ...)

### Sound and Effects
* Background wind and farm noises
* Food firing
* Animal idle noises
* Animal angry noises
* Animal fed
* Particle effects when player contacts animal or feeds animal

### Mechanics
* Animals must be fed compatible ammo (bird = seed, horses = hay, pigs = meat)
* Move over power ups include increased ROF, range, movement speed, turning speed, health.
* Health depleted from contact with animals.  Game over when health is 0.
* Game gets progressively harder with more animals and animal types who require more food and are quicker to anger
* Impact with larger animals will push player away

### User Interface
Game screen:
* Health bar
* Life count
#### Screens
* Title screen
* Game over screen
* Stage/Score screen
* Enter your initials screen for high score
* High score screen
* Start game - type screen (single player, multiplayer)

## Timeline
2020-07-20 Design document
2020-07-21 Tutorial with primitives
2020-07-22 Game Assets
2020-07-23 High Scores
2020-07-24 Custom Assets and Graphics
2020-07-25 Multiplayer
2020-07-26 Play testing
2020-07-27 Release



### Optional Features
* Scrolling map
* Multiple levels
* Money pickups and Upgrade Store to spend it
* High score table
* Multi-player
* Achievements
* Boss levels

### Target Audience
* Indie game fans
* Overhead shooter fans
* Ages 8-40

### Target Platforms
* Windows PC
* WebGL/Github/Google hosting
* Newgrounds

## Setting & Culture
* Game assets will have a 1930 communism ascetic. Reds and gold color scheme
* Animal farm quotes will appear in-game as graffiti and interstitial screens
* Fat pig bosses



