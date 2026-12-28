# SoundPod - System Architecture 

## 1. Objective
  The main objective of this music player is to have fast seamless playback on Bluetooth while remaining portable, being able to store a lot of music files and being easy to control through intuitive inputs via. buttons and an easy to understand output of songs being played through a screen. For more detailed requirements and the reason behind them please check out the [first entry in JOURNAL.md](../JOURNAL.md#december-28-2026-defining-sondpods-audio-requirements). 
## 2. Audio Pipeline
### 2.1 Music Storage
- Component: micro SD card
- Purpose: To store all the music and any other supporting files required during the creation of the project
- Important Consideration:
  * 16GB or 32GB can be ample for a personal music collection (around 1,600 and 3,200 MP3s on 320 kbps [Source for number of tracks](https://www.emtec-international.com/en/faq/memory-cards/how-many-files-can-i-save-my-memory-card)). Which can also be easily upgraded to higher tiers if needed as all micro SD cards are basically compatible with each other.
### 2.2 Audio Decoding
- Component: MP 3 decoder
- Purpose: Converts the compressed MP3 files into the actual audio data, or in fancier terms called PCM (Pulse Code Modulation)
- Important Consideration:
  * The decoding speed must be able to easily transform files into a reliable speed to not affect listening experience.
  * The decoder at most must be able to relay 320 kbps as we will mark it as our flagship audio quality for this project.
### 2.3 Audio Buffering
- Component: RAM (software managed audio buffer)
- Purpose: Temporarily store the decoded audio data (PCM) to allow the decoder to have some breathing room in terms of decoding and allow for quicker transitions [Idea came from](https://documentation.espressif.com/projects/esp-adf/en/latest/api-reference/abstraction/ringbuf.html?)
- Important consideration:
  * The amount of buffer must be finely tuned to help the decoder, it cannot be too little (causes interruptions in music) or too much(wastes the resources which can be used for better things like a slimer design)
### 2.4 Bluetooth Transmition
- Component: Bluetooth classic radio (which will ideally be built into the processor we choose) and A2DP (advance audio distribution profile).
- Purpose: To provide a Bluetooth connection, to stream audio wirelessly.
- Important Consideration:
   * Bluetooth connection must be stable
   * Audio must be reliable and seamless in transmission
   * Our processor must support Bluetooth Classic and as a A2DP source (basically the device sending out the Bluetooth signal) as well.
### 2.5 Audio Output
- Component: basically the devices I use like my JBL Tune 780Nc and my hand-me-down air pods pro 2 (that may or may not be dupes).
- Purpose: To convert the received audio data and produce music through the speakers (stating the obvious)
- Important Consideration:
  * Compatiblity with SounPod's Bluetooth protocol and supporting firmware.
## 3. Control System
- **Components:** Colour TFT LCD, ESP32-WROVER-E processor, rotary encoder (the knob!), push buttons and micro SD card (may go for 16 GBs)
- **Purpose:** Wil provide a GUI (Graphical user interface) through which I can browse a music library, view album covers and song info (mostly artist name and release date if possible), and at last control the playback (basically the pause, play, from the start, and next track).
- **Display:** TFT LCD with SPI communication.
- **GUI Software:** LVGL (Light and Versatile Graphics Library).

- **Basic Working procceses:**
  * The user can use physical buttons (for the playback options) and the rotary encoder (for the volume control).
  * Song metadata and album artwork are retrieved from the microSD card.
  * LVGL renders the GUI to display album covers, song titles, artist names, timeline and playback controls.

- **Important considerations:**
  - The interface must be easily readable.
  - Can help show loading for song decoding delays
  - GUI must be responsive as music plays.
  - Though the music quality must also not drop due to the display eating power (it can go to a standby mode if the buttons are not touched for a while?).
## System Flowchart
  Now that I'm a bit tired of typing I would like to end with a simple flowchart for the input and output from the SoundPod.
![SoundPod's input and output process flowchart](../images/Flowchart-basic-InputOutput-for-SoundPod.jpeg)
