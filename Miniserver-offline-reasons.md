There can be following reasons why Miniserver status is `OFFLINE`:
* __Configuration Error__
    * _Unknown host_
        * Miniserver host/ip address can't be resolved. No connection attempt will be made.
    * _User not authorized_
        * Invalid user name or password or user not authorized to connect to the Miniserver. Binding will make another attempt to connect after some time.
    * _Too many failed login attempts - stopped trying_
        * Miniserver locked out user for too many failed login attempts. In this case binding will stop trying to connect to the Miniserver. A new connection will be attempted only when user corrects user name or password in the configuration parameters.
    * _Internal error_
        * Probably a code defect, collect debug data and submit an issue. Binding will try to reconnect, but with unknown chance for success.
    * _Other_
        * An exception occured and its details will be displayed
* __Communication Error__
    * _Error communicating with Miniserver_
        * I/O error occurred during established communication with the Miniserver, most likely due to network connectivity issues, Miniserver going offline or Loxone Config is uploading a new configuration. A reconnect attempt will be made soon. Please consult detailed message against one of the following:
            * _"Text message size [XX] exceeds maximum size [YY]"_ - adjust text message size in advanced parameters to be above XX value
            * _"Binary message size [XX] exceeds maximum size [YY]"_ - adjust binary message size in advanced parameters to be above XX value
    * _User authentication timeout_
        * Authentication procedure took too long time and Miniserver closed connection. It should not occur under normal conditions and may indicate performance issue on binding's OS side.
    * _Timeout due to no activity_
        * Miniserver closed connection because there was no activity from binding. It should not occur under normal conditions, as it is prevented by sending keep-alive messages from the binding to the Miniserver. By default Miniserver's timeout is 5 minutes and period between binding's keep-alive messages is 4 minutes. If you see this error, try changing the keep-alive period in binding's configuration to a smaller value.
    * _Other_
        * An exception occured and its details will be displayed

