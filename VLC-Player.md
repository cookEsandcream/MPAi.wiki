MPAi uses the VLC.DotNet Library to play audio and video files. This library is very useful, but it has no documentation, and it isn't widely used enough for there to be forum-style documentation and much of what is there isn't in English.

# About the VLC Player

The VLC Player is a widely used media player and this library allows you to leverage its features within a windows form. MPAi uses it to play .mp4 videos and .wav audio, in the respective forms. (The audio player has an invisible VLC control, which reports to the progress bar that the user actually sees.)

# Prerequisite Files

MPAi comes with the VlcLibs folder, which contains all the compiled DLLs needed for the VLC player. This folder contains two subfolders:  one for 32-bit environments, and one for 64-bit. 
All forms that use the VLC player need an OnVlcControlNeedLibDirectory method, handling the VlcControlNeedLibDirectory event. Our implementation of this method will cause the program to look in the VlcLibs folder for the prerequisite files, and failing that, will prompt the user to navigate to the directory where they are located.

# Control States

The VLC player has 5 states, represented by the Vlc.DotNet.Core.Interops.Signatures.MediaStates enum:
* NothingSpecial - the player begins in this state. No media is loaded, any actions can be taken.
* Ended - the current media has finished, but is still loaded into the player. Any actions can be taken.
* Stopped - Stop has been called on the player, any media has been removed. Any Actions can be taken.
* Playing - The player is currently playing some loaded media. 
* Paused - Pause has been called on the media. It still has a file loaded, and keeps track of where in the file it was paused.