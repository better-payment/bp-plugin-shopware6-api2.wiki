## Plugin Base Class
The plugin development documentation and tutorials for Shopware 6 emphasize that the starting point of plugin development is this class, which has different methods for each of the corresponding plugin lifecycle scenarios: `install`, `update`, `uninstall`, `activate`, `deactivate`.

We have chosen to use the dedicated **Installer class** approach, which allows for the installation of various components and behavior during respective plugin lifecycle events. Each installer may have its own lifecycle methods implemented. Our plugin currently includes the following installers:
* [Payment Method Installer](https://github.com/better-payment/bp-plugin-shopware6-api2/wiki/Payment-Method-Installer)
* Custom Field Installer
* Rule Installer

The purpose of these methods is to generate new database entries to fulfill the requirements of the plugin. These entries can be updated when required. To facilitate this, we use hard-coded unique hex UUIDs for the primary keys. This makes it easier to use the `upsert` method of the `EntityRepositoryInterface` for any necessary updates.


## Payment Method Installer
This installer is responsible for the main purpose of this plugin – adding new payment methods. For each of the supported payment methods there is related class in the name of that payment method. These classes are located under PaymentMethod folder. An abstract class named PaymentMethod.php is created to be extended by these classes. It has following properties to be set in each of the (child) classes:


## Webhook
`Controller/WebhookController.php` class is responsible for handling payment status update postback requests received from Better Payment. The URI `/api/betterpayment/webhook` is reserved for this purpose which is passed as `postback_url` parameter in payment request to API. 

Requests made to this endpoint is validated by checksum verification before updating payment status of the order in Shopware. Then [PaymentStatusMapper]() helper class takes the rest of the job which is explained in [Util (Helper) classes]() section. 

Note the line added to `routes.xml` file for activating routing in all Controller classes inside the Controller folder. Check SW6 plugin development documentation for more details about Controllers and routing.

## Event Subscribers
## Util (Helper) classes


## Dependency Injection
Few words about it. Nothing special is done apart from official SW6 plugin documentation. All definitions are collected in `Resources/config/services.xml` file. 


## Resources folder
## Administration view(s)
## Translation: administration, storefront, DB labels
## Config (config.xml)


## Whitelabels
Whitelabel support is configured by help of `Resources/data/whitelabels.json` file. List of whitelabels are added in `Resources/config/config.xml` file to be chosen by shop owner (admin) during plugin configuration. 

Currently only api_url parameter from .json file is used along with API keys which also added in plugin config. Later on, reference to corresponding whitelabel’s dashboard can be provided somewhere in admin panel of Shopware via dash_url parameter from the .json file. 


## Composer file (composer.json)


## HOW TOs
* How to add new language support?
* How to add new payment method?
* How to add new whitelabel?
* How to add new plugin configuration


## Helpful links
* Shopware 6 developer documentation
* Shopware 6 developer tutorial(s)
* Vue JS component library