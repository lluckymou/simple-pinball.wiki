Traditionally pinball machines are controlled by having a pulling mechanism for the plunger and two buttons for the flippers. However, there are many subtle things, such as tilting and the distancing between the keys that are relatively hard to recreate the feel on a game such as this one. As such, some compromises had to be made in order to make the game to work.

## Controls
- `A, ←` - Controls the left [Flipper](Flipper);
- `D, →` - Controls the right [Flipper](Flipper);
- `Left Control` - Activates [power-ups](Items);
- `Left Shift` - Tilts the machine (that is, any balls on the arena) slightly to the left;
- `Right Shift` - Tilts the machine (that is, any balls on the arena) slightly to the right;
- `Space` - Controls the [Plunger](Plunger), hold the key to accumulate the force to be applied to the ball;
- `Escape` - Pauses the game.

Some users prefer using A for the left flipper and the right arrow key (→) for the right flipper, as it mimics the feeling of a pinball machine better.

## Tilting
Tilting the machine causes the ball to go slightly to the left/right depending on the key pressed. In normal conditions (that is, without items that specifically alters these chances), there is a 1/5 **(20%)** chance of activating the machine's tilt-prevention mechanism, which blocks the flippers from being moved, requiring the user to loose a ball or discard all balls depending on the situation.

*The tilting activation mechanism is found in the Boost() method in [Movement.cs](https://github.com/lluckymou/simple-pinball/blob/main/Assets/Scripts/Main%20Scripts/Movement.cs)*