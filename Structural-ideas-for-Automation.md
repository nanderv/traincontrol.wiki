# Detection Spots / Stopping positions
Throughout the railway layout, there are spots where the presence of a train can be detected. 

If a train is stopped *soon after*, the train can be assumed to be stopped "fairly near" this position. 
## Means of detection

### NFC
..

### Hall Effect
Hall effect sensors are affected by the magnetic field they are in.

### Dead Reckoning
Dead reckoning is the idea that if a train was at position X, and moved with speed Y for time Z, that we can estimate where it should now be. It is not very reliable, but is included here for completeness. It can be useful to give a visual indication of a likely truth, and also to verify whether we expect detections to have happened. Indeed, if a train takes a lot longer than expected, it may be a reason to stop automatic operations..

### Human intervention
In some limited situations, the railway may not have precise enough position data available to be certain enough to execute specific tasks. For instance, a train may be required to be very precisely positioned before turning a turntable. Also, human intervention may be used to speed up clearing track sections, allowing the next train to use a piece of track sooner.


# Authorizations
An authorization is given to a train when it is allowed to move from one point to another point. For automation, the end of an authorization is required to be detectable in some way.

While a train is on-the-move, it is easiest to think of the train as being present on the entire line for which it is authorized to move. 
Based on mid-point data (ie. intermediate sensors), parts of the route could be cleared before the train has done its full route, as in theory could human intervention.
# Clearing of authorizations


# Ensuring correct positioning of trains
..
