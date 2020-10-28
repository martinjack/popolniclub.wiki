![examples](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/examples.png)

# Exceptions

```php
require_once 'vendor/autoload.php';

use PopolniClub\Pophone;
use PopolniClub\Exceptions\PophoneResponseException;
use PopolniClub\Exceptions\PophoneDataException;
use PopolniClub\Exceptions\PophoneErrorException;
use PopolniClub\Exceptions\PophoneFieldsException;


$pophone = new Pophone('Ваш логин', 'Ваш пароль API');

try {

    print_r(

        $pophone->sendPayment(

            [

                'transactionId' => 1000000001,
                'amount'        => 100,
                'msisdn'        => '380000000000',
                'templateID'    => 0

            ]

        )

    );

} catch (PophoneResponseException $exception) {

    print_r(

        $exception->getResponse()

    );

} catch (PophoneDataException $exception) {

    print_r(

        $exception->getResponse()

    );

} catch (PophoneErrorException $exception) {

    print_r(

        $exception->getResponse()

    );

} catch (PophoneFieldsException $exception) {

    print_r(

        $exception->getResponse()

    );

}

```