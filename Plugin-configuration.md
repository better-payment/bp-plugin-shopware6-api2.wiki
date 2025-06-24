Once you have activated the plugin, it is time for configuration. To access the plugin's configuration options, simply click on the "Configure" button, which can be found under "Extensions" --> "Better Payment" plugin.

<img width="847" alt="Screenshot 2023-08-22 at 16 54 52" src="https://github.com/better-payment/bp-plugin-shopware6-api2/assets/16888495/95c37238-0bcc-4752-8f82-149684fc2eab">

## Configuration Options

To help you make the most of these settings, we have provided a detailed explanation below. You can also find this information for each configuration option under its associated help text icon.

### Base Configuration

|Config|Default|Description|
|---|---|---|
|Environment|Test|Select test for testing purposes. Use production only for your live shops|

### Test Credential Configuration

|Config|Default|Description|
|---|---|---|
|API URL|https://testapi.betterpayment.de|You can find your test API URL in the test dashboard of the payment provider|
|API KEY||You can find your test API key in the test dashboard of the payment provider|
|OUTGOING KEY||You can find your test OUTGOING key in the test dashboard of the payment provider|
|INCOMING KEY||You can find your test INCOMING key in the test dashboard of the payment provider|

### Production Credential Configuration

|Config|Default|Description|
|---|---|---|
|API URL|https://api.betterpayment.de|You can find your production API URL in the production dashboard of the payment provider|
|API KEY||You can find your production API key in the production dashboard of the payment provider|
|OUTGOING KEY||You can find your production OUTGOING key in the production dashboard of the payment provider|
|INCOMING KEY||You can find your production INCOMING key in the production dashboard of the payment provider|

### SEPA Direct Debit Configuration

|Config|Default|Description|
|---|---|---|
|Creditor ID||You need to provide a valid Creditor ID, to be shown in mandate agreement on the checkout page|
|Company Name||You need to provide Company Name, to be shown in the mandate reference agreement on the checkout page|
|Collect date of birth|OFF|If you have configured risk checks with the payment provider, it may require a date of birth from your customers|
|Creditor gender information|OFF|If you have configured risk checks with the payment provider, it may require gender from your customers|
|Require customers agree to risk check processing|OFF|If you turn this flag on, we will require the customer to agree to the risk check processing in the checkout page. Without agreement, payments will not go through. You can turn this field off, in case you provide it as part of your terms and conditions|

### SEPA Direct Debit B2B Configuration

|Config|Default|Description|
|---|---|---|
|Creditor ID||You need to provide a valid Creditor ID, to be shown in mandate agreement on the checkout page|
|Company Name||You need to provide Company Name, to be shown in the mandate reference agreement on the checkout page|
|Require customers agree to risk check processing|OFF|If you turn this flag on, we will require the customer to agree to the risk check processing in the checkout page. Without agreement, payments will not go through. You can turn this field off, in case you provide it as part of your terms and conditions|

### Invoice Configuration

|Config|Default|Description|
|---|---|---|
|Display payment instruction to the customer|OFF|When activated, we will be instructing the customer that they should send ORDER_ID as a reference with the amount due to the given bank account below|
|IBAN(optional)||Required if the setting above is ON|
|BIC(optional)||Required if the setting above is ON|
|Collect date of birth|OFF|If you have configured risk checks with the payment provider, it may require a date of birth from your customers|
|Creditor gender information|OFF|If you have configured risk checks with the payment provider, it may require gender from your customers|
|Require customers agree to risk check processing|OFF|If you turn this flag on, we will require the customer to agree to the risk check processing in the checkout page. Without agreement, payments will not go through. You can turn this field off, in case you provide it as part of your terms and conditions|
| Automatically capture transaction when order invoice document is sent |OFF|When order's invoice document is sent, plugin will automatically capture the order's transaction in API. You can also capture transactions manually, by turning this flag off.|

### Invoice B2B Configuration

|Config|Default|Description|
|---|---|---|
|Display payment instruction to the customer|OFF|When activated, we will be instructing the customer that they should send ORDER_ID as a reference with the amount due to the given bank account below|
|IBAN(optional)||Required if the setting above is ON|
|BIC(optional)||Required if the setting above is ON|
|Require customers agree to risk check processing|OFF|If you turn this flag on, we will require the customer to agree to the risk check processing in the checkout page. Without agreement, payments will not go through. You can turn this field off, in case you provide it as part of your terms and conditions|
| Automatically capture transaction when order invoice document is sent |OFF|When order's invoice document is sent, plugin will automatically capture the order's transaction in API. You can also capture transactions manually, by turning this flag off.|

### Apple Pay Configuration

|Config|Default|Description|
|---|---|---|
|3DS Enabled|ON|Enable 3DS where applicable to a transaction.|
|Supported Networks|VISA, MASTERCARD|Card schemes you would like to support.|

### Google Pay Configuration

|Config|Default|Description|
|---|---|---|
|Gateway ID|processingpagateq|This field represents the gateway name|id configured on your account to process Google Pay transactions. You can get this during on-boarding with Deutsche Bank / Better Payment.|
|Gateway Merchant ID||This field represents gateway merchant ID configured on your account to process Google Pay transactions. You can get this during on-boarding with Deutsche Bank / Better Payment.|
|Merchant ID||This field represents merchant ID configured on your account to process Google Pay transactions. You can get this during on-boarding with Deutsche Bank / Better Payment.|
|Merchant name||This field represents the presentation name of the merchant displayed once the Google Pay button is clicked. Provide a name you would like your customers to see.|
|Allowed Card Networks|VISA, MASTERCARD|This refer to the card networks (schemes) that Google Pay can process transactions with.|
|Allowed Auth Methods|PAN_ONLY, CRYPTOGRAM_3DS|Fields supported to authenticate a card transaction|

