The `MarqueeTitle.pause()` method pauses the marquee animation and keeps it where it was when called.

# Usage
The method can be used in many ways. See the following for example usages:

## Pause when game pauses
[This example app](http://cameronsamuels.com/marqueetitle/examples/click-counter) allows the marquee to stop animation when the game is paused. View the [source](https://github.com/CameronSamuels/marqueetitle/tree/master/examples/click-counter) containing the following code:

``` javascript
game.pause = function() {
   game.on = false; //pause the game
   MarqueeTitle.pause(); //pause the marquee animation
}
```

# Declaration
The method is declared in [marquee.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.js) as the following:

``` javascript
MarqueeTitle.pause = function() { clearInterval(MarqueeTitle.interval) }
```

It is not defined in [marquee.slim.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.slim.js).

# Parameters
There are no parameters for this method.

# About
This method was added in release 2.0.
