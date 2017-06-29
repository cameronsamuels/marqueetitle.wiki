[marquee.slim.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.slim.js) is a slim version of MarqueeTitle meant for the simplest usage. Instead of `MarqueeTitle`, it is `mqt` and only contains one function, `mqt.start()`.

# Contents
The source is as followed:

``` javascript
var mqt = {
  start : function(a, b) {
    mqt.d = ((a || document.title) + (b||"  ")).split('');
    setInterval(function(){mqt.d.push(mqt.d[0]),mqt.d.shift();document.title=mqt.d.join("")},250)
  }
}
```

# Usage
For usage of `mqt.start()`, see [mqt.start()](mqt.start()).

# About
This file was added in release 2.0.