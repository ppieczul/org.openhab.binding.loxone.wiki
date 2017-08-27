___
## IMPORTANT NOTE

Loxone binding has been upstreamed and now [is part](https://github.com/openhab/openhab2-addons/tree/master/addons/binding/org.openhab.binding.loxone) of the openHAB 2.2.x stream.

2.2.x stream is currently the development mainstream of openHAB that is targeted at the next future release of openHAB. You can download it following the instructions for the "Snapshot Release" on [Linux Installation](http://docs.openhab.org/installation/linux.html) page.

Upstreamed version is based on the [2.2.0-3 release](https://github.com/ppieczul/org.openhab.binding.loxone/releases/tag/2.2.0-3), but has one limitation comparing to the 2.2.0-3 version: 

  * Lighting controllers and radio buttons do not have automatically populated scene and button selection labels to the channel options. In the UI, a drop down list of selectable values will not be available. All commands for the channels of these blocks should work fine. If selection labels are important, user has to define them manually in the sitemap. This limitation is due to the need for redesign of parts of the openHAB to support this feature in a proper way.

Binding development on this site will be continued in order to provide most recent changes for testing, before they are absorbed by the openHAB distribution.
___

## If you don't have openHAB installation or are not familiar with it
  * Please take a look at [docs.openhab.org](http://docs.openhab.org/) and read [introduction](http://docs.openhab.org/introduction.html) and [tutorials for beginners](http://docs.openhab.org/tutorials/beginner/index.html).
  * Please follow [openHAB installation instructions](http://docs.openhab.org/installation/index.html) to setup openHAB 2
## If you update from a previous Loxone binding version
You should first remove any previous installations of the Loxone binding: 
  * Remove all `org.openhab.binding.loxone-*.jar` files from openHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
  * Login to Karaf console as explained [here](http://docs.openhab.org/administration/console.html)
    * List bindings: `bundle:list`, locate all remaining instances of `Loxone Binding`
    * Remove them: `bundle:uninstall <ID>`
## Loxone binding installation steps
  * Open the [latest Loxone binding release page](https://github.com/ppieczul/org.openhab.binding.loxone/releases/latest) on github
  * Copy `org.openhab.binding.loxone-<version>.jar` and `org.eclipse.smarthome.io.transport.upnp...jar` to openHAB addons directory, on Linux this is `/usr/share/openhab2/addons`
  * Depending on the OS, you may need to change the owner of the copied files. On Ubuntu openHAB files belong to user openhab group openhab, so in this case it is needed to run `sudo chown openhab:openhab /usr/share/openhab2/addons/<copied-jar-files>`. It really depends on a particular installation, so please check who owns openHAB files and adjust accordingly.
  * Removal of previous installations followed by copying of the new files should make the new binding loaded automatically. You should be able to see it in [Karaf console](http://docs.openhab.org/administration/console.html) by listing bundles (`bundle:list`) and in openHAB UI (for example in `PaperUI` go to `Configuration->Bindings`)
  * If this is not the case, please check for missing dependencies (see log file: `cat /var/log/openhab2/openhab.log`)
    * If needed, find and add any missing jar libraries to the openHAB addons directory and repeat installation.
  * If you still have problems with starting the binding, try restarting openHAB service (e.g. `sudo service openhab2 restart`)
