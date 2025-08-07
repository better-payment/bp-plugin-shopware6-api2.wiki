## Configuration

Make sure the plugin is installed, payment method is added to your sales channels and is activated in your Better Payment dashboard.

Make sure you have completed onboarding with our onboarding team. This is a managed Apple Pay solution, where you do not need to create or maintain encryption certificates.

However, during on-boarding, you will have to have the domain association file within your shop as:

`https://${yourdomain}/.well-known/apple-developer-merchantid-domain-association.txt`

Our on-boarding team will provide them to you.

Then, you will have to provide us your domains, both for test and production, so we can add it to the approved list.

## Payment Flow

Once the customers reach your checkout page and click on the Apple Pay button, they will be prompted with Apple Pay screen and once paid, will be redirected to success page.

In case of a failure, customer will stay on the same page.

Apple Pay button is also available for express payments without visiting the checkout page.

## What to consider?

Refunds are supported for completed payments just like for other payment methods.

## Test data

You will have to have an Apple ID account and test cards available within its wallet.

Apple Pay button is visible in all browsers and devices.
