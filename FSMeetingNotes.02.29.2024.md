## General

# Trello 

## Angle/Video
Nathan: Getting pipeline to work for jpegs (Expecting nontrivial)
Put the colab in Git.
Look at Meshes to define number of points

## Optics
No updates

## Outreach ish stuff
FishSense CA Cares added. 
Chat with Jack at Brice's Lab. TODO
Triton Innovation: No updates yet, delayed partially
Sending Zoo stuff today

## Labeling Stuff
Update the document about everything going on

## Create image for TX2

## Fish Sense Mind Map
Each color is a category of components. 
Purple: Rust PIpeline
Orange: iOS App
Blue: Webservices
Turquoise: FS Pro (Won't be expanded currently)
Yellow: Optics
Red: Olympus TGx stuff
Green: Go-Pro Stuff

Rust is used by iOS, Webservices, Olympus. Not all of them need all of it though. The iOS App will need to generate depth maps. Camera with a laser $\to$ length is purple, dependent on Laser, and Fish Angle. Field vs Lab calibration isn't separated properly.

Take fish images (iOS/FS Lite/FS Pro) upload to webservices, load them into s3, put them in the server, server processes and spits out lengths. Will eventually need to render optics stuff (Blender).

### What is Fishsense? (Figure this out later)

## CSE 145 App
- Chris's opinions: Focus on iPhone Pro. Worry about uploading to server later. MVP Scope is taking a picture, display on the phone screen what the length is. Server stuff happens later.

- Infrastructure to decide uploading, s3, etc. will be a later problem. What is the DB, how is it supported, etc. 

- For the on phone database, stick to SQLite probably (Probably whatever is least painful in Apple-land) or maybe just the file system. (Maybe you want the last 10 measurements in app though). Also you need a way to export it off the phone anyways, and so you need to deal with uploads. Assume you're going to just augment ppl writing in lengths. Only keep it in app so you dont lose data if you close it early. Keeping it in memory might be enough.

- Specify more about the in air calibration, etc. so make it general enough for 145 People to be able to know what everything is.

- Figure out what is top priority, and figure out what should be dropped when you need it, should not be decided later. Expand scope and keep it achievable it, don't overpromise underdeliver, underpromise, overdeliver instead. That makes your customer happier. 

- Windows vs Mac for Swift Dev. Has to be done on a Mac and there isn't really a workaround, so you need to figure out how to find a Mac right now. Goal: Talk to Ryan and get Mac funding or maybe ITS might have Macbook loans.
 
- There are Mac Rental services for like ~90 days (they're per month.) E4E also needs to deal with auth probs.

- XCode = only IDE possible. Download it and figure out how to use it. Can learn some swift onto windows but you can't do any of the 'Apple Storyboarding' stuff on windows. Swift might work better under WSL

- Drop ARKit probably, unless it's no extra effort. Might be LiDAR is included in ARKit, but focus entirely on LiDAR at first unless it's trivial.

- Pulling Rust into the app is feasible, but going to be a bit of a mess. You should be able to deploy at least a hello world on someone's phone. Do this *before* 145

- Make sure Fishial on the phone might not work bc it might be restricted on GPU, TPU (Tensor Processing Unit) might not be accessible, figure this out for 145.
	- Would need to use Onyx to convert Fishial (PyTorch) to be workable with Swift

- Risk Matrix (What's most unknown should be determined. What are the problems that you might run into that might kill the entire project. e.g. if Rust doesn't work on iOS then you can't have the app at all. You can do UI on iOS so no risk (you can learn it). Impossibilities in these projects will kill the project entirely).

- Ignore XCode at the very beginning, Kyle T./Harish need to do Fishial from Rust and Rust into Swift stuff in the first few weeks. That should be mitigated at the very beginning. The next riskiest thing is whether LiDAR can actually measure Ginny properly. Figure out the other risks as you go through the project.

- Deliverables need to be exact dates. Deadlines, not 'lets do this over this weeks'. Entirely independent of 145 Schedule. Don't worry about Gamification because it's impossible without DB Backend.

- Ask Brice about accuracy of the app tomorrow. TODO.

- Kyle T./Harish: Take a first stab at the grant for the app, and then Lyall/Ryan can look at it later. 

- TODO: Figure out if Aaron is going to join because they need Rust expertise. 

- TODO: Get the updated draft of the proposal on Monday.