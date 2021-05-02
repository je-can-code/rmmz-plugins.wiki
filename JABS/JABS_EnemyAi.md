> If you are looking for Ally AI, that was released as a separate plugin outside of the core JABS engine. You can find that [here](./JABS_AllyAi) instead.

# What AI?
Enemies out of the box don't really do anything. They sit there, and idle about waiting to engage. Or maybe they don't, who knows! Oh wait, you do! Battlers on the map can be given an array of traits that allow them to strategize and decide how they should try to defeat you, the player (or whomever else is not on their team). All you need to do is configure what their AI traits are, and voila, smart-ish enemies!

# Configuring a battler's AI traits.
By default, as I mentioned above, enemies do not have AI. If you come close, they will engage, sit there, pick a random skill out of their hat, and execute it. That's it. However, with the below-listed AI traits, you can make them do a bit more. It is as simple as adding a single note tag to an event battler on the map and JABS will take care of the rest.
```html
<ai: aiCode>
aiCode = either 1 or 0, 1 if you want to enable the trait, 0 if you don't.
```
However, off the cuff I'm sure you don't know how many traits there are, or which one is which, so let's talk about that:
```html
<aiCode: 11010000>
```
Knowing that each (bit) `1` or `0` represents a different trait (briefly discussed in the note tag glossary), we can know that `1` means that trait is enabled, while `0` means that trait is disabled. As far as which is which, and what does each do, keep on reading to learn more:
- first bit represents `basic`.
- second bit represents `smart`.
- third bit represents `executor`.
- fourth bit represents `defensive`.
- fifth bit represents `reckless`.
- sixth bit represents `healer`.
- seventh bit represents `follower`.
- eighth bit represents `leader`.

---

## Basic trait (`1`0000000, 1st bit)
The `basic` trait grants the most basic of functionality in battle.
It is strongly recommended to add this trait to all enemies.

An enemy with this trait will:

- **Phase 0 - Idling**
Will not move around while idling.

- **Phase 1 - Preparing**
Will stand there while it is preparing for phase 2.

- **Phase 2 - Executing**
Will approach as much as necessary to execute the decided action.

- **Phase 3 - Cooldown**
Will take a single step back and stand there while cooling down. 
May move away if you get too close.

- Other notes:
  - Does not pursue; `basic` enemies are easy to escape from.
  - Does turn to face its target (for parrying).
  - 50% chance of just basic attacking instead of using one of its skills.

---
## Smart trait (0`1`000000, 2nd bit)
The `smart` trait grants what I'd consider core functionality for a battler's AI.
It is not required, but enemies AI feels clumsy without this.

An enemy with this trait will:

- **Phase 0 - Idling**
> Will move around while idling.

- **Phase 1 - Preparing**
> Will maintain a "safe" distance from it's target while it is preparing for phase 2.

- **Phase 2 - Executing**
> Will approach as much as necessary to execute the decided action.

- **Phase 3 - Cooldown**
> Will take a single step back and stand there while cooling down. 
> May move away if you get too close.

- Other notes:
  - Will actively pursue and try to keep it's target in range while engaged.
  - Will decide skills intelligently and filter out ineffective skills from it's list.
---
## Executor trait (00`1`00000, 3rd bit)
The `executor` trait largely applies to an enemies' skill decision. This exclusively picks the skill that is the most elementally effective from what it has available.

An enemy with this trait will:

- **Phase 0 - Idling**
> Does not affect this phase.

- **Phase 1 - Preparing**
> Does not affect this phase.

- **Phase 2 - Executing**
> Will always pick the most elementally effective skill from it's available skills versus it's target.

- **Phase 3 - Cooldown**
> Does not affect this phase.
---
## Defensive trait (000`1`0000, 4th bit)
This trait is not implemented. It will be removed after the AI refactor.

---
## Reckless trait (0000`1`000, 5th bit)
The `reckless` trait largely applies to an enemies' skill decision. This will force this battler to always execute skills and never use it's basic attack. If no skill is available or the battler runs out of resources to use skills, it'll do nothing instead.

An enemy with this trait will:

- **Phase 0 - Idling**
> Does not affect this phase.

- **Phase 1 - Preparing**
> Does not affect this phase.

- **Phase 2 - Executing**
> Will always decide to use one of it's skills.

- **Phase 3 - Cooldown**
> Will take a single step back and stand there while cooling down. 
> May move away if you get too close.

- Other notes:
  - If combined with other traits that modify the available skills, such as the `smart` trait that  only uses elementally effective skills, can result in the "available skills" to be reduced to nothing if there are no skills that are also elementally effective against the target, meaning this battler will not do anything at all.
---
## Healer trait (00000`1`00, 6th bit)
The `healer` trait largely applies to an enemies' skill decision. This will turn this enemy effectively into a healbot, always attempting to keep it's allies healthy. The `healer` trait **cannot** be combined with `smart` or `executor`, as they are considered opposites. Healers will only perform skills that are identified as "recovery", meaning they target one or all allies, AND restore HP, AND do NOT target the dead (enemies cannot revive other dead enemies).

An enemy with this trait will:

- **Phase 0 - Idling**
> Does not affect this phase.

- **Phase 1 - Preparing**
> Does not affect this phase.

- **Phase 2 - Executing**
> Will only use support skills to heal their allies.

- **Phase 3 - Cooldown**
> Does not affect this phase.

- Other notes:
  - Healer battlers are best in groups since they are _unable to perform non-support skills_.
  - If the `healer` trait is applied to an enemy with `smart` or `executor`, the `healer` trait will be ignored.
---
## Follower trait (000000`1`0, 7th bit)
The `follower` trait is designed to work in tandem with another battler nearby possessing the `leader` trait. When an enemy has the `follower` trait, by themselves it will force them to only ever use their "basic attack" skill. If there is another battler nearby with the `leader` trait on it, then the `follower` comes to life under control of the `leader` and will obey his commands instead, which will potentially enable it to use it's non-basic-attack skill(s).

An enemy with this trait will:

- **Phase 0 - Idling**
> Does not affect this phase.

- **Phase 1 - Preparing**
> Does not affect this phase without a leader. With a leader, the follower will match it's leader's attack timing regardless of how long they take.

- **Phase 2 - Executing**
> With no leader, this will only basic attack. With a leader, it will do whatever the leader decides.

- **Phase 3 - Cooldown**
> Does not affect this phase.

- Other notes:
  - Follower battlers are designed to be controlled by leaders, and are otherwise "useless" without them. This allows the creation of complex dynamics between enemy battlers and force the player to make decisions about who to prioritize first.
  - A `follower` can only be controlled by one `leader` at a time.
---
## Leader trait
The `leader` trait allows a battler to (in addition to it's other traits and skills etc) take control of all `follower` battlers in it's sight range that are not already controlled by another `leader`. When a `leader` controls a `follower`, it will use it's own AI to decide actions for it's followers in addition to itself. This can give the illusion that a battler is harmless until a leader is present, which would unlock potentially deadly skills that a follower has but can't use without a `leader` present. It is intended that `leader` battlers would most commonly have other AI traits as well so that the decisions it makes aren't just random (such as `smart`/`executor` or `healer`).

An enemy with this trait will:

- **Phase X Any**
> Being a leader does not affect any phase, and is intended to be complimented by other AI traits.

- Other notes:
  - A `leader` battler can control any number of `follower` battlers that aren't already controlled by other `leader` battlers.
  - All `follower` battlers when under control of a `leader` will wait on phase 2 for it's `leader` to pick a skill for them.
---