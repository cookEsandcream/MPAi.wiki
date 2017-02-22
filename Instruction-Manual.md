![](https://github.com/JSCooke/MPAi/blob/master/WikiResources/header.png)

**Note that the images were taken on a development build of MPAi. Some images may not necessarily match the final product.**

# Login
MPAi allows for multiple users on a single computer, When starting up MPAi, you have the option to create a new user or use an existing user. 

Once your username and password have been entered you can choose between MPAi speak, and MPAi sound. Two independent applications. See Speak and Sound below.

Note: Users are only accessible from a single computer, If you wish to use MPAi on multiple computers you will have to make multiple accounts, one per computer.


# MPAi Words Application

## Learn - Audio Player
![](https://github.com/JSCooke/MPAi/blob/spliting-MPAi/WikiResources/AudioPlayerExpanded.PNG)

The Audio Player is MPAi's means of teaching you how to pronounce key Maori words. MPAi has access to a database of words recorded from a wide variety of ages, speakers, and locations. From the drop down box, you may select from these. Pressing forward or back will cycle through the different types of voices, and pressing play will play them for you. 

The "More..." button will display several other options, listed below:
* Repeat the same audio file a set number of times, or infinitely, by sliding the slider to the right.
* Add your voice to be played straight after the recorded audio, or upload it from a file.
* Play the next word in the database after the current one finishes.
* Adjust the list of words that you are working with.
* Return all settings to their defaults.

## Test - Speech Analysis
![](https://github.com/JSCooke/MPAi/blob/spliting-MPAi/WikiResources/SpeechRecognitionTestExpanded.PNG)

The Speech Recognition test is MPAi's tool for improving your pronunciation of commonly misspoken Maori words. Select a word from the drop down list, and record yourself saying it. You may play this sound back, try again, or you can analyse your pronunciation, in comparison to the words on the MPAi database.

The "More..." button will display more advanced features. The first of these allows you to select which recording device you're speaking into.The second, a list of your past recordings, allows you to:
* Review old recordings, by selecting them to play again.
* Add your own recordings from elsewhere on your PC as .wav files.
* Delete an old recording.
* Rename an existing recording. 

You may also review your best scores for each word using the scoreboard.

# MPAi Sounds Application

## Learn - Video Player
![](https://github.com/JSCooke/MPAi/blob/Release-2.1/WikiResources/VideoPlayerExtended.PNG)

The Video Player is MPAi's means of teaching you how to pronounce particular Maori vowel and consonant sounds. There are two tools available with which to refine your vowel sounds. The first are video recordings of our experts pronouncing words correctly, so you can watch their mouth shapes. The second are animated abstractions of the tongue and throat, created from MRI images of Maori speakers, so you can ensure your mouth is moving correctly. The drop down list of words allows you to select from the words with vocal tract animations and the words with videos, highlighted in brackets by the words. 

The "More..." button will display several other options, listed below:
* Repeat the same sound a set number of times, or infinitely, by sliding the slider to the right.
* Add your voice to be played straight after the recorded video, or upload it from a file.
* Play the next sound in the database after the current one finishes.
* Adjust the list of sounds that you are working with.
* Return all settings to their defaults.

## Test - Vowel Target
![](https://github.com/JSCooke/MPAi/blob/spliting-MPAi/WikiResources/TargetFinished.PNG)
The vowel plot allows you to practice and test your ability to pronounce long Maori vowel sounds.
Click on the target to begin your recording and similarly click on the target to finish or wait till it finishes on its own.
A score is generated based on your plots position relative to the mean value for correctly pronouncing a vowel.
This score is saved and can be viewed on a scoreboard at a later time.

There is an optional axis which can be used to aid you to pronouncing the vowels more correctly, this can be activated by clicking on the toggle axis button in the bottom right hand side of the application. Hovering over the button will just show the axis while the mouse is over the button. Clicking will show the axis until the button is clicked again.

## Test - Formant Plot
![](https://github.com/JSCooke/MPAi/blob/spliting-MPAi/WikiResources/Formant1.png)
The formant plot is a tool which allows you to practice and test your ability to pronounce Maori sounds, you can work on particular vowel or on diphones between vowels. To start recording either click on the plot or on the recording button at the bottom of the application. Similarly to stop recording click on the Stop button or on the plot. At this point you have the option to save your recording, and load it back in. This provides some additional information such as highlighting the flow of plots by connect them with a line. This option can be unselected in the options menu.
![](https://github.com/JSCooke/MPAi/blob/spliting-MPAi/WikiResources/FormantLinks.png)
# Admin Controls
Using the admin account you have access to several special controls that the normal user doesn't.
Allowing customization of the application for all users on the computer.

## System Paths
![](https://github.com/JSCooke/MPAi/blob/Release-2.1/WikiResources/FilePaths.PNG)

This screen allows you to set where MPAi will look for key folders. It is not recommended that you change these, as there are several key files that MPAi expects to find in these folders. However, if you would like to move MPAi, changing these paths will prevent errors.

## Recording Upload
![](https://github.com/JSCooke/MPAi/blob/Release-2.1/WikiResources/UploadScreen.PNG)

MPAi also allows the administrator to add their own audio files to the list of words played in the Audio Player. This also means that it will be used to analyse speech in the Speech Recognition Test. Similarly, you can also remove recordings from the database, if you would prefer them not be used. Be aware that these changes are permanent, and will require that you repair your install if you remove the MPAi default files and want them back.

## Administrator Console
![](https://github.com/JSCooke/MPAi/blob/Release-2.1/WikiResources/AdminConsole.PNG)

The Administrator Console is where an admin user can administrate other users. It can be used to reset another user's password, in case they forget their password and need a new one. This is achieved by clicking the 'reset' button next to the appropriate user, which will bring up a dialog which has a randomly generated password in the text box. The administrator can confirm that password, or replace it with a password of their choice. The admin can also delete a user, by clicking the 'delete' button, or set whether they are an admin, by checking the 'is admin' checkbox.

Note: the original admin (i.e. the user with username 'admin') will never appear in the administrator console; this is so that there is always at least one admin account in MPAi).