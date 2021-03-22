## Data Format
Data is sent in a CSV format, like so:
```csv
1.5,2.3,21,-9.2
50.2,3,2.8,9
```

Note that a header row is not supported! You will need to map the columns and rows by index when the data is received.

## Data Encapsulation
Every client is assigned a unique numeric ID. This can be the MAC address of the device, converted to base 10 (decimal). Before data is sent, it is encapsulated in the following format:
```
Device ID|UNIX Time|Data
```
Where the `|` character is used to delimit the device ID from the data.

If we wanted to send our data from the example above, and we had a device ID of `1234`, and the UNIX time is currently `1616378987.256`, then the final message would become:
```
1234|1616378987.256|1.5,2.3,21,-9.2\n50.2,3,2.8,9
```

**NOTE**: The UNIX timestamp is the timestamp the message was encapsulated. If the message is queued to be resent, the original UNIX timestamp will be used

The data can now be compressed and broadcast