## Downloading
Purchase a copy and download the latest version [here](https://).

## Dependencies
CrashClaim requires our payment library CrashPayment to be installed alongside to bridge the compatibility gap between Vault and other modern payment APIs.

Download the latest version [here](https://).

## Adding to your server
Place both of the downloaded plugins files inside of your servers `plugins` folder and restart/start the server. 
It should be noted that this plugin does not support the ability to be reloaded using /reload or other plugins that offer similar functionality. 

If you are planning on migrating claim data from other supported claiming plugins keep your original plugin installed for now.

## Migrating Data
Migration of data is simple. Make sure the plugin that you are migrating data from is installed and enabled.

1. Run `/migratedata` from in-game or in console, make sure you have the correct permission node if you are executing it from in-game as it differs from any other command. 
2. A list of adapters and their availability should have been listed. Chose the adapter identifier you are migrating from by executing `/migratedata select [adapter]`.
3. Backup all of the data involved before continuing.
4. Execute `/migratedata confirm` to confirm and start the migration, or `/migratedata cancel` to abort.
5. When the migration has finished check the console for any errors and uninstall the plugin you have just migrated from, it is recommended to do a full restart of the server after migration.