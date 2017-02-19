This page keeps track of any ideas we had during development which we determined to be out of scope, or took the app in a different direction. They are preserved here for future developers. 

# Out of Scope

This section contains work that we wanted to do but concluded wouldn't be possible in the time we had available.

* The option to select vocal tracts or videos from the list of videos wasn't entirely agreed on by the testing team. Some of the testers would have preferred both at once, while Catherine (our supervisor) would prefer them to be separate. This implies that there is room for improvement on this design. Perhaps a setting could be added allowing the user to toggle between videos and vocal tracts if one is available.
* The administrator console needs to reload to update its list of users. There should be a better way to do this - as it stands, it just automatically reloads when needed.
* There are almost no security measures built into MPAi. The pipe between the C# and Python is a named pipe and can be edited by other programs to change the values being passed. The users and their passwords are stored in a plain text format, as are the system settings. (in AppSettings.dat and SystemPaths.dat, respectively) The password property for each user is publically accessible and could be easily changed. 
* The current version of MPAi requires SQL Server 2014 LocalDB (or later), and ActivePerl. The installer could be changed to check if these files exist before MPAi is installed, however, we were unable to find a good means of checking.
* Many message boxes show a stack trace. This is left in as a convenience to the developers and testers to see how errors occurred but to the end users these are unhelpful and should be rewritten. 
* Testing results indicate that the audio and video players are too cluttered at the bottom, and difficult to work with. Potential ideas include moving the bottom list of options to a popup, or moving the repeat and play next controls onto the top half of the form.

# New Functions

* The help system, rather than linking to Github, could turn on tooltips explaining what each control does, fairly easily.
* Stop using .exes everywhere so MPAi can be used on any OS.
* Moving all strings into a single class so that we can have language settings.

# Formant Plot Word Tracing Feature
A feature in which you can watch a word be traced onto the Formant plot as it is being said. This would work by tracing a line rather than plotting points on the Formant plot. The user would be able to select a word from a list (similar to the listen feature on the MPAi online edition) and watch it being traced as it is being said. Perhaps the user could then attempt to say the word afterward, and see how their line corresponds.

# Formant Plot Dynamic Animation Feature
The two axes of the Formant correspond to 'mouth openness' and 'tongue position'. As such, these two axes could be used to create dynamic animation; ie, have an animation frame corresponding to each position on the plot. This could be achieved by separating the moving elements of each axis (so that they can be designed individually) and then anchoring the positioning of one to the other. This feature would be useful as an addition to the Formant Plot Word Tracing Feature, and as a way for a user to be able to see their tongue positioning as they speak. 