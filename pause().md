`MarqueeTitle.pause()` method pauses the marquee animation and keeps it where left off.

# Usage
The method can be used in many ways.

## Pause when game is paused
This example application allows the marquee to stop animation when the game is paused.

``` javascript
var game = { on:true.time:10 }; //initial variables
game.pause = function(){
   game.on = false; //pause the game
   MarqueeTitle.pause(); //pause the marquee animation
},
game.resume = function() {
  game.on = true; //resume the game
  MarqueeTitle.resume(); //resume the marquee animation
},
game.over = function() {
  alert('Game over: you earned ' + game.score + 'points!'); //notifiy for the game to be over
  game.on = false; //pause the game
},
game.refresh = function() {
  if (game.on == false) return; //stop execution if paused
  game.time--; //subtract 1 from time left
  if (game.time == 0) game.over(); //call game over if ran out of time
}
game.click = function() {
  if (game.on == false) return; //stop execution if paused
  game.score++; //add 1 to score
},
game.interval = setInterval(game.refresh, 1000); //set repeating to every 1 second to call game.refresh()
document.querySelector('button').addEventListener('click', game.click); //add click listeners to earn points
```
