**TStompClient - Public API**

In this module we should put all the code that will be used.

**TStompFrame, TStompFrameHeader**

The objects that stores, validates the STOMP frame data and returns it's string representation.

**TStompFrameBuilder**

This helps building baseline frames to be enhanced with **TStompFrame** and **TStompFrameHeader**.

**TStompSocket**

Makes the abstraction with the network connections.