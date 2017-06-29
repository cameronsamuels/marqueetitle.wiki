The `MarqueeTitle.resume()` method resumes the marquee animation where it was when paused.

# Usage
The method can be used in many ways. See the following for example usages:

## Pause when game pauses
[This example app](http://cameronsamuels.com/marqueetitle/examples/click-counter) allows the marquee to resume animation when the game is unpaused. View the [source](https://github.com/CameronSamuels/marqueetitle/tree/master/examples/click-counter) containing the following code:

``` javascript
game.resume = function() {
  game.on = true; //resume the game
  MarqueeTitle.resume(); //resume the marquee animation
}
```

# Parameters
There are no parameters for this method.

# Declaration
The method is declared in [marquee.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.js) as the following:

``` javascript
MarqueeTitle.resume = function() { MarqueeTitle.interval = setInterval(MarqueeTitle.cycle, MarqueeTitle.speed) }
```

It is not defined in [marquee.slim.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.slim.js).

# About
This method was added in release 2.0.