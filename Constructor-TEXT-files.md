## Description

TEXT.* files provide localized game texts in 7 languages. The language is specified by the file ending:

* **TEXT.AME** American English
* **TEXT.ENG** British English
* **TEXT.FRE** French
* **TEXT.GER** German
* **TEXT.ITA** Italian 
* **TEXT.POR** Portuguese
* **TEXT.SPA** Spanish

The files are encrypted similar to [CN.INI](Constructor-CN.INI) just using different constants. Decryption in pseudocode:

    counter = 171
    operand = 0
    for each byte:
        byte += counter
        byte ^= 58
        byte += (131 - operand)
        operand = byte
        counter++