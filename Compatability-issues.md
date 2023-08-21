We are constantly testing our plugin with various popular plugins to identify any compatability issues that may arise.

Currently, parts of our plugin does not function well with:

- 3-step checkout plugin: https://store.shopware.com/en/3-step-checkout.html

Reason is due to 3-step-checkout plugin reconstructing and handling the standard checkout page of Shopware 6. Because of this, we can not render IBAN collection fields for payments for SEPA Direct Debit B2C and SEPA Direct Debit B2B payment methods.
