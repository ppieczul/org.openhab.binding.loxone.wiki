## If you don't have OpenHAB installation or are not familiar with it
  * Please take a look at [docs.openhab.org](http://docs.openhab.org/) and read [introduction](http://docs.openhab.org/introduction.html) and [tutorials for beginners](http://docs.openhab.org/tutorials/beginner/index.html).
  * Please follow [OpenHAB installation instructions](http://docs.openhab.org/installation/index.html) to setup OpenHAB 2
## If you update from a previous Loxone binding version
You should first remove any previous installations of the Loxone binding: 
  * Remove all `org.openhab.binding.loxone-*.jar` files from OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
  * Login to Karaf console as explained [here](http://docs.openhab.org/administration/console.html)
    * List bindings: `bundle:list`, locate all remaining instances of `Loxone Binding`
    * Remove them: `bundle:uninstall <ID>`
## Loxone binding installation steps
  * Open the [latest Loxone binding release page](https://github.com/ppieczul/org.openhab.binding.loxone/releases/latest) on github
  * Copy `org.openhab.binding.loxone-<version>.jar` and `org.eclipse.smarthome.io.transport.upnp...jar` to OpenHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
  * Depending on the OS, you may need to change the owner of the copied files. On Ubuntu OpenHAB files belong to user openhab group openhab, so in this case it is needed to run `sudo chown openhab:openhab /usr/share/openhab2/addons/<copied-jar-files>`. It really depends on a particular installation, so please check who owns OpenHAB files and adjust accordingly.
  * Removing of previous installations followed by copying of the new files should make the new binding loaded automatically. You should be able to see it in [Karaf console](http://docs.openhab.org/administration/console.html) by listing bundles (`bundle:list`) and in OpenHAB UI (for example in `PaperUI` go to `Configuration->Bindings`)
  * If this is not the case, please check for missing dependencies (see log file: `cat /var/log/openhab2/openhab.log`)
    * If needed, find and add any missing jar libraries to the OpenHAB addons directory and repeat installation.
  * If you still have problems with starting the binding, try restarting openHAB service (e.g. `sudo service openhab2 restart`)
