# CART470---Journal
Journal done by Alexandre Godfroy for the CART 470 class surrounding the project in collaboration with AbTeC Gallery, in collaboration with Nadia, Jeremy, Bea and Ryan. Project directory [here](https://github.com/hardtrip-jpg/cart470-abtec/tree/main)
- Week 1 - Introduction to the course, no entry
- [Week 2](#week-2--sept-16-to-sept-23)
- [Week 3](#week-3--sept-23-to-sept-30)
- [Week 4](#week-4--sept-30-to-oct-7th)
- [Week 5-6](#week-5-6--oct-8th-to-oct-21st)
- [Week 7](#week-7)
- [Week 8](#week-8)
- [Week 9](#week-9)
- [Week 10](#week-10)
- [Week 11](#week-11)
- [Week 12](#week-12)
- [Week 13](week-13)


## Week 2 : Sept 16 to Sept 23

During the in-class meeting of September 16th, our group explored different approaches and solutions on how to approach the development of a new AbTeC Virtual Gallery. This meeting allowed us to create an [ideation board](https://www.figma.com/board/Kd9f3aCugF4gmAMH3zHQTT/AbTec). Through this ideation board, we established a [few questions](https://github.com/hardtrip-jpg/cart470-abtec/blob/main/abtec-vault/research/First%20Meeting%20Questions.md), which we sent to the AbTeC Gallery Coordinator Thursday September 17th. 

In the afternoon of Wednesday September 16th, Nadia and I also went to the AbTeC lab to speak with Skawennati and her team to coordinate our first meeting and also inquire about getting a "guided" tour of the existing Second Life AbTeC Gallery. We also met briefly with Arijit and Nancy, as well as got their contact information, which lead to us sending them our questions the following day, as mentionned above. 

Overall, our approach is very collaborative, and we hope to find out how much liberty we have with the project during our meeting on Septemebr 23rd. The goal is also to determine a few elements that will help us understand the direction of the projects. Those elements are mainly:
- The platform/game engine to be used
- If this is exclusively VR or cross-platform
- if it is multiplayer
- if the goal is to create a specific exhibit or a base for future exhibits to be built off of.

There is also a few concerns that we have about how to approach the project in an anti-colonialism context, as most of the team is composed from caucsian people, with at most external experience of indigenous communities. We want to make sure we are fully aware of all elements, to make sure we aren't overstepping on anything. 

After we determine these elements, we will be able to start moving forward and come up with a mock-up and plan of what exactly we want to build, and focus a bit more on how the tasks will be distributed. 

[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)

## Week 3 : Sept 23 to Sept 30

During class, we had a meeting with Nancy and Arijit from the AbTeC Gallery. After voicing our concerns about the choice of a platform, we established that we would be making small test builds in each possible engine (Unreal, Unity and Godot), to compare the pros and cons of each workflow. Each engine had its own interesting aspect, so we wanted to have a better idea at how they balance against each other.

### Meeting Goals
We determined that we would be meeting approximately every 3 week, meaning that we would have three more meetings during the session, with some goals for each.
###3 First meeting goal
- Present the different prototypes
  - VR (engine TBD)
  - Unreal PC build
  - Unity PC build
  - Unity web build
  - Godot PC build
  - Godot web build
- Determine the engine & platform to be used for the project
- Clarify Goals for second meeting

*The scope of the build is currently to import the gallery building and the tree, adjust the lighting and place a static camera. In the case of the VR, the camera will need to be able to turn around, but the player will be static. We will implement a movement system if time allows, but we will probably only implement it in 1-2 platforms at most, depending on our favorites before the meeting.*
#### Second meeting goal
- Movement system implemented
- Determining artwork import workflow
- Test of different interaction mechanics
- Test of different text pop-up/interaction systems
#### Third and final meeting goal
- Final project (ish)
- Small changes if necessary
- Discussion of where the project may go outside of the scope of the CART470 class

### Work Distribution
In terms of the work load, we have decided of the following roles for now:
- **Communications**
  - Alex (me), Nadia if I'm unavailable
- **Unreal Engine**
  - Main: Nadia
  - Helper: Bea, Alex
- **Unity**
  - Main: Alex, Ryan
- **Godot**
  - Main: Jeremy, Bea

These roles will definitely change as we reorganize after choosing the engine in which we will be doing the final prototype. 

### Other Precisions
The main repository and its forks have been confirmed to being private on Github, to preserve copyrights and limit distribution of the 3D models provided by AbTeC. 

### Timeline
Here is a timeline of the tasks I have completed this week:
#### Communication
- **Sept 23**:
  - Email to Nancy and Arijit concerning getting the 3D models
  - establishing a meeting date for the first check-in meeting
  - discussing copyright issues of a public GitHub repository
- **Sept 24**:
  - Email to Nancy about a solution of using a private repository, and giving access individually
- **Sept 24**:
  - Email to Sabine concerning using a private repository for the main files, offering to directly add her to the GitHub to make sure no copyrighted material is made public
- **Sept 29**:
  - Back and forth & calendar invite for the client meeting of Thursday Oct. 8th at 10 AM

#### Unity project
- **Sept 24**: Creation of the Unity fork from the main repository

[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)

## Week 4 : Sept 30 to Oct 7th

### Weekly Meeting Recap
During the class, we had a brief meeting with Sabine, in which we discussed where we were so far, and what direction the project was taking. We established the following:
- We were completing, as agreed with AbTeC, 6 prototypes within 3 engines, each engine having a .exe build and a web or VR build depending on the platform
- We explored the main aspect we are worrying about for the project, accessibility
- We have a communications manager
- We have established contact with external resources (Marc-André Hamelin from Elektra Virtual Museum0

Due to having a meeting with the AbTeC staff Thursday October 8th, we decided that we would not be meeting with Mac or Sabine on Oct. 7th, as we agreed that having input the day before the client meeting might not be benefitial as it will make us want to change things with less than 24h before the client meeting. Sabine also offered to meet thursday or friday after the client meeting, with the totality or part of the team, as needed. 

### Uh Oh! Schedule Change

We were notified October 5th that the meeting with Arijit, Nancy and Skawennati from the AbTeC Gallery would have to be moved from Oct 8th to Oct 13th, due to an unavailability from Skawennati.

### Work done this week

I had quite a bit of trouble setting up the Unity project in the GitHub fork. I had issues with the .gitignore that would not cover enough files and not load properly when pulled, and the project files just being too big to push to the branch. I tried a few times, deleting the project and redoing it, but the issue is that the project would take 5-10 minutes to delete from the GitHub changes in the GitHub Desktop window. Ryan ended up creating the project instead, but I was still having issues pulling the project into my laptop due to the previous attempts at creating a project.

After deleting all prior files and clearing the folder, there was still some issues with pulling the data in, with github giving the following error message:
```
error: cannot stat 'Abtec_UnityProject/Library/PackageCache/com.unity.render-pipelines.high-definition@390b04b9db7c/Samples~/VolumetricSamples/Fog Volume Shadergraph/Procedural Noises/Tiling Gradient Noise 3D.shadersubgraph.meta': Filename too long
Updating 9cec6a20..2cd4ce7d
```

### Timeline

#### Unity Project
- **Oct 1**:
  - deletion and recreation of the Unity fork to make sure that it was private, following the agreement on creating private repositories.
  - 2 attempts of creating the Unity Project and failing to push to the GitHub
- **Oct 3**:
  - Attempt to pull the Unity project created by Ryan, which took quite a bit of time due to the size of the project (and my internet being incredibly slow)
  - Blockage to pull the project once data was downloaded due to previous attempt not being fully removed from the local disk
- **Oct 4**:
  - Deletion of previous attempt on local disk
 
#### Communications
- **Oct 5**:
  - Notified by AbTeC team that the meeting would be pushed to October 13th due to unavailability from Skawennati
  - Asked for some specifications on some issues we were having on the models. Questions include
    - Overlapping verticies, can we edit them?
    - Lack of texture, can we/should we create some?
    - The flowers for the tree are nowhere to be found
    - Can we use free online assets for extra stuff or do we have to model them?

[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)

## Week 5-6 : Oct 8th to Oct 21st

### Weekly meeting recap
During the class, we had a brief meeting with Sabine, in which we discussed where we were so far, and what direction the project was taking. We established the following:
- The Godot prototypes were almost done
- Blender files were in the process of being updated
- Unity had barely anything done due to the extensive technical issues. Most of the time spent on the Unity side was attempting to resolve technical issues as well as restarting the project over and over
- The Unreal Engine project was still barely started due to the work on Blender.

### Work done this week

We realized that the problem of the Unity project was most probably the High Resolution Pipeline, which is a nightmare to share on Github. To attempt to resolve this, I completely wiped the Unity Github fork, revisited the .gitignore to adjust elements, and created a new Unity project with the regular pipeline, hoping that our issues would be magically resolved. Unfortunately, that was not the case. Even though the upload of the project was this time much smoother, there was still issues on Ryan's side, where he could not pull or push properly. Because Ryan had more time and was a bit more comfortable doing the base Unity, he ended up working on the Unity demo alone. 

### AbTeC meeting (Oct 15th)

During the meeting with Skawennati and the AbTeC team, we were able to showcase all the different prototypes and give the pros and cons of each pipeline. After quite a bit of discussion about what was possible in each platform, we decided to move forward with both the Unreal Engine project as a VR installation and the Godot projet as a web based project. 

#### Unreal Engine VR

The Unreal Engine VR installation would be made according to the following requirements:
- Single player, played in the Black Room
- No character avatar, no hands or anything visible.  Player would essentially be a floating camera
- "Best of" things that were exposed so far. We discussed having the celestial tree as well as potentially the "Shooting of the Indian Act".
- This would be a part of the project that would not be worked on much beyond this class. The idea would simply be to have some type of installation available in person at AbTeC.
- Because this is not necessarily to be continuisely worked on, we can use Blueprints even if support will end soon

#### Godot Web

The Godot Web gallery would be the "accessible" option, which would most probably serve as a basis to the successor of Second Life. Godot also allows direct compatibility with Blender, allowing the artists to change the infrastructures, models and textures directly in Blender. If there is interactions to be done, they would have to be created in Godot itself, but the physicallity of the Gallery would only use Godot as a running platform. 

### Timeline

#### Unity Project
- **Oct 13th**:
  - Attempt to restart the project & fix th gitignore, everything was working on my side of things but didn't work for Ryan, so after some back and forth, the model was created locally by Ryan


[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)

## Week 7: October 22nd to October 28th

With midterms and deadlines around the corner

I really didn't do much, so I am not too sure what to write this week. I was busy with midterms and other assignments. 

## Week 8: October 29th to November 4th

### Work done this week

After Nadia restarted the UE project for some cleanup, as well as just adapting the project to work on a VR platform. We decided that I would leave the more visual part for Nadia, as she has more expertise than me in that area. Instead, I decided to focus more on the technical side as well as interactions. For the moment, I am planning to start on the following tasks:
- Pause menu (settings & quit)
- Settings menu
- "interactable" popup when getting close to an artwork
- text popup when interacting with an artwork. Ideally, this textbox should follow you around until you close it.

### First step: how to do a widget

Because I have absolutely no idea how to do any UI in unreal engine, I started by finding some tutorials. Since [the first I saw was a menu tutorial](https://www.youtube.com/watch?v=kabM7GHBaiA), I figured I would start by that to learn how the widgets work via building the menu, and then find how to apply it to the text boxes. I kept the visual design of the menu very simple, as I figured I should not waste any time on making polished assets for a menu that doesn't specifically need a visual identity of its own. I struggled a bit due to my unfamiliarity with unreal engine, and my lack of some basic knowledge in some of the systems used by this engine. Fortunately, I did pick things up quite fast, but did spend a bit more time than I wished on getting this to work. 

### Second step: How to point (interact)

[In another tutorial](https://www.youtube.com/watch?v=kM27HYbpvc0), we learn how to make a "laser" pointer to allow the player to visualize where they are currently pointing. This allows the player to know where their cursor is and makes interacting with the menu much easier. For now, the menu is static when it appears. I have yet to decide if the menu should follow the "camera" and stay in front of the players face, or simply stand in space. 

### Third step: popping up an "interact" 

I found [this tutorial](https://youtu.be/kB1_qxNUi9Q?si=jVfv2G1p2XOlzeS0) that allows for an interact to pop up when within range of the object. I haven't gotten to implementing this in yet. As mentionned previously, the previous steps took more time than planned, and I couldn't quite get to it. This is something that Nadia had implemented in the previous iteration of the gallery (which, unfortunately, the files seem to have been lost). I need to establish with her if it is prefferable if she implements that part of the interaction, since she's done it before. It will all depend on how far she gets within the next week with the visual design of the gallery. 

### Plan for next week

- Implement interact popup
- implement text popup with text corresponding to each artwork
- look into how to implement the "shooting the indian act" interaction mentionned in the meetings with AbTeC and Skawennati.

[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)

## Week 9: November 5th to November 11th
[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)
## Week 10: November 12th to November 18th
[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)
## Week 11: November 19th to November 25th
[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)
## Week 12: November 26th to December 2nd
[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)
## Week 13: December 3rd to December 9th (and some extra work the following week)
[Back to Top](https://github.com/Tigrr18/CART470---Journal/blob/main/README.md#cart470---journal)
