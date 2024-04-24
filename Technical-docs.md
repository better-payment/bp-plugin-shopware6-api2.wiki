
If you are new to Shopware plugin development, information below can be helpful for you to get up and running with improving, fixing existing features or building new ones.

## Plugin Base Class

The plugin development documentation and tutorials for Shopware 6 emphasize that the starting point of plugin development is this class, which has different methods for each of the corresponding plugin lifecycle scenarios: `install`, `update`, `uninstall`, `activate`, `deactivate`.

We have chosen to use the dedicated installer class approach, which allows for the installation of various components and behavior during respective plugin lifecycle events. Each installer may have its own lifecycle methods implemented. Our plugin currently includes the following installers:

* [Payment Method Installer](https://github.com/better-payment/bp-plugin-shopware6-api2/wiki#payment-method-installer)
* [Custom Field Installer](https://github.com/better-payment/bp-plugin-shopware6-api2/wiki#custom-field-installer)
* [Rule Installer](https://github.com/better-payment/bp-plugin-shopware6-api2/wiki#rule-installer)

The purpose of these methods is to generate new database entries to fulfill the requirements of the plugin. These entries can be updated when required. To facilitate this, we use hard-coded unique hex UUIDs for the primary keys. This makes it easier to use the `upsert` method of the `EntityRepositoryInterface` for any necessary updates.


## Payment Method Installer
This installer is responsible for the main purpose of this plugin – adding new payment methods. For each of the supported payment methods there is related class in the name of that payment method. These classes are located under `PaymentMethod` folder. An abstract class named `PaymentMethod.php` is created to be extended by these classes. It has following properties to be set in each of the (child) classes:

* `id` – Uniquely generated hex UUID to be PK of the payment method.
* `handler` – Associated Payment Method Handler class which is either `Asynchronous` or `Synchronous`. This is where we start to implement what will happen when corresponding payment method is selected in checkout page. Depending on payment method’s behavior, handler class needs to implement `AsynchronousPaymentHandlerInterface` or `SynchronousPaymentHandlerInterface`. Detailed explanation can be found on SW 6 plugin development documentation.
* `name` – Name of the payment method to be shown to both shop owner (admin) and storefront customer. 
* `shortname` – Used in Better Payment REST API requests as value of payment_type parameter. It will be stored in `customfields` column of `payment_method_translation` table to be retrieved on demand. 
* `translations` – currently we are adding payment method info in following languages with their corresponding locale keys: German (de-DE), English (en-GB). If it is required to support other languages, new keys with translations can be added here. 

## Custom Field Installer

In SW6 custom fields are combined into custom field sets. Currently we have only `Customer` custom field set that contains `gender` info to be used for risk checks, if activated. Data structure for both custom field sets and custom fields is mentioned in SW6 documentation. This installer currently has only `install` lifecycle method implemented, others can be added later if required.

## Rule Installer

This is used for restricting payment method for being whether B2C or B2B type. Data structure is determined by SW6 documentation. This installer currently has only `install` lifecycle method implemented, others can be added later if required.

## Webhook

`Controller/WebhookController.php` class is responsible for handling payment status update postback requests received from Better Payment. The URI `/api/betterpayment/webhook` is reserved for this purpose which is passed as `postback_url` parameter in payment request to API. 

Requests made to this endpoint is validated by checksum verification before updating payment status of the order in Shopware. Then `PaymentStatusMapper` helper class takes the rest of the job which is explained in **Utils**.

## Event Subscribers

Some of the functionalities of the plugin are implemented using Event Subscribers. These include both Storefront and Administration functionalities. 

Storefront functionalities are:

* Showing additional form fields for specific payment method during payment process (for example: SEPADirectDebit, SEPADirectDebitB2B, Invoice, InvoiceB2B). This is implemented by CheckoutConfirmEventSubscriber class.  

* Showing some instructions for specific payment method after payment process completed (for example: Invoice, InvoiceB2B). This is implemented by CheckoutFinishEventSubscriber class.  

* Passing custom fields data from registration/profile page of customers to be stored in DB (for example: gender). This is implemented by MappingRegisterCustomer event subscriber class.


Administration functionalities are:

* Setting some system configuration flags after plugin install (for example: showPhoneNumberField, showAccountTypeSelection). This is implemented by PluginPostActivateEventSubscriber class.

* Setting some system configuration flags depending on current values of plugin configuration options (for example: showBirthdayField, making gender field required in registration/profile pages). This is implemented by  PluginConfigChangedEventSubscriber class.

* Sending automatic capture request when shop owner creates/sends an invoice document. This is implemented by OrderInvoiceDocumentCreatedEventSubscriber class.

> Some of the Event Subscribers' logic are dependent on plugin configuration options. In order to add new Event Subscriber, it is only required to detect correct event. To see list of events and how to find them you can refer to the Shopware developer documentation. 


## Utils

These are the independent helper classes which is used in various functionalities of plugin. Currently we have 4 helper classes:

1. `BetterPaymentClient.php` - this class helps us to generate parameters and send Better Payment API request as required.
2. `ConfigReader.php` - this class uses `SystemConfigService` to fetch plugin configuration values during runtime.
3. `OrderParametersReader.php` - this class extracts order parameters from Shopware order transaction which are requried and/or optional for `/rest/payment` endpoint of Better Payment API. 
4. `PaymentStatusMapper.php` - this class basically converts Better Payment payment transaction statuses to internal Shopware payment statuses.

## Resources folder

You can look for this folder's structure and their corresponding details more in depth from Shopware developer documentation. Few notes on the folder structure:

* `app/administration`: components that are used to add/extend functionilties of administration part of Shopware 6 in Vue.js (for example: refund, capture)
* `data`: json data of whitelabels
* `public`: this directory is used to store publicly accessible files like JavaScript, CSS, or image assets. These files can be referenced and loaded directly by the browser. Vue.js components built by us are located here. You can look for how to build administration views in Shopware 6 documentation.
* `snippet`: this directory is used to store translation files for internationalization. It contains subdirectories for each supported locale, and within each locale directory, there are files with translation key-value pairs.
* `views`: this directory contains the template files used to render and/or extend frontend views. These template files are usually written in Twig, the template engine used by Shopware 6. It has mandatory `storefront` folder, which should have exactly same file/folder structure as in Shopware's core storefront. Aditionally, we have created custom folder named `betterpayment` which contains Twig templates, that are used/included in components of storefront folder. Again better to check Shopware 6 developer documentation for how to extend storefront views. 

## Internationalization

When it comes to internationalization in Shopware 6 plugin, there are three key areas to consider: database labels for entities, storefront snippets, and admin snippets. Each of these areas requires specific approaches for proper internationalization.

#### 1. Database Labels for Entities

- In Shopware 6, entities can have translatable properties, allowing you to store different values for different locales.
- To enable translatable properties for an entity, you need to define the properties as translatable in the associated entity definition (e.g., using the `translated` property - label/locale in the entity definition file).
- Once translatable properties are defined, you can access and set their values for different locales using the appropriate translation methods.

#### 2. Storefront Snippets

- Storefront snippets are used to translate text strings displayed in the storefront.
- You can define snippets in JSON files within the `Resources/snippet` directory of the plugin.
- Each snippet folder/file represents a specific locale and contains key-value pairs for translations.
- Snippet keys are used in your templates or PHP code, and Shopware automatically resolves them to the corresponding translation based on the active locale.
- To use a snippet, you can access it using the `|trans` filter in Twig templates.

#### 3. Admin Snippets

- Admin snippets are used to translate text strings displayed in the Shopware administration area.
- Admin snippets are defined in JSON files within the `Resources/app/administration/src/snippet` directory of your plugin.
- Similar to storefront snippets, admin snippets also use key-value pairs for translations.
- Admin snippets should be organized in a proper way based on the administration module or component they belong to. We chose to store them in single file, but separate using module/component keys in json file.
- To use an admin snippet, you can access it using the `tc` (translation component) filter in Vue.js templates or the `$tc` method in JavaScript code.

In both storefront and admin snippets, you can handle placeholders, variables, and pluralization by utilizing the appropriate features provided by the translation engine.

Remember to properly organize and structure your snippet files, keeping them segregated by locale (storefront or administration) to ensure clarity and maintainability.

By effectively leveraging translatable properties, storefront snippets, and admin snippets, you can achieve comprehensive internationalization support in your Shopware 6 plugin, making it accessible and usable for users across different locales and languages.


## Plugin Configuration
Apart from base and keys section, we have specific section for each of the Payment Method where configuration needs to be done. `config.xml` is the place to define these config options as provided in documentation. The configuration values entered by the shop owner are stored in the database and can be accessed by the plugin at runtime. Language support can be be added here by using `lang="de-DE"` attribute on title, label and helptext tags.  

Unique key for each of the plugin configuration is added using `<name>` tag. We have specific helper class called `ConfigReader` which is implemented in order to fetch config values set by shop owner. That's why we are required to add this configuration key name to this class as constant variables. 

## Whitelabels

Whitelabel partners and their respective configurations are stored in `Resources/data/whitelabels.json` file. List of whitelabels are added in `Resources/config/config.xml` file to be chosen by shop owner (admin) when configuring the plugin.

Currently only api_url parameter from .json file is used along with API keys which also added in plugin config. Later on, reference to corresponding whitelabel’s dashboard can be provided somewhere in admin panel of Shopware via dash_url parameter from the .json file.

## Composer file

The `composer.json` file is an essential part of a Shopware 6 plugin. It is used to manage the dependencies and define the metadata of the plugin. Here's a brief overview of the key aspects of the `composer.json` file in a Shopware 6 plugin:

1. Package Name and Version:
   * The `name` field specifies the unique name of the plugin package. It typically follows the format `vendor-name/plugin-name`.
   * The `version` field denotes the version of the plugin.

2. Autoload Configuration:
   * The `autoload` section is used to specify the autoloading mechanism for the plugin's PHP classes.
   * The `psr-4` key maps the namespace prefix to the corresponding source directory. This allows Shopware to autoload the plugin's classes.

3. Plugin Metadata:
   * The `extra` section is used to provide additional metadata about the plugin.
   * The `shopware-plugin-class` key specifies the fully qualified class name of the plugin's main class.
   * The `label` key defines the human-readable label or name of the plugin.

4. Dependencies:
   * The `require` section lists the dependencies required by the plugin. These can be other Shopware 6 plugins or external libraries.
   * The `composer/installers` package is typically included as a dependency to ensure the correct installation path for the plugin within the Shopware installation.

The `composer.json` file plays a crucial role in managing the dependencies, autoloading, and metadata of a Shopware 6 plugin. It enables easy installation, dependency resolution, and integration of the plugin into the Shopware system.

## FAQ

### How to add a new language?

In order to add new language, you should consider followings:

1. **Plugin configuration language support:**
You should add corresponding language locale in `config.xml` file to support plugin configuration internationalization. Translated content should be added to by using lang="" attribute on title, label and helptext tags.

2. **Plugin translatable entities language support:**
These include DB entities added during plugin install using following Installer classes:

* Custom Field Installer: You should see `label` key within structure (associative array) of entities to be stored in DB. New language's locale should be used here along with other already added locales.
* Payment Method Installer: This installer uses separated classes for each of the payment method to be installed. So navigate to the `PaymentMethod` folder to add new locale to all Payment Method classes with their corresponding name. Look for `$translations` variable and add locale related translations. 

3. **Storefront and administration language support:**
All language strings are located in corresponding snippet files for both storefron and administration parts. You should add additional snippet file with properly structured locale name in following paths:

* Storefront: `/Resources/snippet`
* Administration: `/Resources/app/administration/src/snippet`

### How to add a new payment method?


1. Does this payment method require specific configuration options? If so, please refer to this(how to add new config option) section to add configuration options for this payment method.

2. Does this payment method require specific views before and/or after checkout page? If so, please refer to this(event subscribers/extended views) section to add views as required.

3. Create a new payment method handler class in `PaymentHandler` folder. Depending on which type of payment method is it in Better Payment system, it should implement either `AsynchronousPaymentHandlerInterface` or `SynchronousPaymentHandlerInterface`. You can check Shopware 6 developer documentation for details in this. Also you can check already added payment methods for each type.

4. It is also required to register this PaymentHandler class in `services.xml` with either `shopware.payment.method.async` or `shopware.payment.method.sync` tag
```xml
<service id="BetterPayment\PaymentHandler\CreditCardHandler">
    ...

    <tag name="shopware.payment.method.async" />
</service>
```

5. Create a new payment method class in `PaymentMethod` folder. It should extend abstract `PaymentMethod.php` class, which should have following class structure taken from Credit Card payment method:

```php
<?php declare(strict_types=1);

namespace BetterPayment\PaymentMethod;

use BetterPayment\PaymentHandler\CreditCardHandler;

class CreditCard extends PaymentMethod
{
    public const UUID = '818126dcd4e14c3ca658e935d032f73b';
    public const SHORTNAME = 'cc';

    protected string $id = self::UUID;
    protected string $handler = CreditCardHandler::class;
    protected string $name = 'Credit Card';
    protected string $shortname = self::SHORTNAME;
    protected string $description = '';
    protected string $icon = '';
    protected array $translations = [
        'de-DE' => [
            'name' => 'Kreditkarte',
            'description' => '',
            'customFields' => [
                'shortname' => self::SHORTNAME
            ]
        ],
        'en-GB' => [
            'name' => 'Credit Card',
            'description' => '',
            'customFields' => [
                'shortname' => self::SHORTNAME
            ]
        ],
    ];
}
```

Explanation for some data variables:  

* `UUID` is uniquely generated and hard coded ID for this payment method to be stored in DB.
* `SHORTNAME` is the key of payment method in Better Payment API.
* `$handler` is the newly created payment method handler class in STEP 3.
* Other details should be kept and filled with proper data specific to new payment method.

6. Class name from STEP 4 should be added to list of payment methods in `PaymentMethodInstaller.php` class:  

```php
public const PAYMENT_METHODS = [
        CreditCard::class,
        Paydirekt::class,
        Sofort::class,
        Paypal::class,
        SEPADirectDebit::class,
        SEPADirectDebitB2B::class,
        Invoice::class,
        InvoiceB2B::class
    ];
```

7. Finally, go and add payment method specific refund card info to snippet (lang) files under `betterpayment.refund.labels.paymentMethodsInfo` key and utilize it in refund card html file:
* admin snippets: `src/Resources/app/administration/src/snippet`
* refund card html file: `src/Resources/app/administration/src/refund/refund-card.html.twig`

> Don't forget to build administration js files, after making any changes in administration part.
> ```bash
> bin/build-administration.sh
> ```

### How to add a new whitelabel?

1. `src/Resources/data/whitelabels.json` - Pay attention to previously added json data, need to add new data with same structure. First key of the json data is shortname for the whitelabel. Better Payment tech team can provide you this value.

```json
"new_whitelabel": {
  "test": {
    "api_url": "https://testapi.new_whitelabel.de",
    "dash_url": "https://testdashboard.new_whitelabel.de"
  },
  "production": {
    "api_url": "https://api.new_whitelabel.de",
    "dash_url": "https://dashboard.new_whitelabel.de"
  }
}
```

2. `src/Resources/config/config.xml` - That shortname from json data is required to be added here as drop-down value. Look for `<name>whiteLabel</name>` config name. This is single select input element, where options are list of whitelabels. So add new whitelabel option here to enable it to be choses by shop owner who is merchant of this whitelabel.  

```xml
<option>
    <id>new_whitelabel</id>
    <name>New whitelabel</name>
</option>
```

### How to add a new plugin configuration option?

The `config.xml` file in a Shopware 6 plugin is responsible for defining and managing the configuration settings of the plugin. It allows you to specify various configuration options that can be customized by the shop owner through the administration interface.

In the `config.xml` file, you can define configuration fields such as text inputs, checkboxes, select dropdowns, and more. Each field can have a unique name, label, default value, and additional attributes. These fields represent the settings that shop owners can modify to customize the behavior or appearance of the plugin.

The configuration values entered by the shop owner are stored in the database and can be accessed by the plugin at runtime. This allows the plugin to dynamically adjust its behavior based on the configured settings.

By utilizing the `config.xml` file, you can provide a user-friendly and customizable experience for shop owners, allowing them to tailor the plugin to their specific needs and preferences.

In order to add new configuration option, we need to add new key name within `<name>` tag besides other options to as described in developer documentation to `config.xml` file. Then this key needs to be added to `ConfigReader.php` helper class as a constant string. This is not hard requirement from plugin development itself. This is the approach we applied for ourselves, in order to fetch this config value during runtime using this helper class and its constant variables. 

> If in `config.xml` file we have something like `<name>invoiceB2BRiskCheckAgreement</name>`, then we are required to add `public const INVOICE_B2B_RISK_CHECK_AGREEMENT = 'invoiceB2BRiskCheckAgreement';` to `ConfigReader.php` file.

Also, do not forget to add language support where necessary using the same tag, but with `lang=""` attribute.

## References

* [Shopware 6 developer documentation](https://developer.shopware.com/docs/)
* [Shopware 6 developer tutorial(s)](https://academy.shopware.com/collections)
* [Vue JS component library](https://academy.shopware.com/collections)

## Additional Resources

If you are contributor, we provide a test shop access. Please, reach out to Better Payment to get access to a test shop.
