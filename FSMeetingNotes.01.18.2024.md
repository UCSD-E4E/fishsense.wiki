# Updates
Paper has not yet been rejected! One of two rounds though, so possibly future rejections, but you can get either rejected or revisions requested. Copies of the paper will be sent out to authors when final feedback is recieved.

Confirmation of author list: TBD Later, but conversation to have.

Triton Innovation Challenge Grant Semifinals: Meeting demo for them tomorrow (01.19) and more meetings (02.28). Assuming we win, some customer discovery work and a pot of money.

Because of that, we are being asked for logos. Fish Sense Logo in Slack is from the KRG Logo (https://github.com/KastnerRG) and now we have a laser dot on the fish from it.

One more grant that wants ~20 additional cameras, which means either (a) field calibration cameras or (b) calibrate 20 additional cameras. Long term probably figure out field calibration. Does not make sense to keep calibrating cameras in the long run. No timeline for this, grant is not due until the end of the month so who knows when we hear back. Few months down the line basically.

**Chris will not be attending the E4E General meetings. Less coordination from Chris, but if you're not going, make sure someone knows what your slides are supposed to be! Don't send somewhere there and make them guess at what you're talking about!**

**Apply to REU if you're interested in working with Fishsense/E4E over the summer!**

CSE Open House Demo at 2:30 to 3:30pm 01.26.24 1st Floor at CSE Building (http://cseopenhouse.ucsd.edu/schedule.php). Kyle T./Harish: Message Nathan H. about getting on the list.

We aren't presenting next week, but think about what should be on your slides! 

Also, please get on Trello if you aren't alreday! We should have a Trello invite on Slack soon. 

# Projects
Additional project: Behind the scenes we're slowing going to start manufacturing the laser mount out of aluminium.

Pool tests will restart soon, Monday Evenings 5-8pm (possible Friday Evening 5-8pm). Main group is going to be for Flat Port Laser work. Towards the end of the quarter, maybe moving towards distortion, but flat port is main for now.

Meeting with Ana and Claire to work towards experiments for future model. Will be new work.

## Optics
Plan: Meeting with optics soon to start planning lasers.

## Scalability on AWS/Python
Initial goal for this quarter is to make the Python code, mount the NAS, and run the python code. The goal is to also do the work for a large scale system and shelve it for the future.

Goal: Send out full scale AWS/Python/Rust architecture. (Chris's time commitments are split between 3 things so might take a bit of time).

## Rust 
No current updates. Generally, blocked on some PRs

## Python
In the meeting with Bryce last week, new potential Head Tail Algorithm. The idea is that you use PCA to find the line of symmetry, then use that to level the fish. Take the contour of the fish and split it by number of pixels. Use PCA on the tail half to find the tail point (same way). On the other half the furthest part from the midpoint works.

The way to figure out what side is the Head vs the Tail is rough, maybe ML. Could consider contours but tail morphology is different amongst species. This is also probably a difficult thing to figure out. The current detection doesn't care about H/T side specifically, just focused on length.

## Labeling Party
Quantifying error with previous data processing efforts is important!

Previously, qualitatively said if it was right or wrong. Now, mark the points on the fish. Figure out a way for REEF to use. Flexible, it's fine to host it on our end (probably the way to go because we don't have to worry about the end user machine/move data around). Just using points rather than bounding boxes. (Assigned to Avik). Should be easy ish to se

## Distortion 
Tabled until Laser is done

## CSE 145
Chris sent Prof. Ryan images from the app. 

Measure app does measure the fish properly with LiDAR. ARCore is fine (Samsung), ARKit (Apple, non pro) got 12 inches (decent measurement). We should start writing the proposal for the 145 Course.

Good way to get credit! Possible TA from Chris.

## Hardware Improvements
Back, not delegated to MAE 148 anymore. Got confirmation from Prof. Ryan that we should be able to get funds for machining but that would probably be from one of the grants we just got. TBA in about 1 month.

## Fish Angle
Enough work for a full quarter (probably multiple people)?

## MAE Thesis
To Do: Look into MAE Professors to get Claire's thesis.

## Video vs Photos
Would be good for pool tests. There might be interest in streaming a video instead of photos. Would result in lower resolution/compression artifacts/etc. Loss of fidelity, how to choose video frames of interest.

Probably of higher interest than flat port optics but doesn't need a huge team. 

Would be constant video stream though. 

## 10. Defogging (Manage relationship with IPM)

## 11. Get in contact with Pacifico Aquaculture (Video > Images)

## Next quarter: Color