![](https://github.com/JSCooke/MPAi/blob/master/WikiResources/header.png)
# Preface
This article is a general assortment of issues that the developers of MPAi have encountered that made pose an problem for future developers, or which could still be improved upon.

# GUI Creep
While rebuilding the forms, the developers noticed that over time, certain form's components would creep downward over time, often becoming half cut off by the bottom edge of the window. At this time, we are uncertain as to the cause, and it seems to have stopped occurring. However, if it reoccurs, our solution was to make our modifications to the forms and shift the components back to their proper place before a release.

# Installation in Appdata
The reason MPAi installs in Appdata is because on certain computers, including the lab machines, modifying files in the C:drive required admin access, which caused major problems, including preventing the database from functioning.

# Pipe between C# and Python
This pipe was the best method we could come up with to communicate information from the Python section to the C# section. Jayden learned this technique in SOFTENG 370. However, this solution is not completely secure.

# Security issues
The focus of our development has not been on security. Thus, there are issues that remain in relation to security that future developers may wish to know about. The above mentioned pipe is an example of this. Another is the fact that the password property of MPAiUser is publicly accessible, which is clearly unsafe with passwords. The file that stores usernames and password is not encrypted, and also is located at the location of installation. The user does not have to enter their password before changing it.

# Speech Recognition
In the speech recognition test, the recognition algorithm is not gendered/aged. As a result, due to the various pronunciations of words depending on these factors, speech recognition is not fully reliable for similar words. For example, the old female recordings of 'Hau' get recognised as 'Pau'.

# VLC Library
This library is not at all well documented, and has some issues. The only way we could get it to loop properly was to introduce an asyncronous play/stop method.

# WinForms Designer
The unfortunate thing about winforms designer is that it does not handle polymorphic GUI components very well. Thus, in some places, the designer will not work, and Visual Studios will notify the user that the form could not be loaded, and that an error occurred. Any form using the menustrip will have this issue; to be able to modify those forms, comment out every line in the menustrip constructor except initialiseComponent(). After you have finished modifying forms that use the menustrip, or are about to commit to git, uncomment these lines. 