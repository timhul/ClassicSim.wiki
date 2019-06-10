# Explanation

This page aims to specify the outstanding questions and/or investigations that have either been presumed to work a certain way or simply ignored. Most (all?) require the Classic beta/release for answers, and in several (most?) cases also exhaustive proof.

**Listing all questions is a work in progress.**

# Proc effects

* Proc rates, proc rates, proc rates. If the proc rate isn't listed in the tooltip then its proc rate is in question.
* Are there any recursive proc effects in 1.13? If so, which?
* Does the proc check exclude already triggered proc effects when evaluating successful extra attack procs, etc?
* For effects that trigger two extra attacks (Windfury Weapon, Ironfoe): do each of the two attacks have separate proc checks that can trigger every single proc (except presumably themselves), or are they included in the same proc check and thus can only trigger the same set of procs once overall?
* Are there inner cooldowns on certain item procs, and procs themselves? Or are they "guarded" from recursive procs as described with unique-only proc checks that people have interpreted as "having a short inner cooldown"?

# Spell resist

* How does the target spell resist table actually work? Currently a table constructing a piecewise linear function is used.

# Spells

* How is Seal of Righteousness damage calculated?

# Target

* What are typical boss armor and resistance values? 3000 to 3750? 0 holy resistance rest 70-150?

