# Timeouts
Timeout values control various parts of Websocket connection management. They can be tuned, when abnormal behavior of the binding is observed, which can be attributed to timing.

Timeout values can be changed in advanced parameters section of the thing's configuration page. 
* _First connection delay_
    * Time in seconds between binding initialization with all necessary parameters and first connection attempt.
    * Range: 0-120 s, default: 1 s
* _Period between connection keep-alive messages_
    * Time in seconds between sending two consecutive keep-alive messages, in order to inform Miniserver about active connection and prevent it from disconnecting.
    * Range: 1-600 s, default: 240 s (4 minutes, Miniserver default connection timeout is 5 minutes)
* _Connect error delay_
    * Time in seconds between failed Websocket connect attempt and another attempt to connect. Websocket connection is established before authentication and data transfer. It can usually fail due to unreachable Miniserver.
    * Range: 0-600 s, default: 10 s
* _Authentication error delay_
    * Time in seconds between user authentication error and another connection attempt. User authentication error can be a result of a wrong name or password, or no authority granted to the user on the Miniserver. If this time is too short, Miniserver will eventually lock out user for longer period of time due to too many failed login attempts. This time should allow administrator to fix authentication issue without being locked out. Connection retry is required, because very rarely Miniserver seems to reject correct credentials, which pass on another exactly same attempt.
    * Range: 0-3600 s, default: 60 s
* _Communication error delay_
    * Time in seconds between active connection close, as a result of communication error, and next connection attempt. This relates to all types of network communication issues, which can occur and cease to exist randomly to the binding. It is desired that the binding monitors the situation and brings things back to online as soon as Miniserver is accesible.
    * Range: 0-3600 s, default: 30 s
# Sizes
* _Maximum binary message size (kB)_
    * For Websocket client, a maximum size of a binary message that can be received from the Miniserver. If you get communication errors with a message indicating there are too long binary messages received, you may need to adjust this parameter.
    * Range: 0-100 MB, default: 3 MB
* _Maximum text message size (kB)_
    * For Websocket client, a maximum size of a text message that can be received from the Miniserver. If you get communication errors with a message indicating there are too long text messages received, you may need to adjust this parameter.
    * Range: 0-100 MB, default: 512 KB