The `mqt.start()` method starts the marquee animation. It's the only method in [marquee.slim.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.slim.js), and only in it.
# Usage
Call `mqt.start()` to start the marquee animation with `document.title` as the title and `"  "` as the separator.
# Parameters
There are 2 parameters for this method.

|Name|Description
|---|---
|title (`a`)|A string for the title. Default is `document.title`
|separator (`b`)|A string to go in between the end and beginning. Default is `"  "`

# Declaration
The method is declared in [marquee.slim.js](https://github.com/CameronSamuels/marqueetitle/blob/master/bin/marquee.slim.js) as the following:
``` javascript
start : function(a, b) {
  mqt.d = ((a || document.title) + (b||"  ")).split('');
  setInterval(function(){mqt.d.push(mqt.d[0]),mqt.d.shift();document.title=mqt.d.join("")},250)
}
```
# About
This method was added in release 2.0 along with [marquee.slim.js](https://github.com/CameronSamuels/marqueetitle/wiki/marquee.slim.js).