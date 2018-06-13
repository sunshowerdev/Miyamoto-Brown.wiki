# Damage Overview
Damage in Miyamoto Brown is calculated in the same way for both the player and enemies. Each source of damage is given a category to determine its effects on the recipient of the damage. **Damage Types have nothing to do with the amount of damage received,** even if the two usually correlate similarly. They are totally separate values.

## Damage Tenets (Unbreakable Rules of Damage)
1. Player and Enemies CANNOT ACT while taking damage (henceforth known as _hitstun_). Other objects may act upon them, such as when a player or enemy reacts to damage by being thrown back into a wall, and entering a state of 'wallbounce'. 
2. By default, touching an enemy should not deal damage. Think of Miyamoto Brown's environment as a fighting game microcosm. The only exception to this would be when it is obvious (i.e. an enemy covered in spikes, an enemy literally on fire)
3. ALL damage types must be categorized into one of the below categories.

## Damage Types

### Environmental (dmg_env)
Examples: A falling chandelier. Standing in fire. Jets of steam.

Environmental damage is an oddball category for various damage in the environment that cannot be blocked against, but may behave similarly to other types of damage.

### Light (dmg_light)
Examples: A basic punch. A swing with a small pocket knife. A jab. A peck from a bird. 

Light damage comprises of many lighter attacks which can lead into heavier ones. Players and enemies both react to light damage by flinching, indicating their pain. 

### Medium (dmg_med)
Examples: A haymaker. A strong kick. A blow from a baseball bat. A katana. A tackle. A blast from a grenade.

Medium damage comprises of combo "enders", or more powerful attacks. Players and enemies both react to medium damage by being knocked back. Most enemy attacks fall under this category.

If an entity is knocked back from Medium damage and hits a wall, they will enter a state of "wallbounce", which merely means that they are stunned for a second before falling onto the ground.

### Heavy (dmg_heavy)*
Examples: An earth-shattering kick. A massive explosion. A super punch from a boss. Getting hit by a car. A giant, ridiculous laser. A devastating gut punch.

*Heavy damage is rare, used only for ultimate attacks by the player, by some boss attacks, and by very few (if any) enemy attacks. Damage reactions here are far more cinematic. The main component of heavy damage involves "grounding" an entity by knocking them onto the ground, where they must then stand back up again before able to take further damage. The regular variant of heavy damage, dmg_heavy, simply causes an enemy to fall backward as if taking medium damage. The difference is that they do not land on their feet, but are instead knocked to the ground.

There are three sub-types of this damage type:

1. dmg_heavy-hori: This damage causes the opponent to fly backwards horizontally in a straight line until they hit a wall, whereupon they will bounce painfully off of it.
2. dmg_heavy-vert: This damage causes the opponent to fly upwards vertically in a straight line until they hit a ceiling, or if there is no ceiling, they will fly off screen, and back towards the ground at the same speed in but a few moments.
3. dmg_heavy-meteor: This damage is mainly used by the player. This damage causes an aerial opponent to fly towards the ground in the direction dictated by the used move, almost as if akin to a spiked volleyball. If they hit other enemies, they will inflict medium damage type.

### Projectile (dmg_proj)
Examples: Bullets. Balls of chi. Shurikens.

Projectiles, for the sake of damage types, can be treated similarly to Light damage. The difference here is, however, that several techniques and game mechanics interact with projectiles in some way. You can reflect projectiles with the Serene Palm, reflect them with the rapid fire punch, or otherwise deal with them in ways you could not do with other damage types. Therefore, although sparse, this distinction is important.