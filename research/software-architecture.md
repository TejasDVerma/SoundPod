# SoundPod — Software Architecture
## 1. Overview
SoundPod will use the ESP-IDF framework to control its audio playback, Bluetooth communication, GUI (Graphical user interface) and the physical controls. The software will be basically divided into separate modules, each with a seperate responsiblty to do. Our key goal with the software is to create continueous playback (argubly the hallmark of any music player, its even in its name) while also being usable to a john doe, my sibling may try it and for it must not look like a git repo (for me too, cause like sometimes these repos are so overenginerd).
## 2. Development Framework
### ESP-IDF (Espressif IoT Development Framework)
This is the official development framework for an ESP32 microcontroller. It can help by providing several featuers like :
- Hardware drivers (prodrams that are meant to "code" or make hardware do a certain thing)
- Bluetooth functionality (quite obiuvs) 
- And has FreeRTOS (it is an operating system that runs in real time (being the "RT" in "RTOS") for micro-controllers like ours, and is written in C, meaning i will have alot of tutorials or books to refer)
PS. IF you don't get it just understnd that this is going to make creating software easy for the SoundPod than anything.
## 3. Audio system
### 3.1 MP3 Decoding
A compatible MP3 decoder will be used to convert our compressed MP3 files  from the micro SD card into PCM (Pulse code modulation), which is fundametally audio's usable format to drive our speakers. 
### 3.2 Audio Buffering
We will be using a software run ring buffer which will temporarily store any decoded PCMs before it is sent through the Bluetooth system. This is done to help us deal in any highs and lows in the reading, decoding and transmission speed, which at last reduceses the risk of any breaks or interruption while we listen to music.
### 3.3 Bluetooth Communication
We will use ESP-IDF's Bluedroid Bluetooth stack  which will be used to add the Bluetooth Classic A2DP Source ability, discussed earlier to our music player [ESP-IDF as a bluetooth source example](https://github.com/espressif/esp-idf/tree/master/examples/bluetooth/bluedroid/classic_bt/a2dp_source)
### Audio's Processing Sequence
  ![The sequence of our audio for the SoundPod](../images/Audio-processing-flow.jpeg)
## 4. Graphical User interface (GUI)
### 4.1 LVGL
To devlop SoundPod's GUI I will be using LVGL or "Light and versatile graphics library". I have thought of the GUI to have the following features:
- Album covers can be seen.
- Song title with its artist name around it
- Playback timeline with play, pause, from start and next song features.
- navigation controls (to be able to choose a said song or a playlists IF it is a feature I move forward with)
- Volume display (I don't want my ears to be gone before collage lol)
### 4.2 Display Communication
The screen will communicate with our microcontroller ( namely the one and only ESP32) by an SPI (Serial Peripheral interface; yes the double "interfaces" are bothering me so I'll add some text between them) interface using the ESP-IDF's display drivers.LVGL willbe used to genertate the interface, while the display drivers are delegated to handle communication with the physical screen and our microcontroller.
## 5. Storage Management
The FAT file system (No I'm not fat shaming a computer its an actual library used to create file mangement system for microcontrollers) with a compatible microSD card driver will be used to access the music library and other supporting files. The storage system must be able to reliably access files while the audio and GUI are operating besides it.
## 6. Input handling
The physical buttons and rotary encoder will be connected to the processor through GPIO (General purpose input/output; a heavy term just describing the fancy name of the pins seen on many microcontrollers) pins.ESP-IDF's GPIO drivers will detect user's inputs and will afterwards communicate the respective commands to our software. These inputs will control playback, volume and interface navigation (stating the obvious).
## 7. Task Management
FreeRTOS is integrated into ESP-IDF and will control the different operations running on the processor of the microcontroller. Audio playback will receive the priority (well it IS a music player after all), to avoid display updates and user interactions interrupting the playing music.
## 8. Technical Requirements
- Audio playback must remain constant while the GUI remains active.
- The buffer size must be suitable for available memory.
- Display updates must not block any time sensitive audio operations (most easy example would be of a transition between songs)
