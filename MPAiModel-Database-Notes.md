As the database proved to be one of the most problematic aspects of our development process, this page details how the database is implemented and used. Some knowledge of the way an Object Relational Model is operated is assumed - The University of Auckland's SOFTENG 325 course formed the basis of my knowledge here.

The database is used to hold all of the video and audio files used by MPAi's Video and Audio players. This allows for large amounts of files to be requested, tracked and maintained relatively quickly and easily. This is particularly useful in the case of the audio files. There are currently nearly 750 files, and there are plans to add more, so a simpler system starts to become less viable. 

# The Data Model

### SingleFile
Each .mp4 or .wav file used by MPAi is represented in the database by a persisted SingleFile object. These hold the filename and path of the individual file and relate to a single Recording object. Note that the path field is simply a string, and it contains the absolute path, on the user's machine, to the file. If the files are moved, but on the database still, the database will need to be rebuilt. As of our version, there is no fix for this without totally restructuring the database, so it is detailed here. This recording object is stored in either the Audio, Video, or VocalTract field. While it is possible to create a SingleFile with values in all three of these fields, objects in the database will only ever have one field as a non-null object. This means that to see what type a SingleFile is, the code checks which of these fields is not null.

### Recording
A Recording object maintains the relationship between a SingleFile and the other database classes. It has a Speaker and Word objects, and the SingleFile that contains that type of speaker saying that word. If a recording is a vocal tract image or video, it will have one SingleFile representing the video file. If a recording is an audio file, it contains a list of SingleFiles, as each word/speaker pairing has several different audio files, and the user is able to add more.

### Speaker
A Speaker object holds the type of voice that is speaking in a given recording. At present, only 4 values exist in this database: "oldmale", "oldfemale", "youngmale", and "youngfemale". This links to legacy code now - these correspond to the MASCULINE_HERITAGE, FEMININE_HERITAGE, MASCULINE_MODERN, and FEMININE_MODERN enums, which cannot be persisted as easily but are used elsewhere in the program. Also of note is that the terms for these have been changed a lot during development, and may not be referred to by those names when presented to the user.

### Word
A Word object represents the word spoken in a given recording and may have many associated recordings, as well as having its own name as a string. Each Word belongs to a Category, and is mostly used elsewhere in the program for abstraction. Word is something of a misnomer, the vowel sounds such as "a" are also called words.

### Category
A Category object can only take one of two values - "word" or "vowel", corresponding to the audio and video players, respectively, and is mostly used to sort word object. Each Category has multiple associated Words. Vowel, like word, was more accurate in a different version, and vowel now refers to any sound for which there is a video.

# Adding Files to the Database

All recordings are parsed into the database using the NameParser class. The way the database and batch files are programmed, all information about a recording needs to be stored in its file name. The NameParser then takes this file name and turns it into workable objects. The filename format needs to be as follows:

`[Speaker]-[Category]-[Word]-[Label].["wav" or "mp4"]`

Where Speaker and Word are the speaker and word of the recording, Category is a valid category OR "voweltract" (See Vowel Tract section), Label is any string that would be valid in a file name, to make recording files unique, and the extension is either .wav or .mp4. (While the VLC Player supports other file types, MPAi does not.)

When files are to be added to the database, create a new MPAiModel object (thus initialising a new database context) and call its AddOrUpdateRecordingFile method with the file name as an argument. It will use the NameParser to create new objects and add them to the database.

### Audio
Audio recordings can be added to the database by both the user and the developer. When added by the developer, they may also be used to train the HMMs used for speech analysis. The developer can add audio files by adding them to the AppData/Roaming/MPAi/Audio folder in the install files. When the database is created on the user's machine, each audio file will be parsed and added to the database. This is the only way to create audio files for new words or speakers, but be aware that **the code does not check that each object is valid when files are added this way.** Ensure that all filenames are correctly structured and spelt, otherwise files may be skipped or entered incorrectly.

The user may add audio files (provided they are an administrator) by using the Recording Upload form. This does validate input, and so if a Word or Speaker is not currently in the database, the user will not be permitted to add it. When the user selects a file to add, if it does not follow the name convention, they are prompted to rename that file to the correct pattern before it is added to the database. 

### Video
The database has been structured to only allow a single video recording per vowel sound, and as such, the user cannot add new videos to the database. The Recording Upload form was, however, built before this was discovered, and so the functionality to do so remains there, should the database be changed to support it. The videos are uploaded in the same fashion as the audio files by the developer, that is, by placing them in AppData/Roaming/MPAi/Video, then building the database. 

### Vocal Tract Images
The database was built and planned before the vocal tract images were, and hence, adding these videos to the database is complicated because of the limitations of the file name format. They are similar to videos, in that there can only be a single one per vowel sound, and they are uploaded by placing them in AppData/Roaming/MPAi/Video, then building the database. They differ in the way they are named and treated, however. When placed into this folder, the category field of the file name must be set to "vocaltract". When the code is reading in a file, if it sees that the category field is "vocaltract", the SingleFile is added to a Vocal Tract field of a recording, rather than the Video field, and its actual category is changed to "vowel", as all vocal tract images are of sounds, not of words. 

# Deleting Files from the Database
As with adding files, the developer can remove files by taking them out of the install, but the user is also able to delete videos by using the Recording Upload form. Of note, is that if the recording that was deleted was the last of its Word/Speaker/Category, that Word/Speaker/Category will also be deleted.