#Update Notifications

EconomyLite will automatically query GitHub each time the server starts and check for the latest update. A message will be displayed in the console if one is found. Also, if a player has the permission `econ.admin.updates`, they will be notified each time they log in if a new EconomyLite version is available. A change list will also be displayed. This feature will **never** download any file to your system.

If you wish to disable the update notifications feature, open the config file found in `config/EconomyLite/config.conf` and set `Update-Notifications` to `disabled`. 