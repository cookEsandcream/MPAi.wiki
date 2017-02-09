![](https://github.com/JSCooke/MPAi/blob/Release-2.1/MPAi/Resources/header.png)

As the database proved to be one of the most problematic aspects of our development process, this page details how the database is implemented and used. Some knowledge of the way an Object Relational Model is operated is assumed - The University of Auckland's SOFTENG 325 course formed the basis of my knowledge here.

The database is used to hold all of the video and audio files used by MPAi's Video and Audio players. This allows for large amounts of files to be requested, tracked and maintained relatively quickly and easily. This is particularly useful in the case of the audio files. There are currently nearly 750 files, and there are plans to add more, so a simpler system starts to become less viable. 

# The Data Model

### SingleFile
Each .mp4 or .wav file used by MPAi is represented in the database by a persisted SingleFile object. These hold the filename and path of the individual file and relate to a single Recording object. This recording object is stored in either the Audio, Video, or VocalTract field. While it is possible to create a SingleFile with values in all three of these fields, objects in the database will only ever have one field as a non-null object. This means that to see what type a SingleFile is, the code checks which of these fields is not null.

### Recording
A Recording object maintains the relationship between a SingleFile and the other database classes. It has a Speaker and Word objects, and the SingleFile that contains that type of speaker saying that word. If a recording is a vocal tract image or video, it will have one SingleFile representing the video file. If a recording is an audio file, it contains a list of SingleFiles, as each word/speaker pairing has several different audio files, and the user is able to add more.

### Speaker
A Speaker object holds the type of voice that is speaking in a given recording. At present, only 4 values exist in this database: "oldmale", "oldfemale", "youngmale", and "youngfemale". This links to legacy code now - these correspond to the MASCULINE_HERITAGE, FEMININE_HERITAGE, MASCULINE_MODERN, and FEMININE_MODERN enums, which cannot be persisted as easily but are used elsewhere in the program. Also of note is that the terms for these have been changed a lot during development, and may not be referred to by those names when presented to the user.

### Word
A Word object represents the word spoken in a given recording and may have many associated recordings, as well as having its own name as a string. Each Word belongs to a Category, and is mostly used elsewhere in the program for abstraction.

### Category
A Category object can only take one of two values - "word" or "vowel", corresponding to the audio and video players, respectively, and is mostly used to sort word object. Each Category has multiple associated Words.
