* Remove any previous installations of the Loxone binding. Openhab seems to be able to cache bindings, so you really need to do is the following:
    * Remove all `org.openhab.binding.loxone-*.jar` files from OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
    * Login to Karaf console as explained [here](http://docs.openhab.org/administration/console.html)
    * List bindings by entering command `bundle:list`, locate `Loxone Binding`, there may be more than one instance
    * Remove all `Loxone Binding` installations: `bundle:uninstall <ID>`
    * If you fail to do it, it may happen that OpenHAB will start one of previous installations
* Copy `org.openhab.binding.loxone-<version>.jar` to OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
* Restart openhab service: `sudo service openhab2 restart`
* See log file for missing dependencies: `cat /var/log/openhab2/openhab.log`
* If needed, find and add missing jar libraries to OpenHAB addons directory and repeat service restart. I checked installation on Ubuntu 16.04.2 LTS with OpenHAB 2.1.0 from apt repo and the only missing library was `org.eclipse.smarthome.io.transport.upnp...jar`. This jar is attached to the release.
* If binding was successfully installed, you should be able to see it in OpenHAB GUI (for example in `PaperUI` go to `Configuration->Bindings`)
