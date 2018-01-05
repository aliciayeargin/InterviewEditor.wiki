## Purpose
The purpose of the tool is to create a text file with dialog data that can be used in a game. This tool is intended to be used for a specific game project about having an interview, hence the name Interview Editor. This tool allows dialog and choices to be created and linked together in order to make branching paths that can be followed in the game.

## Story beats
Each individual item of dialog is referred to as a "story beat" or "beat". There are two types of story beats: 
* **Narrative**: Simple beats that just lead directly to another beat. (Example: "You successfully pushed a button.")
* **Choice**: Beats that present choices to the player. (Example: "You say..." 1. "Hello" 2. "Goodbye" 3. "Nothing".)

The editor currently supports exactly three choices for Choice beats.

## Overview

This is the main editor window: 

![Interview Main Editor Window](https://i.imgur.com/nbGzSPC.png)

There are several sections: 
* **Selection**: This section is for the selecting which story beat to display.
* **General**: This section contains information for the currently selected beat.
* **Previous/Next**: These sections show which beat comes before/after the currently selected beat.
* **Narrative**: This section contains specific information pertinent to the currently selected beat if it is a Narrative beat. (Example: The ID of the next beat.)
* **Choice**: This section contains specific information pertinent to the currently selected beat if it is a Choice beat. (Example: The text for the choices and the IDs of the beats that the choices lead to next.)

***

### **Next Section**: [How to Use](https://github.com/aliciayeargin/InterviewEditor/wiki/How-to-Use)