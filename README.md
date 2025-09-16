# Billing_THM


Start with an Nmap scan and see what we can find 

Nmap had SSH and HTTP ports open 

Ran Gobuster on the port 80 
http://thm.thm/mbilling/



/archive              (Status: 301) [Size: 313] [--> http://thm.thm/mbilling/archive/]
/resources            (Status: 301) [Size: 315] [--> http://thm.thm/mbilling/resources/]
/assets               (Status: 301) [Size: 312] [--> http://thm.thm/mbilling/assets/]
/lib                  (Status: 301) [Size: 309] [--> http://thm.thm/mbilling/lib/]
/tmp                  (Status: 301) [Size: 309] [--> http://thm.thm/mbilling/tmp/]
/LICENSE              (Status: 200) [Size: 7652]
/protected            (Status: 403) [Size: 272]
Progress: 218275 / 218276 (100.00%)


/archive = does not have much 
/resources = does not load
/assets = empty
/lib   full 
[PARENTDIR]	Parent Directory	 	- 	 
[DIR]	GoogleAuthenticator/	2024-02-27 09:44 	- 	 
[DIR]	PlacetoPay/	2024-02-27 09:44 	- 	 
[DIR]	anet/	2024-02-27 09:44 	- 	 
[ ]	composer.json	2024-02-27 09:44 	64 	 
[ ]	composer.lock	2024-02-27 09:44 	2.4K	 
[DIR]	gerencianet/	2024-02-27 09:44 	- 	 
[DIR]	icepay/	2024-09-09 23:27 	- 	 
[DIR]	mercadopago/	2024-02-27 09:44 	- 	 
[DIR]	stripe/	2024-02-27 09:44 	- 	 
/tmp = empty 
/LICENSE = genaric doc  


http://thm.thm/mbilling/lib/PlacetoPay/vendor/dnetix/redirection/README.md
# PlacetoPay Redirection PHP library

With this code you will be able to quickly connect with the PlacetoPay redirection service.

In order to see how it works, please refer to the examples.

## Installation

Using composer from your project

```
composer require dnetix/redirection
```

Or If you just want to run the examples contained in this project run "composer install" to load the vendor autoload

## Usage

Create an object with the configuration required for that instance

```
$placetopay = new Dnetix\Redirection\PlacetoPay([
    'login' => 'YOUR_LOGIN',
    'tranKey' => 'YOUR_TRANKEY',
    'url' => 'https://THE_BASE_URL_TO_POINT_AT',
]);
```

### Creating a new Payment Request to obtain a Session Payment URL

Just provide the information of the payment needed and you will get a process url if its successful, for this example we are using the MINIMUM INFORMATION that needs to be provided, to see the full structure refer to the documentation or the example on [examples/basic/payment.php](examples/basic/payment.php)

```
$reference = 'COULD_BE_THE_PAYMENT_ORDER_ID";
$request = [
    'payment' => [
        'reference' => $reference,
        'description' => 'Testing payment',
        'amount' => [
            'currency' => 'USD',
            'total' => 120,
        ],
    ],
    'expiration' => date('c', strtotime('+2 days')),
    'returnUrl' => 'http://example.com/response?reference=' . $reference,
    'ipAddress' => '127.0.0.1',
    'userAgent' => 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.116 Safari/537.36',
];

$response = $placetopay->request($request);
if ($response->isSuccessful()) {
    // STORE THE $response->requestId() and $response->processUrl() on your DB associated with the payment order
    // Redirect the client to the processUrl or display it on the JS extension
    header('Location: ' . $response->processUrl());
} else {
    // There was some error so check the message and log it
    $response->status()->message();
}
```

### Obtain information about a previously created session

```
$response = $placetopay->query('THE_REQUEST_ID_TO_QUERY');

if ($response->isSuccessful()) {
    // In order to use the functions please refer to the Dnetix\Redirection\Message\RedirectInformation class

    if ($response->status()->isApproved()) {
        // The payment has been approved
    }
} else {
    // There was some error with the connection so check the message
    print_r($response->status()->message() . "\n");
}
```


http://thm.thm/mbilling/lib/anet/lib/ssl/
had a downloadable ssl cert 

http://thm.thm/mbilling/lib/anet/tests/
has a domain.crt

http://thm.thm/mbilling/lib/mercadopago/
has cacert.pem



http://thm.thm/mbilling/lib/PlacetoPay/vendor/guzzlehttp/guzzle/CHANGELOG.md

# CHANGELOG

## 5.3.2 - 2018-01-15

* Improve tests
* Fix react promise dependency
* Fix PHP 7 compatibility

## 5.3.1 - 2016-07-18

* Address HTTP_PROXY security vulnerability, CVE-2016-5385:
  https://httpoxy.org/
* Event name fix: https://github.com/guzzle/guzzle/commit/fcae91ff31de41e312fe113ec3acbcda31b2622e
* Response header case sensitivity fix: https://github.com/guzzle/guzzle/commit/043eeadf20ee40ddc6712faee4d3957a91f2b041


Thoughts so far, find an email and use the forgot my password to confirm it. sql injection password? 






