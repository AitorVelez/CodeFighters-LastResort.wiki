# Page Content
1. [**Narrative Structure**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#narrative-structure)
2. [**Analysis of each level**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#analysis-of-each-level)
    * [_Level 1 - City Wasteland_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#level-1---city-wasteland)
    * [_Level 2 - Flooded Wasteland_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#level-2---flooded-wasteland)
    * [_Level 3 - Cave Lair_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#level-3----cave-lair)
    * [_Level 4 - Volcano Lair_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#level-4----volcano-lair)
    * [_Level 5 - Outer Space_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#level-5---outer-space)
3. [**Main Characters**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#main-characters)
4. [**Enemies**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#enemies)
    * [_Common enemies_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#common-enemies)
    * [_Bosses_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#bosses)
    * [_Shooting fix enemies_](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#shooting-fix-enemies)
5. [**Items and Power-Ups**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#items-and-powerups)
8. [**Gameplay**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#gameplay)
9. [**Controls**](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Design#controls)

# Narrative Structure

The game is set in the year 2990 AD. World's population has risen until 90 billon inhabitants. Due to the exessive use of petrollium and its destructive air pollution, humans had turned the land into a vast desert, and they have started the space emigration.

Humans have started building cities in the space, but then a dangerous signal is traced. There's a computer virus in the main computer of the third colony. With an alien advanced science,the computer has taken over and it is killing people. Colonies and cities have been invaded by mobile machines, which are programmed to terminate human lifeform. 

All battle-torn space veterans are defeated, and they turn out to be computer's soldiers. There's a last operation to be done: LAST RESORT.

# Analysis of each level

### Level 1 - _City Wasteland_

The first level starts with a spawn of common flying enemies and proceeds to introduce "jumpers". When the player gets to the tunnel, the screen fills up with enemies; then, by leaving it behind, the final part of the level becomes less complicated. 

### Level 2 - _Flooded Wasteland_
As it begins, an elongated enemy shows up and follows the ship: having to confront it can be tedious. Moving on, a sequence of turrets awaits. It is indeed recommendable to use the full height of the screen. The boss' movement and attack is very limited in range. 

### Level 3 -  _Cave Lair_

A ship will appear multiple times and the user should be safe only if (s)he stays at the top. After destroying it, many enemies spawn and approach the spaceship in circles. Finally, the robot boss can be defeated by aiming to its red orb. 

### Level 4 -  _Volcano Lair_

This level does not follow the general pattern. Instead, it focuses on making the user struggle with the screen size and movements. Therefore, it requires a refined technique. 

### Level 5 - _Outer Space_

The player must make his way into the ship, where (s)he is quickly bombarded. Right after, it is posible to place yourself in a spot where you can avoid the ship's missiles and simultaneously eliminiate enemies. At the end, having gone through an asteroid field, the final boss (alien) shows up.  


## Main Characters

| Character     | Name          |
|:-------------:|:-------------:|
|![P1](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Main%20characters/Player1.png?raw=true)               | TZ-024        |
|![P2](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Main%20characters/Player2.png?raw=true)               | YS-024        |


## Enemies 

### Common Enemies

| Character| Name| Behaviour|Stages at which it appears|Hits|Points|
|:-------------:|:-------------:|:-------------|:------------- |:----:|:------:|
|![Bumblebee](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/common_bee.png)|**Bumble bee**|They move in a straight horizontal line from right to left.|Stage 1, 2|1| 100  |
|![Blue Car](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/blue_car_01.png)![Brown car](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/brown_car_01.png)![Red Car](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/red_car_01.png)|**Cars**|They are not exactly "enemies" as they do not represent any danger to the player. These cars are located in the bottom and move to the right of the screen, at different speeds. They can be killed to gain extra score points.|Stage 1|1|100|
|![Iron Craw](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/iron_craw.png)|**Iron claw**|It spawns little drones that follow the Space Ship for a period of time. Ends up going out of screen through the left if not killed.|Stage 1|30|1000| 
|![Dancer](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/dancer.png)|**Rinhos**|They go up and down through the screen while moving to the left.|Stages 1, 2, 3, 4, 5|5|300|
|![Helper](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/power_up_dropper.png)|**Helper**|It goes up and down, while crossing the screen from right to left. It drops a power up when killed.|Stages 1, 2, 3, 4 ,5|1|100|
|![Lamella](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/lamella.png)|**Lamella**| They spawn and, after a brief delay, they fly to the last position of the space ship. If they don't hit the spaceship they disappear.|Stages 1, 3, 4, 5|1|100|
|![Tank](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/tank.png)|**Tank**|Shots two turrets to the spaceship if the spaceship is above it. The turrets will not reach the player if it is on the bottom side of the screen.|Stage 1|60?|2000|
|![Metal bee](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/bee.png)|**Metal bee**|This enemy follows the spaceship for a period of time. After this period, it gives up and goes off the screen through the left.|Stages 1, 2, 3, 4, 5|6|300|
|![Red Lamella img](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/Minion.png?raw=true)|**Red Lamella**|It's the same as Lamella, but way harder to kill and most importantly it does not disappear. It keeps chasing the player untill its killed. It spawns with the final bosses of each stage.|Stages 1, 2, 3, 4, 5|11|300|
|![Bounty Hunter](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/enemy01_lvl2.png)|**Bounty Hunter**|In first place they play through the "background" to "approach" the space ship, showing their height on the screen. When they are near (same distance as the spaceship) then they propulse themselves to the left of the screen in a straight line.|Stage 2|1|100|
|![Enemy 02](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/enemy_02.png)|**Big Bounty Hunter**|They spawn from a hangar. They ascend or descend (as they appear both on the top or the bottom of the screen) to the height of the player and then they fastly fly forward(left of the screen). In their ascension/descension, they don't reach the other edge of the screen so there is a "free" spot for the player there.|Stage 2|1|200|
|![Gustav](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/gustav.png)|**Gustav**|This enemy with worm-like appearence, emerges from the sea. It follows the player throught the screen. He can rest the chase for a moments by diving in the water for trying it again in a moment. Its weak point is in the head.  |Stage 2|?|1000|
|![Barrel](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/barrel.png)|**Barrels**|This flying barrel has an enemy on it. If you are close enough, this enemy peeks out of it and shots lasers in one direction. They can only shoot in the 8 cardinal directions and once at a time. If the enemy is not out of the barrel, it has much more resistance to damage.|Stage 2|2|300|  
|![Smart Tank](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/TankLVL2-3.png)|**SmartTank**|This tank can be either on the top or on the bottom of the tunnel. It launches pairs of targeted missiles. These ones keep on changing their direction targetting the spaceship, and if they are not able to kill it after a while, they fly out of screen in the last direction they where pointing. These missiles can be destroyed by shooting them.|Stage 2, 3|17|500|
|![Red Bird](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/red_bird.png)|**Red Birds**|This enemy crosses the screen from right to left, while moving fastly up and down|Stage 3,4,5|1|100|
|![Jumper](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/jumper.png)|**Jumpers**|It appears jumping from the sea or spawned by the submarine. It shoots a laser in a horizontal straight line, while moving slowly towards the player's spaceship.|Stage 3|1|300| 
|![Claydol](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/claydol.png)|**Claydol**|It spawns in the ground and it propulses itself towards the spaceship. It doesn't have any kind of weapon, just tries to collide with the player. If it doesn't succeed, it will try again until its killed.|Stage 3|2|200|
|![The Eye](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/the_eye.png)|**The Eye**|This enemy appears from the background. It roams through the screen, then stops and opens itself, showing its both eyes. Then it shoots two fast lasers at the player. It has four laser shooters (one at every corner), so it can shoot the player wherever it is. It can only be damaged shooting at its eyes.|Stage 3|5|2000|
|![RedBug](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/RedBugLVL4.png?raw=true)|**Red Bug**|This enemy can be either on the ceiling or the ground. It shots three fireballs in an arch shape. The center fireball targets the last position of the player. These fireballs can be destroyed with the player's drone.|Stage 3, 4|1|200|
|![Shooting Capsule](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/capsules.png)|**Shooting Capsule**|This enemy appears both on the ceiling and the ground of the tunnel. It has one bigger capsule on the center, and two smaller ones at its side. The set moves horizontally, and the smaller capsules moves asswell, moving away and getting closer from the central one.  All this capsules shoot a blast of fire in a straight vertical line. It doesn't have different lives, so if you destroy one of the capsules, you destroy the whole set.|Stage 4|?|2000|
|![Ground Armor](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/ground_armor.png)|**Ground Armor**|It only walks left and right. It fills a vital space, because its a really small and closed area, and the enemy it's relatively big. Its only job is to disturb the player, because it doesn't shoot any missiles or fireballs.|Stage 5|3|200|
|![Space armor](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/space_armor.png)|**Space Armor**|This enemy spawns in a hangar. It flies upwards, and when to certain height, it goes down again, hiding part of his boddy on the hangar. In the higher point, it charges forward to the player.While doing all this, it periodically shots a fast red laser in a horizantal straight line. If the hangar is destroyed, all the space armors are destroyed asswell.|Stage 5|?|200|
|![Armored Exoskeleton](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/armored_exoskeleton.png)|**Armored Exoskeleton**|This enemy also spawns from a hangar. It chases the player around, while shooting a fireball at his direction. It can be a really annoying enemy, and if this wasn't enough, it spawns at a high rate. |Stage 5|1|300|
|![Asteroid](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/asteroid.png)|**Ateroids**|This is not exactly an "enemy" but rather an obsticle. They appear in mass, spawning out of screen, and crossing it. They have different size, different speeds, and different directions. They don't have an easy pattern to the eye. It's all of this, and the fact that they spawn in huge quantities, that make this part really challenging. The health points on each are different, and depens on the size of the asteroid.|Stage 5|1-4|100|
|![Space Eye](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/space_eye.png)|**Space Eye**|It moves up and down at a constant speed.  Periodically, as it opens its "eye", it shoots three big fireballs to the left, in a straight horizontal line. It fills the whole tunnel, so the player has to kill it must be killed if the player wants to progress. There are a great quantity of these enemies in the tunnel, which makes it a really difficult part. It can only be damaged shooting at the opened eye. The player can pass between the fireballs, but must be really precise.|Stage 5|10|300|

### Bosses
| Character| Name| Behaviour|Stages at which it appears|Hits|Points|
|:-------------:|:-------------:|:-------------|:------------- |:----:|:------:|
|![Brucken](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/Boss%20Lvl%201.png?raw=true)|**Brucken**|Its the final boss of the first stage. It has 3 sets of movements: First it shots a fireball in a straight line from his core, at the bottom of its boddy. Secondly, it charges fastly towards the spaceship. And the last one consists in spitting dangerous acid from his mouth. Its weak point is in the mentioned core. |Stage 1|?|5000|
|![Mechanical Crabb](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/mechanical_crabb.png)|**Mechanical Crab (Boss 2)**|This boss has 3 parts. One central part, where the flamethrower and the two weapons are located, and two extensions that are in contact with the top and the bottom of the tunnel. It has 3 sets of attack. The flamethrower, throws flames with high range and width. The two weapons shot toxic rays in straight line and high rate. And finally the two extensions throw guided drones that follow the player. Its weak point is located in the flamethrower.|Stage 2|?|5000| 
|![Boddy golden Robot](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/golden_robot_body.png)![Legs Golden Robot](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/golden_robot_legs.png)|**Golden Robot (Boss 3)**|The third boss of the game falls into the ground, and the player is only able to see it's lower body, that is formed by mechanical legs. At this moment the boss will spawn a little flying enemy that will start dropping bombs that explode when they fall into the ground, auto-targeted rockets will be launched to the player as well. When the boss shoots a big red energy projetcile from the knee, he will show his vulnerable part. When the legs have been destroyed the upper part of the boss will fall, and it will start moving backwards, to shot bullets that go up against the player and to the front, releasing blue energy disks that follow the player.|Stage 3|?|5000|
|![Boss Level 4](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/boss_lvl4.png)|**Boss 4**|This boss will control the player's space by closing the upper and lower tunnels, since the boss is a cube that is most likely going to be static, but will shoot auto-targeted energy spheres and also auto-targeted fire spheres, although the turrets attached to the boss when it expands can be destroyed earlier, preventing damage. To destroy this boss the player must destroy the 2 green cores attached at each side of the boss.|Stage 4|?|5000|
|![King](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/Enemies%20sprite%20for%20table/KING.png)|**THE KING**|The king is the alien that infected the main computer, corrupting everything. There are plenty of turrets protecting this boss, this ones respawn after a short period of time after being killed. At first it has a protective shell that can be easily destroyed, then the king can start shooting a laser that expands in 8 different axis after reaching a range. His little mouth is his weak point   |Stage 5|?|5000|


### Shooting fix enemies

|Picture        |Behaviour      |Stages at which it appears|
|:-------------:|:------------- |:------------------------:|
|![TurretLVL2](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/turretLVL2.png?raw=true)|The way becomes narrow and we find that the top and the bottom of the screen is full of these turrets, they shot small fireballs towards you. The speed of the shoot is not very fast, but the big quantity of turrets put you in a dangerous situation.|2                          |
|![TurrLVL3](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/ShipTurretLVL3.png?raw=true)|These turrets behave in a similar way as the previous one does. They shot fireballs, but in this level the speed of the bullets has been increased.These turrets are situated at the top of the ship.|3                          |
|![sandwich](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/OpenCloseEnemyLVL4.png?raw=true)|This enemy can only be killed when it is opened, and we hit him in the center. It shots a big blue laser in both left and right directions.|3                          |
|![turr4](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/BigRotaryLVL4.png?raw=true)|The circular mass spins around at a constant speed. The turrets, located at the edge of the circumference, shoot straight lasers at the direction they are pointing.|4|
|![Ciliner](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/EmergingCylinderLVL4.png?raw=true)|This object comes out from lava.It doesn't shot at you in any case. You just have to avoid it so as not to die. |4                          |
|![Turret5.1](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/Turret1LVL5.png?raw=true)|This turret shots 3 fireballs, the fireball in the middle points at the player, and the other 2 point upper and belower.|5                          |
|![Turret5.2](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/Turret2LVL5.png?raw=true)|These turrets are situated at the top of the spaceship. They shot a blue laser. First they shot up,and the laser stays in the same altitude where the player is. Then the laser goes towards the player.| 5                         |
|![Turret5.3](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/Turret3LVL5.png?raw=true)|This turret shots auto-guided fireballs, one by one,               |  5                        |
|![Turret5.4](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/Turret4LVL5.png?raw=true)|This turret shots an autoguided misile that follows you all time. It will kll you unless you shot at it,because it is very difficult to avoid it.|   5                       |
|![Turret 5.5](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/OtherShootingElements/Turret5LVL5.png?raw=true)|This turret shots 5 fireballs on every shot. It is situated at the final part of the spaceship.               |    5                      |




### Items and powerups

| Pow(picture)  | Name          |Description                                                  |
|:-------------:|:-------------:|:----------------------------------------------------------- |
|![BlueH](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/HBox/BlueH.png?raw=true) ![RedH](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/HBox/RedH.png?raw=true)               |**H power**        |The H pick-up gives you cluster missiles.                    |               
|![BlueL](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/LBox/BlueL.png?raw=true) ![RedL](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/LBox/RedL.png?raw=true)               |**L power**        |The L pick-up gives you lasers.                              | 
|![Blue G](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/GBox/BlueG.png?raw=true) ![RedG](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/GBox/RedG.png?raw=true)              |**G power**       |The G power is two missiles that fly above and below you.    | 
|![Spow](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/SBox.png?raw=true)               |**S power**        |This will boost your speed and maneuverability.              | 
|![Zpow](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Sprites/Powerups/ZBox.png?raw=true)                    |**Zpower**        |This will slow you down, so avoid it.                        |        

#### NOTE: Blue vs. Red power
***
H, L and G power can be red or blue. The blue orb rebounds off walls, while the red orb rolls along walls and hit
anything in the way.




## Gameplay

The experience is divided in 5 levels. On each of them the player is inmediately thrown into the battle right from the start. There is actually a pattern: firstly, low level enemies that can be avoided without struggle, then the user is tested by having to deal with "magnet" enemies, that is to say they follow the spaceship whenever it goes and they try to collide with it. At this point, the player should be using a power-up because noy only must (s)he eliminate them, but   also a spawn of misiles; both of them combined represent a major threat. Finally, the boss comes up.                 

## Controls

The game controls are 1 joystick and 2 buttons per player. The movement of the spaceship can be controlled with the joystick along with the movement of the indestructible robot drone. The weapon of the spaceship can be shot with the button A. This weapon is unidirectional, meaning that it only can shoot to the right of the screen and horizontally. The weapon, as mentioned above, can be upgraded with three levels of three different types of firepower. Additionally, you can obtain extra speed collecting a power-up.

![NeoGeo ](https://github.com/AitorVelez/CodeFighters-LastResort/blob/master/Wiki/Design/neogeoarcade.jpg) 

As explained before, the drone must be obtained before being able to use it. The movement of the spaceship follows the direction of the joystick, while the drone goes to the opposite way, rotating around the spaceship. The drone is provided of an extra weapon. This weapon is multi-directional due to the rotation of the drone. Furthermore, the drone can be launched and it will fly through the screen damaging every enemy that crosses. After colliding with certain enemies, or with certain terrain of the map, the drone will fly the way back to the initial position also damaging enemies on its way.
The launching is engaged by holding the A button. The more it charges the higher the damage it deals.  


The rotation of the drone can be locked and released by pressing the button B. Once its locked, the drone will mantain its relative position with the spaceship. This can be used as an efficient shield, as the drone is undestructible, and it will protect the spaceship from certain and small enemies and small projectiles. Althought the movement rotation is locked, the rotation of the drone itself its still active, so it still can shot its bullets in multiple direction.






[Previous page](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/Audio)        
[Next page](https://github.com/AitorVelez/CodeFighters-LastResort/wiki/General-Analysis)