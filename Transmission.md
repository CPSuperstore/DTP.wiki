## UDP Broadcast
To transmit data, the client will perform a UDP broadcast on a port (the standard port is not yet determined). 

At this stage, the client can do one of two things depending on the mode it is operating in.

Note that regardless of the mode being used, the server will always send a response of `received` to the same host and port which sent the original UDP broadcast. The server should send this response immediately, before doing anything with the data.

### Chuck Mode
In _Chuck_ mode, the client simply broadcasts the data and moves on. The client never knows if the data was received by the server or not.

### Safe Mode
In _Safe_ mode, the client waits for a response. If the response is not received within a reasonable amount of time (a few seconds), the transmission is considered failed, and the message is queued to be resent at a later time.

## Message Rejection
If the server receives a message with the exact same UNIX timestamp from a device with the same device ID, reject the message but send the response still.
