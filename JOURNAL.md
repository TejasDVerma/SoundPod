---
title: "SoundPod"
github: "https://github.com/TejasDVerma/SoundPod.git"
description: "A beginner electronics project to build a portable micro SD based Bluetooth music player"
created_at: "2026-12-28"
total_time: "1h"
---

## December 28, 2026: Defining SoundPod's audio requirements 
Today after feeling the need of having a proper music player and finding the fabricate event by hack club, I set out to work. Everything started after I was on my regular walks around the town, with airpods in my ears and music playing, and then it happened! this had been happening to me more frequently then ever (cause I've been listening to a lot more music lately), ADS! my peaceful walk is always attacked by these sudden advertisements. Now I'm sick of them and want them gone. I thought of biting the bullet and getting Spotify premium or other streaming services, first of all, why waste the money? Second, my parents wouldn't even allow it (perks of belonging to an Indian family), third even if they allowed it I would ask them to buy smarter purchases rather than a temporary pass on ads, cause we live in the age of piracy (which is kinda right too as companies only sell products with temporary value and do we even properly own anything digitally nowadays?).
  Then why not just download mp3s and WAVs to your phone and call it a day? Cause it would fill up my storage of my phone ( my playlists are quite diverse) and i would rather save space for photos, as novice photography on my phone is also one of my favorite leisure, like walking. So walk back to home basically gave me the following needs of the SoundPods (more on then name in a bit):
- The device must be able to hold a lot of songs.
- The device must be Bluetooth compatible ( cause we have came to a point in human history where Bluetooth is more compatible than wired, my phone has no audio jack nor do my ear phones or headphones ).
- The device must be portable ( or else not than why even bother waking with it right?).
- The device must have a screen ( as much of a music fanatic I am I have not learn the name of every song ever made...).
- The device must have inputs like buttons, I'm also thinking of a knob for the volume as it would look great.
- The sound quality must be around or better than the sound quality I'm used to on streaming services.
- The transition between tracks must not be long ( if it takes a separate decoder for the audio file I'm down, but i should not have breaks in my listening as it just a silent "ad" at that point, I'll do it if it increases the complexity of my beginner project too)
  The name "SoundPod" came from the archaic device called "iPods" which i first find out about from the book "Steve Jobs" by Walter Isaacson (honestly, great book on the founding of apple) and the basic combination of "Sound" as in the melody produced by a song, hence the "SoundPod".
  I will wrap it up here for this entry as setting up the Git repo and the project on hack club took a lot of time, while the brainstorming too as the part of "walk back to home" is a bit of an understatement as the flow was not decided and it was more of a quick taste of thought for the music player
![Fabricate project page setup](images/fabricate-project-page-setup.png)
![Github repository setup](images/github-repository-setup.png)
**Total time spent: 1h**

## December 29, 2026: Designing SoundPod's System and Software Architecture
### Objective
  To develop a clear technical architecture for the SoundPod. And defining how its hardware components will work together and how the software will manage the different internal processes of the music player.
### Work Done
#### 1. System Architecture
Created `research/architecture.md` to document the overall system design.
- The main components and their responsibilities were identified.
- A rough input, processing and output flow was set up.
- Created the audio processing pipeline.
- Planned the control system, including the display and physical controls.
- Outlined the requirements for continuous audio playback.
![System architecture](images/Flowchart-basic-InputOutput-for-SoundPod.jpeg)
![Audio processing flow](images/Audio-processing-flow.jpeg)
**Documentation:** `research/architecture.md`
#### 2. Software Architecture
Created `research/software-architecture.md` to document the proposed software structure.
- Explored possibility of ESP-IDF as the development framework for software.
- The software which will be required for MP3 decoding and Bluetooth audio transmission, was identified.
- A plan for audio buffering and storage management was created.
- LVGL for the color graphical user interface was explored.
- FreeRTOS task management and coordination between software components, was researched upon.
![Software architecture documentation](images/Screenshot-SoftwareArchitecture-on-Git.png)
**Documentation:** `research/software-architecture.md`
### Thoughts
  This day is only the second day of this project and I am already thinking that I may have bite more than I can chew cause the problem is to figure out how all the components would work together, specifically how to do everything with uninterrupted audio playback on Bluetooth. As I figured out the audio pipeline, I understood the need for decoding, buffering and Bluetooth transmission (Which is a LOT! for a sleep deprived teen like me). I also made the discovery that choosing a processor involved a considerately more brain power, like its memory, Bluetooth support and ability to handle the GUI while we process the audio. And when Istood at the fork of non colored to colored display. I choose the colored one as a proper color display with album artwork and playback controls looks way cooler than any black and white output ever would. But which also meant exploring LVGL (Light and versatile Graphics library) and considering how the GUI (Graphical user interface) would affect how everything would need more attention to detail. All and all, I have set a clearer picture of how SoundPod's hardware and software will work together, but component compatibility still needs to be checked (as the lion does not bother himself with fact checking his repositories). This research and all took me around 4h (not including the sanity braks taken in between) but I may have to make more in the coming days until the 3rd of January as my winter holidays end and my final exam approach (which may be in first week of Feb, meaning I'm gonna be busy studying all of January) so from now on the project may take a quicker approach.
### Pending Work
- Finalising the processor.
- Verifing hardware and software compatibility.
- Selecting the supporting components.
- Developing the hardware integration plan.
**Time Spent: 4h**

