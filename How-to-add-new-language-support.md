In order to add new language support you should consider followings:

1. Plugin configuration language support:
You should add corresponding language locale in `config.xml` file to support plugin configuration internationalization. Translated content should be added to by using lang="" attribute on title, label and helptext tags.

2. Plugin translatable entities language support:
These include DB entities added during plugin install using following Installer classes:
- Custom Field Installer: You should see `label` key within structure (associative array) of entities to be stored in DB. New language's locale should be used here along with other already added locales.
- Payment Method Installer: This installer uses separated classes for each of the payment method to be installed. So navigate to the `PaymentMethod` folder to add new locale to all Payment Method classes with their corresponding name. Look for `$translations` variable and add locale related translations. 

3. Storefront and administration language support:
All language strings are located in corresponding snippet files for both storefron and administration parts. You should add additional snippet file with properly structured locale name in following paths:
- storefront: `/Resources/snippet`
- administration: `/Resources/app/administration/src/snippet`