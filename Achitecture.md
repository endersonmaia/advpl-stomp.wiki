**TStompClient - Public API**

In this module we should put all the code that will be used.

**TStompFrame, TStompFrameHeader**

The objects that stores, validates the STOMP frame data, builds and parses it.

**TStompFrameBuilder**

This helps building baseline frames based on TStomFrame and TStompFrameHeader functions.

**TStompSocket**

Makes the abstraction with the network connections.

```

 ______________         ____________________             _____________
| TStompClient | ----- | TStompFrameBuilder |-----------| TStompFrame |
 --------------         --------------------             -------------
       |                            |                    _________________
       |                            + ------------------|TStompFrameHeader|
 ______________                                          -----------------
| TStompSocket |
 -------------- 


```