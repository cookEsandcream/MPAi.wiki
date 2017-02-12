![](https://github.com/JSCooke/MPAi/blob/master/WikiResources/header.png)

##Python Development of MPAi.

In order to edit the python code you will need the following packages:  


1. [Python 2.7](https://www.python.org/)  
* [Python Imaging Library 1.1.7 for Python 2.7 (Windows only)](http://www.pythonware.com/products/pil/)	
* [py2exe for Python 2.7](https://sourceforge.net/projects/py2exe/files/py2exe/0.6.9/)  
* [Snack Sound Toolkit 2.2.10](http://www.speech.kth.se/snack/download.html)  

***

To edit the python code you need to follow the following steps:
* Install the above packages.
* Make the changes to the python code within the formant directory.
* using a console use the following command:
`python setup.py py2exe`
This will create the 2 exes within the dist directory.

These will then need to be copied into the bin/debug/formant/dist folder of the MPAi repo before building the installer.
