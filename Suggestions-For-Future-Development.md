# Specify Direction
Currently, the app straddles the line between tool and educational app; a clear decision needs to be made.

# Speech Recognition Software.
Currently, this is not very accurate or fair. It is almost impossible to get a word like hau (as it is almost always analysed as pau) and very easy to get moutere, as it longer than almost every other word in the database. If more words are added to the database, it should be more accurate, and recognise mispronunciations as words closer to what the user has said. 
Something that might work even better would be to have recordings for syllables rather than words. This way, the speech recogniser could attempt to recognise individual syllables in a longer recording and piece them together; thus, the pronunciation advise would be more accurate (as pieces of words could be pronounced wrong). Also, it would be that behind the scenes, the developers could specify the correct linguistic pronunciation for each would by piecing the correct syllables together. This would likely require a massive overhaul of the HTK Engine, however. 

# Port Python into C Sharp
Right now, their GUIs are inconsistent, which is not ideal from the user side or the developer side. This will require reprogramming the Python formant functionality into C sharp, which may prove difficult.