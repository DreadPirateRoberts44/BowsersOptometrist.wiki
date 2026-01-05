Program reaches A rank, and seems to run perfectly.
The timer after A rank is extremely tight.
Ways to improve:
* optimize the sleep when dragging. Seemingly needed to register the drag, but is a bottleneck
* don't screenshot broque every loop, only when needed. 
* potentially all these programs are getting slowed by the volume of screenshots taken, so potentially throttle.
* identify more than one bomb per screenshot - this is likely possible, but doubtful how efficient it would be. It would also require a lot of specific alignment handling
* skip bombs that are already aligned with broque. This would require being able to detect covered bombs, which might be more expensive than its worth, and also would cause trickier alignment.
* hard code bob-omb locations, we actually don't need to find them at all
* running from initial, broque isn't detected at the far right. Not sure if that was fixed over time, or it it's what causes the best version to fail