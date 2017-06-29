The `mqt.start` method is the only method in [marquee.slim.js](). It starts the animation.
# Usage
Call `mqt.start()` to start the marquee animation with `document.title` as the title and `"  "` as the sperator.
# Declaration
In [marquee.slim.js](), it is declared as the following,
``` javascript
start : function(a, b) {
  mqt.d = ((a || document.title) + (b||"  ")).split('');
  setInterval(function(){mqt.d.push(mqt.d[0]),mqt.d.shift();document.title=mqt.d.join("")},250)
}
```