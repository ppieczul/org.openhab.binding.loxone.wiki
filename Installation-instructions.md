* If you install Loxone binding for the first time, you may skip this point. If you update existing installation to a new version, please remove any previous installations of the Loxone binding. Openhab seems to be able to cache bindings, so you really need to do the following:
    * Remove all `org.openhab.binding.loxone-*.jar` files from OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
    * Login to Karaf console as explained [here](http://docs.openhab.org/administration/console.html)
    * List bindings by entering command `bundle:list`, locate `Loxone Binding`, there may be more than one instance
    * Remove all `Loxone Binding` installations: `bundle:uninstall <ID>`
    * If you fail to do it, it may happen that OpenHAB will start one of previous installations
* Copy `org.openhab.binding.loxone-<version>.jar` to OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
* Depending on the OS, you may need to change the owner of the copied files. On Ubuntu OpenHAB files belong to user openhab group openhab, so in this case it is needed to run `sudo chown openhab:openhab /usr/share/openhab2/addons/<copied-jar-files>`. It really depends on a particular installation, so please check who owns OpenHAB files and adjust accordingly.
* This should make the new binding loaded automatically, and you should be able to see it in Karaf console by listing bundles as described above, and in OpenHAB GUI (for example in `PaperUI` go to `Configuration->Bindings`)
* If this is not the case, please check for missing dependencies (see log file: `cat /var/log/openhab2/openhab.log`)
    * If needed, find and add missing jar libraries to the OpenHAB addons directory and repeat service restart. I checked installation on Ubuntu 16.04.2 LTS with OpenHAB 2.1.0 from apt repo and the only missing library was `org.eclipse.smarthome.io.transport.upnp...jar`. This jar is attached to the release.
* If you still have problems with starting the binding, try restarting openHAB service (e.g. `sudo service openhab2 restart`)
