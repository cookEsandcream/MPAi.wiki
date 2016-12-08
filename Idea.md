This page is for keeping track of any ideas we have about the tool. If we don't end up doing these, this will be handy for a "Future Work" section. Create new headings for different stuff.

# New Functions

* The help system, rather than linking to Github, could turn on tooltips explaining what each control does, fairly easily.
* Stop using .exes everywhere so MPAi can be used on any OS.
* Moving all strings into a single class so that we can have language settings.
* UserManagement should save settings between instances of the program.
* SystemConfiguration should save settings between instances of the program.
* Currently, login screen is the first screen shown, and the main screen of the program (if it gets closed, the program terminates). The splash screen should really be first, and either that or the main form should be the main screen.
* Replace the feature where you type in what you were trying to say with a drop-down box, perhaps? It's very buggy right now.
* A class that wraps files according to the naming convention, so recordings can be a lot more human readable, would be useful.

# Formant Plot Word Tracing Feature
A feature in which you can watch a word be traced onto the Formant plot as it is being said. This would work by tracing a line rather than plotting points on the Formant plot. The user would be able to select a word from a list (similar to the listen feature on the MPAi online edition) and watch it being traced as it is being said. Perhaps the user could then attempt to say the word afterward, and see how their line corresponds.

# Formant Plot Dynamic Animation Feature
The two axes of the Formant correspond to 'mouth openness' and 'tongue position'. As such, these two axes could be used to create dynamic animation; ie, have an animation frame corresponding to each position on the plot. This could be achieved by separating the moving elements of each axis (so that they can be designed individually) and then anchoring the positioning of one to the other. This feature would be useful as an addition to the Formant Plot Word Tracing Feature, and as a way for a user to be able to see their tongue positioning as they speak. 