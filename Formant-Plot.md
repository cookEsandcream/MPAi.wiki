# Formant Plot.

## Formant Plot Constants:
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