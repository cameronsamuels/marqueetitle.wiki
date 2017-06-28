`MarqueeTitle.pause()` method pauses the marquee animation and keeps it where left off.

# Usage
The method can be used in many ways.

## Pause when game is paused
[This example app](http://cameronsamuels.com/marqueetitle/examples/click-counter) allows the marquee to stop animation when the game is paused. View the [JS file](http://cameronsamuels.com/marqueetitle/examples/click-counter/script.js) containing the following code:

``` javascript
game.pause = function() {
   game.on = false; //pause the game
   MarqueeTitle.pause(); //pause the marquee animation
}
```
