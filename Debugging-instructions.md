When Loxone binding does not initialize, crashes or misbehaves in other ways and you need assistance, please contact [author](mailto:pieczul@gmail.com).

Before you send your e-mail, please follow some hints below and attach as much collected information as possible. 

Thank you.

## Thing status message
  * In [PaperUI](http://docs.openhab.org/addons/uis/paper/readme.html), open `Configuration` and `Things` and open Loxone Miniserver thing.
  * If the thing is not in ONLINE state, see the detailed description shown next to the status icon.

## Java exceptions
  * Inspect log files (`/var/log/openhab2/*`) for unexpected exception, search for `Exception` that has `org.openhab.binding.loxone` anywhere in the stack trace.
  * Log in to [Karaf console](http://docs.openhab.org/administration/console.html) and run `log:exception-display` to see the last exception and whether is came from the Loxone binding
  * Send the whole exception description, including stack trace

## Detailed logs
  * Before your issue occurs or is reproduced, log in to [Karaf console](http://docs.openhab.org/administration/console.html) and set higher logging level for the binding: `log:set DEBUG org.openhab.binding.loxone`
  * Reproduce your issue and consult log files `/var/log/openhab2/*`
  * Repeat the same, but with TRACE instead of DEBUG - this will produce more detailed traces, so to properly triage the problem we will sometimes need to look at both DEBUG and TRACE levels.
  * Send the portions of the log that contain information related to Loxone (or whole content of the log, if you don't mind). You may want to take a look and them before sending and remove any sensitive personal information, which might have got there (like passwords).
  * Don't forget to return logging level to INFO, or your log will be full of trash.

## Miniserver configuration
  * Download and send me your Miniserver configuration file: `<miniserver>/data/loxapp3.json`. I will be able to replay it locally and debug problems related to processing the configuration.
  * You may edit the file and remove any sensitive information, like contact information, but please use plain text editor like emacs, vi, nano, so it does not break the integrity of the file format.

