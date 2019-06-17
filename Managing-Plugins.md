# Composer
The project is using [Composer](https://getcomposer.org/) to manage WordPress plugins and themes. This allows integration with multiple repositories without the need for complex git submodules. To prevent Composer getting out of sync, the plugin management interface in the WP admin has been disabled so that plugins can only be added and updated through Composer.

## Updating Plugins
For most plugins it is enough to just run `composer update` to perform the update. There are several plugins being pulled from various repositories that target a specific commit (this was done so that a specific version of a plugin would be pulled). For these plugins, you must point to the master branch (or whichever commit you want to update to) in the `composer.json` file before running `composer update`.

_Note: When on the production site, instead of running `composer update` run `./update.sh` in the root project directory (the same directory that `composer.json` is located). `update.sh` will handle the appropriate PHP config for the server._

## Adding / Removing Plugins
To add or remove a plugin, create / remove the reference in the `require` block in `composer.json`. If this plugin is a repository then add / remove the corresponding definition in the `repositories` block.