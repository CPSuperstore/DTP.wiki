As mentioned in the hope page of the wiki, the data being transmitted is reduced to half of the original size which allows for light weight transmission.

The tradeoff is that only 16 characters are permitted in a message.

The algorithm works by translating each of the 16 characters into a single nybble (4 bits). It then pairs sets of 2 nybbles together to create a byte. From there, the ASCII value of the byte is found and used to represent both characters