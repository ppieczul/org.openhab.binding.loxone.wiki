# Adding Loxone Miniserver Thing
1. Open [PaperUI](http://docs.openhab.org/addons/uis/paper/readme.html)
2. Go to `Inbox` and see if there already is your Loxone Miniserver discovered. If yes, skip to the next section.
3. Go to `Configuration->Things` and press `"+"` to add a new thing, then select `Loxone Binding`
    1. Loxone Miniservers visible on the local network should be discovered and listed
    2. If it does not happen, it is possible that they were already discovered and placed in the `Inbox` - please double check
    3. If you still can't find your Miniserver, try to add it manually
# Configuring user name and password
1. A discovered and added Miniserver needs setting up credentials to become functional. A Miniserver without completed setup will show `Uninitialized` status.
2. Go to `Configuration->Things` and select your Miniserver
    1. Enter user name and password in the `Miniserver settings` section
    2. Check thing name and location and update them to your preference
        * Location is populated automatically only on the first run, it will not be reverted once you change it
    3. Here you can also change host address and port number in case there is such need in the future
3. Push checkmark sign to confirm your changes
    1. If everything is fine, you should see your Miniserver going to `ONLINE` status
    2. If something went wrong, Miniserver status will be `OFFLINE` and there should be detailed reason displayed next to it

