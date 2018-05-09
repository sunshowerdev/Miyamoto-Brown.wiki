All enemies will follow these universal mechanics within their behaviors of interacting with damage.

# ENEMY HEALTH
Enemies do not have health bars in Miyamoto Brown. Most are very easy to dispatch in only a few hits. However, due to much of the gameplay focusing on combos and multiple hits, we want players to be able to enjoy this mechanic without the enemies dying too quickly. As such, treat damage with the following rules:

1. When enemies are inflicted with **nonlethal** damage, they will flash white.
2. When enemies are inflicted with **lethal** damage they will flash red.
--2a. At this point, if the enemy is on the ground after _exiting_ a damaged state and NOT in the middle of an airborne state (i.e. being juggled by the player), they will have their death animation play (usually being knocked back). At this point, the enemy will die after this "dead_grounded" animation is finished. They are no longer in a state where the player can interact with them.
--2b. However, if the enemy is put into a state where they are not on the ground, such as being thrown, being knocked into the air, or otherwise not being in their idle, grounded state upon taking lethal damage, the player can continue hitting them as long as they are able. Since enemies can be used as projectiles in some attacks, this is preferable. Any additional damage after inflicting lethal damage will have the same effect of the enemy flashing red, and a more harsh sound effect playing to indicate this. 

When the enemy in this lethal state is knocked to the ground, it will not get up. It will immediately enter its "dead_grounded" animation, after which it will die. 

# UNIVERSAL ANIMATIONS
"idle": Base animation for all enemies. When taking lethal damage, if they are able to return to this idle animation before any other action is taken upon them, they enter their death animation.

"hitstun": Animation that plays when the enemy receives damage. Note that some enemies may not necessarily go into a state of hitstun when taking damage, such as larger enemies. Those enemies will simply flash and take damage, but not have their actions interrupted.

"death_anim": Animation for when enemies return to an idle state after having taken lethal damage. They enter this death animation to signify that no further action can be taken against them. Afterwards, they usually transition to "dead_grounded", although some enemies have death animations that do not require this. There may already be a built in animation for this. 

"dead_grounded": Animation for when enemies are grounded after having taken lethal damage. If in this state, the enemy will die afterward.

"grounded": Animation for when enemies are grounded after having taken damage which puts them into this state (i.e. from some throws, falling from being knocked up, falling from being knocked down, heavy attacks, etc.). Enemies in a grounded state can only receive damage from specific sources.

