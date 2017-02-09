
![](https://github.com/JSCooke/MPAi/blob/Release-2.1/WikiResources/header.png)

# Formant Plot and Vowel Plot Technical Information.

## Formant Creation Constants:

The following is instructions for the constants which define the creation of the formants from a sound file.
the methon sound.formant(..) is within the tkSnack package, and therefore in order to use the getFormants function one must have tkSnack installed. Installation Instructions can be found in the installation folder within the formant directory.

The below also applies for the vowel plot (target plot)


For the functions sound.formant(...), the following must be parameters.

formants = sound.formant(numformants= NUMFORMANTS, preemphasisfactor = PREEMPFACTOR, nom_f1_freq = nomF1Freq)

### Hard coded values:
numformants= NUMFORMANTS = 3, 

preemphasisfactor = PREEMPFACTOR = 0.95, 

nom_f1_freq = 400    for males, 
nom_f1_freq = 500    for females, 

### Default values used by sound.formant(...):
windowlength = 0.049, 

framelength = 0.01, 

lpcorder = 12, 

windowtype = cos^4, 

The above should not be changed.