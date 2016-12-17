## Why does the tool not support imprinted creatures?

The math of imprinting is not very hard. The problem is, the game doesn't upgrade all stats each time a cuddle (or other imprinting-action) is given (e.g. only HP is affected after one cuddle, instead of all stats except stamina). I guess that's a bug, as after some time or a server-restart it seems to be correct.

That alone makes it already hard to get the correct numbers, but the fact that the game uses a precision of two decimals internally and only shows rounded integers for the current imprinting-process, multiplies the possible level-combinations by 100. E.g. a displayed number of 60% imprinting quality could refer to a real imprinting quality of 59.50 % to 60.49 %, i.e. 100 possibilities. It would make an extraction impractical, as the user had to choose the correct combination from a list of some hundred possibilities, without knowing which one is the correct one.

Maybe there's a way to simplify that, and if I can think of that, I'll implement it.

For now, a way to add imprinted creatures to the library is by testing the levels by hand, i.e. go in the Tester-tab and try increasing the levels, TE and imprinting-quality until the numbers match with the creature ingame. That may be cumbersome, but so far it's the only way the tool can handle this.