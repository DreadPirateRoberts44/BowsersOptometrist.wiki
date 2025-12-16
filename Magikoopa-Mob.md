* The magikoopas show their magic at slightly different times. This can prevent capturing all magic at the same time without including timing considerations. Each detection takes about .05 seconds
* removing duplicates takes negligible time
* sorting takes negligible time
* dragging is easily the most expensive operation, taking roughly .3 seconds (needs updated)
* pause is currently most optimal at .03. faster pauses are likely slower due to having more screenshots taken. 
* if we sleep once the first magic is detected, for the time it takes all magic to show, that would ensure having all magic with 2 screenshots, saving .2 seconds of screenshots, and theoretically allowing a shorter pause saving drag time