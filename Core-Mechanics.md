## Player Movement
* The player can freely move around the 3D level which includes jumping onto platforms and hiding behind obstacles in order to progress
* 3rd person camera movement with typical PC controls
* LMB to attack
* 'E' to toggle disguise on/off

# Stealth and Combat Mechanics - REVISED 16/08/2026

## Stealth
* Most angels project vision cones that represent their line of sight. These cones are visible to the player.
* If the player lingers in an angel's vision for too long, the angel becomes **alerted**, and the player can become **spotted**
* Angels patrol through the level in pre-programmed routes, and look at specific places at set intervals.
* The player is **hidden** whilst they are outside the vision cones of all enemies, and no enemies have been alerted
* Whilst **hidden**, the player can move and act freely.
* If the player wanders into an angel's line of sight, the angel becomes **alerted**
* **Alerted** angels cannot be killed, and will investigate the player's last known position
* Angels stop being **alerted** and return to their patrol after a set time
* If the player fails to get out of the line of sight of an **alerted** angel, the player becomes **spotted**
* When the player is **spotted**, all nearby angels are **alerted** and the player becomes **bound**, completely disabling their disguise and weapon
* When the player is **spotted**, angels that see them will chase them down and attack, quickly killing the player
* If the player can successfully escape all angels pursuing them and hide somewhere, they will lose their **spotted** status eventually, and angels will return to their patrols

## Disguise
* The player can **disguise** themselves, allowing them to walk through angel's vision cones without **alerting** them or being **spotted**
* While **disguised** and standing in an angel's vision cone, the player's **disguise meter** drains
* If the player's **disguise meter** runs out, their **disguise** breaks and the player is immediately **spotted**
* If the player removes their **disguise** or attacks in an angel's vision cone, they are immediately **spotted** 
* The player can replenish their **disguise meter** by picking up collectible angel remains in the level, which respawn after a set time

## Combat
* The player can attack in the direction they are looking using the attack button (LMB by default)
* The player can instantly kill basic enemies by sneaking up and attacking them from behind
* Enemies cannot be killed whilst they are **alerted** - they will shield themselves from the player
* Whilst **spotted** the player is **bound** and cannot attack at all
* Slain angels respawn at set points in the map after a set time, or if the player themself dies and respawns
* Some enemies, such as Baby-Eyes and the Seraphim, cannot be killed and present novel challenges to the player

## Angel Interaction
**Eyeballs**: These angels hover around in the level, and if the player wanders into their line of sight they will quickly spot them. If the player is disguised, they begin draining the disguise's 'strength' causing it to vanish. If the player is or becomes undisguised, the cherub gives chase and tries to attack them, depleting the player's health.

**Baby-Eyes**: These juvenile eyeballs can be found growing inside underground caves, buried in nests across walls and ceilings. They cannot be killed whilst lying in their nests, and though they won't give chase themselves, they will cry out and alert nearby angels if the player crosses their line of sight.

**Snitch**: A variant of the Eyeball found near the Seraphim. If the snitch spots the player, they quickly drain their disguise. If the player is undisguised around them, they move towards and 'alert' the Seraphim, causing it to become more aggressive and move towards the player for a period of time.

**Seraphim**: The Seraphim hovers high above the ground, and cannot be attacked or killed. It patrols the area around it, sweeping the floor with a large beam representing its vision that moves randomly. If the player stands in this zone, their disguise depletes rapidly, and the Seraphim kills them instantly if they are undisguised and spotted in this way. If the Seraphim is alerted by a Snitch, it speeds up and actively pursues the player if they are nearby. Its zone of vision will move towards the player, trying to spot them. The Seraphim stops actively pursuing the player and goes back to searching after some time has passed, unless a Snitch continues to alert it.


## Death
* The player has a health bar that can be refilled by pickups scattered around the level
* If the player gets too close to the Seraphim for too long, they die
* Cherubs can pursue and damage the player, killing them if their health is depleted
* When the player dies, they return to the last checkpoint zone they touched, and the contents of the level are reset.

## Misc
* Menus: Main, Pause (play, controls, quit)
* Background music
* SFX

---

# Stealth and Combat Mechanics - OLD

*The following section contains the old writeup for our game's stealth and combat mechanics. This is here for archival use only. Refer to the revised section above for current project information.*

## Stealth
* Players must avoid the angels by sneaking though the level
* Even though the Cherubs can be killed, if spotted the player will be chased and attacked causing them to lose health
* By using the obstacles in the level the player can move undetected and if they are spotted players can hide behind the obstacles
* Angels can only see for a set distance around them, and if the player is in that distance and not hidden by objects, the angel will spot them after a short time

## Disguise
* If the player kills a Cherub they will be able to equip a disguise. You are essentially collecting pieces of them to build this disguise
* This disguise can be toggled on or off using the 'E/e' key
* If a player remains undisguised they time between them being spotted and attacked is shortened
* If the player is disguised that time will increase
* If the player stays within the eyesight of the Cherubs the strength of the disguise will diminish
* If the player stays within the eyesight of the Seraphim the strength of the disguise will diminish faster

## Attack
* When players click on the angels they will activate the attack sequence, killing the angels
* Angels cannot be killed any other way
* When an angel is attacked, it is instantly killed, but angels respawn after a period of time has passed
* The Seraphim cannot be killed