In order to add new Payment method you should consider followings:

### STEP 1. 
Does this payment method require specific configuration options? If so, please refer to this(how to add new config option) section to add configuration options for this payment method. 

### STEP 2.
Does this payment method require specific views before and/or after checkout page? If so, please refer to this(event subscribers/extended views) section to add views as required.

### STEP 3.
Create new payment method handler class in `PaymentHandler` folder. Depending on which type of payment method is it in Better Payment system, it should implement either `AsynchronousPaymentHandlerInterface` or `SynchronousPaymentHandlerInterface`. You can check Shopware 6 developer documentation for details in this. Also you can check already added payment methods for each type. 

### STEP 4.
Create new payment method class in `PaymentMethod` folder. It should extend abstract `PaymentMethod.php` class, which should have following class structure taken from Credit Card payment method:
```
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
Here are explanation for some data variables:
* `UUID` is uniquely generated hard coded ID for this payment method to be stored in DB. 
* `SHORTNAME` is the key of payment method in Better Payment API
* `$handler` is the newly created payment method handler class in STEP 3. 
* other details should be kept and filled with proper data specific to new payment method.


### STEP 5.
Class name from STEP 4 should be added to list of payment methods in `PaymentMethodInstaller.php` class:
```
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