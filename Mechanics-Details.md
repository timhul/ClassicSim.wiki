# Explanation

This page specifies how certain mechanics are implemented. If you disagree that is how the mechanic should function because X server implemented it differently it is unlikely to be changed until Classic is actually released. If this page states something else that is not actually the case in the code then feel free to contact me or open an issue.

Missing a mechanic that you would like clarification on? Contact me or open an issue.

# Glancing Blows

Implemented as:

* Stacking 10% chance, starting at 0% at (tlvl - clvl) <= -1 (e.g. clvl 60 vs 59 mobs) to 40% at (tlvl - clvl) >= 3  (e.g. clvl 60 vs 63 mobs)
* Damage reduction is modeled as a linear increase from 70% damage dealt at minimum ((t_defense - c_wpnskill) >= 15, or in other words 300 wpn skill vs a 63 mob suffers maximum reduction). Each weapon skill point between (t_defense - c_wpnskill) < 15) and (t_defense - c_wpnskill) > 5) grants 3% additional increase to glancing blow damage, causing glancing blows to deal 100% damage at 310 weapon skill assuming t_defense = 315 (tlvl 63). *Note: I have seen multiple different implementations on priv servers (e.g. non-linear, capped at 315 instead of 310, etc.), but the vanilla implementation seem to be purely linear from 300-310, after which only crit/hit/parry/dodge is improved by increasing weapon skill. This mechanic will not be implemented differently until Classic is released and gives us the factual answer.*

# Chance-on-hit Procs

* Cannot proc recursively (a proc cannot *directly* trigger itself), e.g. the Nature damage proc on Misplaced Servo Arm cannot proc the nature damage proc again.
* In general procs cannot trigger other procs, e.g. the Nature damage proc on Misplaced Servo Arm cannot trigger Hand of Justice. There is an exception at the time of writing; procs that grant extra attacks (including Windfury, Hand of Justice, Ironfoe, Sword Specialization) can trigger procs off of the extra attack, including another extra attack proc. This is planned to be changed such that extra attacks do not run the proc trigger checks. This currently happens because too much of the program branch flow is used for both extra attacks and regular auto attacks.
* Mainhand and offhand have equal chance to trigger procs. For trinket procs this seem to not necessarily be the case. This is planned to be investigated further to find out if offhand proc rates should be less than its mainhand equivalent.

## Extra attack procs

* Can proc recursively (planned to be changed).
* Can proc other procs (planned to be changed).
* Rolls on the entire hit table: can miss/dodge/parry/block/block crit/glance/hit/crit.
* Mainhand swing-timer is ***not*** reset either from procs triggered by mainhand effects nor from offhand effects. ***Note: Although resetting the swing-timer on extra attack procs seem to be vanilla-like, I feel fairly confident this is not actually going to be the case in Classic because it is one of those things that likely have been fixed since (it does seem like a bug to me) and the behavior will probably not be reverted if it has changed. The only way I see this is still in the game is if the resetting of the mainhand swing timer is part of the actual spell data for extra attack procs. That is, Blizzard probably won't touch it. The implementation that they happen to get with merged spell data and Legion client is likely to be the mechanic we end up with (this is true for many less obvious mechanics).***

# Attack speed effects

Implemented as immediate effects; increased attack speed effects immediately updates the swing timer and the next attack. When lost, the attack speed immediately delays the next swing.  ***This mechanic is up for debate as it does not seem to be vanilla-like. Although the chosen implementation is more precise, it seems the actual mechanic in place during vanilla updated the swing-timer on the next attack.***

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




