# Flight Logic

Flight logic system can be thought of as scripts doing dedicated actions. Allowing the missile to [programmatically](https://www.merriam-webster.com/dictionary/programmatic) be setup for different flight missions. Without the need to manually define each check or action per flight type. 

| Logic Name | ID | Usage |
| - | - | - |
| Dead | icbmclassic:dead | No movement, just let gravity take overl |
| Direct | icbmclassic:direct | Simple forward movement until fuel has run out |
| Engine Warmup | icbmclassic:engine.warmup | Timer with animation to simulate engine starting |
| Follow Target | | |
| Arc | | Ballistic Flight logic |
| Move Facing | | Fixed distance movement on an axis, allows relative and exact distance checks |
| Move for ticks | | Fixed time movement on an axis |


## History

* In older versions flight logic was hardcode as an enum. Featuring ballistic, cruise, dummy, and rpg.
* Flight logic was introduced in version 4 rewrite to abstract how missile function. Reducing the need to manually check a type and hardcode logic. Which prevented easy changes and additions to the mod.
* 5/15/2023 - Ballistic flight logic was broken out to Engine Warmup, Move Facing, and Arc logic. Allowing for even easier customization of flight missions. Legacy version is still included to protect save state.