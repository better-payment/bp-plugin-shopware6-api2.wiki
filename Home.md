## Plugin Base Class
The plugin development documentation and tutorials for Shopware 6 emphasize that the starting point of plugin development is this class, which has different methods for each of the corresponding plugin lifecycle scenarios: `install`, `update`, `uninstall`, `activate`, `deactivate`.

We have chosen to use the dedicated **Installer class** approach, which allows for the installation of various components and behavior during respective plugin lifecycle events. Each installer may have its own lifecycle methods implemented. Our plugin currently includes the following installers:
* [Payment Method Installer](https://github.com/better-payment/bp-plugin-shopware6-api2/wiki/Payment-Method-Installer)
* Custom Field Installer
* Rule Installer

The purpose of these methods is to generate new database entries to fulfill the requirements of the plugin. These entries can be updated when required. To facilitate this, we use hard-coded unique hex UUIDs for the primary keys. This makes it easier to use the `upsert` method of the `EntityRepositoryInterface` for any necessary updates.
## Webhook
## Event Subscribers
## Util (Helper) classes
## Dependency Injection
## Resources folder
## Administration view(s)
## Translation: administration, storefront, DB labels
## Config (config.xml)
## Whitelabels
## Composer file (composer.json)
## HOW TOs
## Helpful links