## Description

CN.INI is a text file specifying game rules like house prices, building times etc. It is encrypted. Decryption in pseudocode (from FilEdit source <http://www.black-mesa.freeserve.co.uk/>):

    counter = 45
    operand = 0
    for each byte:
        byte += counter
        byte ^= 0x96
        byte += (91 - operand)
        operand = byte
        counter++