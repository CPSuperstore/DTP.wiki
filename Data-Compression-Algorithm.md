## Algorithm
The data being transmitted is reduced to half of the original size which allows for light weight transmission.
The tradeoff is that only 16 characters are permitted in a message.

The algorithm works by translating each of the 16 characters into a single nybble (4 bits). It then pairs sets of 2 nybbles together to create a byte. From there, the ASCII value of the byte is found and used to represent both characters. The character is what is sent over UDP.

## Nybble to Character
The following table shows the bindings between the nybble and the character:
| Nybble | Character |
|--------|-----------|
| `0000` | `0` |
| `0001` | `1` |
| `0010` | `2` |
| `0011` | `3` |
| `0100` | `4` |
| `0101` | `5` |
| `0110` | `6` |
| `0111` | `7` |
| `1000` | `8` |
| `1001` | `9` |
| `1010` | `,` |
| `1011` | `\n` |
| `1100` | `.` |
| `1101` | `-` |
| `1110` | `\|` |
| `1111` | `NULL` |

## Example Compression
For example, if we wanted to encode the message `1.5`, we would start by using the above table to get the nybbles:
| Nybble | Character |
|--------|-----------|
| `0001` | `1` |
| `0101` | `5` |
| `1100` | `.` |

This would result in one full byte, and half of another byte (from 3 characters):
```
00011100 0101
```

To overcome this, we will append the `NULL` nybble (`1111`) to the end of this data to get two full bytes:
```
00011100 01011111
```

Finally, we can convert these two bytes to ASCII:
```
00011100 = 28 = [FS]
01011111 = 95 = _
```

Therefore, instead of sending `1.5`, we would actually send `[FS]_`.

## Example Decompression
If we received the message `[FS]_` and wanted to decode it to its original message, we simply start by translating the ASCII values to binary:
```
[FS] = 28 = 00011100
   _ = 95 = 01011111
```

We can break up these bytes into four nybbles:
```
0001 1100 0101 1111
```

And then, using our lookup table, get the decoded values of these nybbles:
```
1.5\0
```

This message contains a `NULL` character which we can discard, and get our final decoded message:
```
1.5
```