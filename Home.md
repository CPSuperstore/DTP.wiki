Welcome to the DTP wiki!

The DTP (Data Trebuchet Protocol) is a lightweight protocol designed for data transmission from a client (for example, a micro-controller) to a server. It is based on UDP.

Data is compressed using a custom encryption method to reduce the total message size in half!

This protocol is perfect for micro controllers or other IoT devices without much computational power.

When data is sent, the protocol will either send without checking, or on send, listen for a response from the server to confirm the arrival of the data. In the second mode, if the data fails to send, the message will be queued to be sent when it can.

Please browse the rest of the wiki for more information on the protocol
