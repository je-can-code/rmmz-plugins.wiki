## Why?
In order to utilize the functionality of `HRG`/`MRG`/`TRG` on the map (and also just state functionality in general), I ended up coding the three `RG` parameters to affect battlers in real time. Additionally, though it is identified as "RG %", the actual `*RG` parameters no longer act as percentages. Instead, the number you see there is the `*p5`.

---

## What is hp5/mp5/tp5?
To keep with functionality that is found in other games, I converted all regenerations into an "`*` per 5 seconds" functionality.

For example:
- "hp5" ="amount of `hp` recovered total every 5 seconds".
- "mp5" ="amount of `mp` recovered total every 5 seconds".
- "tp5" ="amount of `tp` recovered total every 5 seconds".

---

## How does it work?
Now that you know the what and why, how is next. Let us say that our character, Gilbert, has 100 `hp5`. That tells you, the player, that he will recover a total of 100 hp every 5 seconds... but it isn't like it just ticks once per 5 seconds, this is a realtime battle system after all! So instead of recovering 100 at once, the code divides it into 5 segments, to determine how much should be recovered every 1 second. In the case of 100 `hp5`, that'd be 20 every second. In my personal (and biased) opinion, one tick per second _still isn't enough_. As a result, I coded it so that it'll divide that by 4, and tick 4 times per second recovering a total of 5 per tick, 4 times per second.

In short, if a battler has 100 hp5, then you should expect to see hp increase in increments of 5 (divide `*rg` by 20).

---

## What about when there is a `*Perc` tag in a state?
Just like `*Flat` states, `*Perc` states will tick at the exact same rate, but instead of being a flat number, the code will calculate what 1/20th of the value is for each tick, and multiply your max `H/M/T P` parameter by that much and add it to each tick. For example, if Gilbert is afflicted with a poison state that has `<hpPerc: -10%>`, and has 1000 MHP, then it will calculate 1/20th of the -10 (0.5), multiply his max HP by that amount (5), and that will be added to whatever his regen is otherwise (if he has none, then it'll inflict 5 damage per tick for the 20 ticks per 5 seconds as usual). 

If Gilbert has another state which is granting him `<hpFlat: 50>`, then the 1/20th of 50 will be added to the negative amount from the poison (-5 from poison, +2.5 from regen, total of -2.5) dealing 2.5 damage per tick instead of the full 5 per tick. If the regen was actually higher than the poison (or vice versa), then Gilbert could potentially still regenerate hp despite being poisoned (rather than handling them separately and healing + hurting simultaneously).

---

## Does TP have the same functionality?
Absolutely it does! Exactly the same, however, (out-of-the-box) max TP doesn't increase as the actors level up (and enemies don't even have/use TP). Effectively, this means `<tpFlat: 10>` and `<tpPerc: 10%>` do the same thing.

In theory, if you utilized a plugin that increased your max TP, then `<tpPerc: 10%>` should recover additional TP. _(untested)_