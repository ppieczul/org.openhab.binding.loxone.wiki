* Copy `org.openhab.binding.loxone-<version>.jar` to OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
* Restart openhab service: `sudo service openhab2 restart`
* See log file for missing dependencies: `cat /var/log/openhab2/openhab.log`
* If needed, find and add missing jar libraries to OpenHAB addons directory and repeat service restart. I checked installation on Ubuntu 16.04.2 LTS with OpenHAB 2.1.0 from apt repo and the only missing library was `org.eclipse.smarthome.io.transport.upnp...jar`. This jar is attached to the release.
* If binding was successfully installed, you should be able to see it in OpenHAB GUI (for example in `PaperUI` go to `Configuration->Bindings`)
