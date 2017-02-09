# Preface
This article is a general assortment of issues that the developers of MPAi have encountered that are either a result of how the project is structured or have an unknown source

# GUI Creep
While rebuilding the forms, the developers noticed that over time, certain form's components would creep downward over time, often becoming half cut off by the bottom edge of the window. At this time, we are uncertain as to the cause, and it seems to have stopped occurring. However, if it reoccurs, our solution was to make our modifications to the forms and shift the components back to their proper place before a release.

# Installation in Appdata
The reason MPAi installs in Appdata is because on certain computers, including the lab machines, modifying files in the C:drive required admin access, which caused major problems, including preventing the database from functioning.

# Pipe between C# and Python