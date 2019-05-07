# Explanation

This page specifies how certain mechanics are implemented. If you disagree that is how the mechanic should function because X server implemented it differently it is unlikely to be changed until Classic is actually released. If this page states something else that is not actually the case in the code then feel free to contact me or open an issue.

Missing a mechanic that you would like clarification on? Contact me or open an issue.

# Glancing Blows

Implemented as:

* Stacking 10% chance, starting at 0% at (tlvl - clvl) <= -1 (e.g. clvl 60 vs 59 mobs) to 40% at (tlvl - clvl) >= 3  (e.g. clvl 60 vs 63 mobs)
* Damage reduction is modeled as a linear increase from 70% damage dealt at minimum ((t_defense - c_wpnskill) >= 15, or in other words 300 wpn skill vs a 63 mob suffers maximum reduction). Each weapon skill point between (t_defense - c_wpnskill) < 15) and (t_defense - c_wpnskill) > 5) grants 3% additional increase to glancing blow damage, causing glancing blows to deal 100% damage at 310 weapon skill assuming t_defense = 315 (tlvl 63). ***Note: Private server implementations have varied greatly (e.g. non-linear, capped at 315 instead of 310, etc.). This mechanic will not be implemented differently until Classic is released and gives us the factual answer, however a setting may be provided to allow the user to use a non-linear 315 formula instead.***

# Chance-on-hit Procs

* Cannot proc recursively, e.g. the nature damage proc on Misplaced Servo Arm cannot proc the nature damage proc again.
* Certain procs *can* trigger other procs (extra attacks from e.g. Windfury Totem / Hand of Justice, Seal of Command), however during a single proc "session" all active procs can only proc once in total. Example: Assume 3 procs are active; Fiery Weapon, Extra Attack, Misplaced Servo Arm. A possible proc check would be: "Mainhand procs Fiery Weapon, Extra Attack, but not Misplaced Servo Arm. Extra Attack procs Misplaced Servo Arm, while Fiery Weapon and Extra Attack (itself) are ignored because they have already procced that session.".
* Mainhand and offhand have equal chance to trigger procs. For trinket procs this seem to not necessarily be the case. This is planned to be investigated further to find out if offhand proc rates should be less than its mainhand equivalent.

## Extra attack procs

* Cannot proc recursively.
* Can trigger extra attacks from other sources (e.g. extra attack from Windfury Totem can trigger Hand of Justice, and vice versa), assuming the proc has not already succeeded in that proc "session". 
* Can trigger other procs (e.g. Fiery Weapon), assuming the proc has not already succeeded in that proc "session".
* Rolls on the entire hit table: can miss/dodge/parry/block/block crit/glance/hit/crit.
* Mainhand swing-timer is ***not*** reset either from procs triggered by mainhand effects nor from offhand effects. ***Note: current implementation likely incorrect if classic is vanilla-like. On retail, however, extra attack effects do not reset the mainhand swing timer.***

## Seal of Command proc

* Cannot proc recursively.
* The actual hit and subsequent proc check is delayed by 0.5 seconds. This allows the proc check to roll every applicable proc, regardless if they procced during the initial event that procced the Seal of Command effect. Note that Seal of Command cannot proc itself either directly nor indirectly via a triggered Extra Attack during this proc check.
* While the proc "is in the air" during that 0.5 second delay Seal of Command cannot proc again.

# Attack speed effects

Implemented as immediate effects; increased attack speed effects immediately updates the swing timer and the next attack. When lost, the attack speed immediately delays the next swing.  ***Note: this implementation will likely have to change as data become available. Although the chosen implementation is more precise, it seems the actual mechanic in place during vanilla updated the swing-timer on the next attack.***

## Example of gaining and losing an attack speed buff

Assume wielding a single weapon with 2s weapon speed.

Planned attacks:
* 0.0 Mainhand
* 2.0 Mainhand
* 4.0 Mainhand
* etc.

Then the following occurs if an increased attack speed effect is gained:
* 0.0 Auto-attack HIT
* 1.0 You gain Super Flurry of 100% Attack Speed: Reduce the 50% remaining on the swingtimer by 1 / (1 + 1), or 50%.
* 1.5 Auto-attack HIT, next attack at 2.5
* 2.5 Auto-attack HIT, next attack at 3.5
* 3.5 Auto-attack HIT, next attack at 4.5
* 4.0 You lose Super Flurry of 100% Attack Speed: Increase the 50% remaining on the swingtimer by (1 + 1), or 100%.
* 5.0 Auto-attack HIT, next attack at 7.0
* 7.0 Auto-attack HIT, next attack at 9.0
* etc.

# Spell tables

The implementation of spells dealing damage in schools other than physical uses a two-roll system.

1. Roll to hit based on delta between target level and player level, adjusted by spell hit talents / equipment.
2. If miss do not continue.
3. If full resist do not continue.
3. Roll crit.

This implies that spells has to hit before they can crit, unlike abilities rolling on the physical ability table (which uses a one-roll system).

The hit-check in (1) cannot be reduced below 1% and cannot exceed 39% (as returned by `get_spell_miss_chance_from_lvl_diff` in Mechanics/Mechanics.cpp). Example: a lvl 60 player vs a 63 target suffers a 17% miss chance, 16% of which can be mitigated via talents / equipment.

The full resist check in (3) does not trigger any spell hit effects if the spell is indeed fully resisted. Or more truthfully, they *should not* trigger spell hit effects, but because this is implemented on a per spell basis it has to be tested individually to make sure there are no inconsistencies.

Regarding (4): because crits are rolled on the subset of attack attempts that actually land and deal damage the percentage of crits per spell will always seem (and is) lower than the character sheet spell crit.

## Partial resist table

The roll for determining partial resists uses a table that is based on the target's resistance to the specific magic school. The implemented table should (barring any bugs) implement a behavior identical to the table given in [this link for a private server implementation](http://vanillagaming.org/forum/index.php?topic=15951.0). The implementation is found in [Mechanics.cpp](https://github.com/timhul/ClassicSim/blob/master/Mechanics/Mechanics.cpp), and in particular the `get_partial_N_chance` where N is 25, 50, 75, and `get_full_resist_chance` for full resists.

