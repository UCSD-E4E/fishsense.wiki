## General Updates
- Looking through applicants tomorrow night

## Project Specific Updates

### DM Tool
- Questions: From discussion yesterday, config-serialization is mostly complete. Issue: Storing a hashmap of a struct in toml doesn't make sense. It's a nested Key:Value pair doesn't make sense. You have to rebuild the data structure if you do this. Using JSON would fix it entirely. 
- Python uses pickle, and so it's fine. Note that with serde (Rust library), any decision now isn't set in stone, it's easy to change later. Human readable config, etc. would be fine to make. 
- Maybe add file with config version, which means you can upgrade it and you know what version you started from. That lets you change file types (JSON -> TOML), etc. without worrying about version. Separates version # and config #. 
- Github Actions: Chris says you shouldn't have version numbers from Github Actions. If you make a variable/change on Actions, then you can pull the repo to local and not get that version. Instead, you set the major/minor (semantic versioning) as a file in the repo, and that would be done manually on your repo. Your software would look into the commit history, figure out how many commits its been since the last change to the file, and then if it's n commits, you're on Patch n. Might not be the right way to do it in Rust.
- Currently, Python E4E DM tool uses someone else's tooling for this.
- How to test a workflow other than making a commit to the branch it's supposed to work on? -> Instead, run the workflow on GitHub actions, but with the run button, every change you want to make to the GitHub actions has to be checked in. You *can* manually trigger them, but testing server builds is annoying. Chris suggests writing a build script (MakeFile, etc.) that does everything you want, and the GitHub action just has to run the script. Minimize what you have in GitHub actions because you will always have a build script. Only goal is "build it for mac/linux/windows and stick the binary in the file". Now need to look at the universal binaries from MacOS or think about whether or not Rosetta (MacOS) is fine. Only difference is a performance boost from Rosetta $\rightarrow$ Native build

### Dive Slate
- Going to have it ready by next Wednesday
- Changing shape from H ish shape $\rightarrow$ V shape
- Further we get from planar assumption would break the algorithm

### CSE 145 App
- (1pm meeting 02.09.24)
- Statement of work with Chris, and questions:
- Scope: What should be in the app?
	- Goal: Take a picture of a fish either on a length board or holding it in the air and with this picture, calculate the length and submit it to a leaderboard. That also means that we need account logins, etc. to keep up the leaderboard. And photos/length measurements should be stored on a database.
- For the technologies to incorporate, the goal is to start out with the iOS app and with Swift, and then going onwards as a reach goal, work on Android.
	- Note, if you compile it for Swift, it doesn't compile to Android. Chris recommends plan for Android, yet don't move towards it yet. Don't pick a tech stack that limits you for moving towards Android.
	- Hopefully, Rust tool should be working by then. Eventually, it should be the processing pipeline for Fish. You should be sharing that. The solution needs to be able to call that pipeline. To use the LiDAR on the 15 Pro, you need to do that bit in Swift. Other option is now should you write 1 app that calls to the Swift/Rust as necessary, or do you write 2 apps that are both in native technologies that call the Rust. Native solutions mean the Apple solution is far simpler. This comes at the cost of having to rewrite the code for the Android system. If there's not enough similarity between ARCore/Kit, then this would make sense.
	- Single App: Flutter (Dart), NativeScript (Typescript/Angular), ReactScript, Ionic (Webbrowser-y), MAUI (C#), Avalonia (C#), Xamarin (Old, so don't use it, replaced by MAUI), Uno (C#). 
- Could possibly get funding for this to demo on devices (dependent on meeting tomorrow)
- Things to include in SOW (Statement of Work): Milestones vs Tasks. A milestone is something that is a finished thing that you can hand your customer (aka Chris). e.g. 'research doing xyz' can't be sent to someone, 'document to hand to Chris about research in xyz' can be sent to someone.
- Milestones/Deliverables must be sent. Tasks are just "we have to do xyz".
- Will any processing be server-side? The requirement is that it needs to be usable on a boat on the ocean, and it needs to be syncable with a remote database. Lengths should be stored locally, but then when connection is back, sync with a database and clear from locals.

### Bursts
- Provide length distribution of Ginny moving around underwater and the length estimates there for each burst $\rightarrow$ probability distribution.
- In general the largest length = most accurate. The low framerate video would also be helpful in the Fish Angle Task.

### Video
- Currently Nathan C. is reading through the Fish Sense Lite paper and work here is specifically MP4 based, will overlap with bursts so we're mixing them. 
- Angle tasks and Bursts will be mixed as a group

### IPN
- Send them preprocessed PNGs and verify that we send them the same things as before from the shared drive 

### Companies
- Japanese company reached out and want to put cameras on UUVs and we're bidding on the next generation Critter Cam with NatGeo. Because we're doing that, reach back out to DWE, and goal is to get one of their DWE Cameras. Going to be helpful for reaching out to Pacifico Aquaculture to meet them over the summer.

### Optics presentation next week

## Paper Stuff
- Update to add chi-squared tests
- Once your object is near distanced, your laser is not circular, and we don't really have a way to work at it. But should be fine?
- Underwater lighting conditions - can get a light off the shelf so it shouldn't matter
- Novelty addressed by flatport distortion
- Need to squash the idea that time of flight sensors work, and we've tried it, but it doesn't work at all. Because of optics we know it won't work.
- Measurement error decreases with increasing distance, and this 