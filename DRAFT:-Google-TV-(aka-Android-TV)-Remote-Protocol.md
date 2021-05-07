This page explains how we can pair with a remote Android/Google TV to then send command (like changing the channel, the volume, etc). Thanks to @hubertlejaune for his tremendous help.

The Android TV (aka `server` in this document) should have 2 open ports: 6466 and 6467.

To know more about the Android TV, we can enter the below Linux command:
> openssl s_client -connect ANDROID_TV_IP:6467 -prexit -state -debug

Which will return some information, including the **server's public certificate**.

# Pairing

**The pairing protocol will happen on port 6467.**

## Client's certificate

It's required to generate our own (client) certificate.

In PHP we can do it with the below code:
```php
<?php
// the commande line is: php generate_key.php > client.pem

// certificate details (Distinguished Name)
// (OpenSSL applies defaults to missing fields)
$dn = array(
  "commonName" => "atvremote",
  "countryName" => "US",
  "stateOrProvinceName" => "California",
  "localityName" => "Montain View",
  "organizationName" => "Google Inc.",
  "organizationalUnitName" => "Android",
  "emailAddress" => "example@google.com"
);

// create certificate which is valid for ~10 years
$privkey = openssl_pkey_new();
$cert = openssl_csr_new($dn, $privkey);
$cert = openssl_csr_sign($cert, null, $privkey, 3650);

// export public key
openssl_x509_export($cert, $out);
echo $out;

// export private key
$passphrase = null;
openssl_pkey_export($privkey, $out, $passphrase);
echo $out;
```

It will generate a file called `client.pem` that contains both the public and the private key for our client.

## Connection to the server

You need to open a TLS/SSL connection to the server using port 6467.

In PHP, you could use https://github.com/reactphp/socket:
```php
<?php
use React\EventLoop\Factory;
use React\Socket\Connector;
use React\Socket\SecureConnector;
use React\Socket\ConnectionInterface;
use phpseclib3\Crypt\PublicKeyLoader;
use phpseclib3\Crypt\RSA;
use phpseclib3\Math\BigInteger;

require __DIR__ . '/./vendor/autoload.php';

$host = 'SERVER_IP';
$loop = Factory::create();
$tcpConnector = new React\Socket\TcpConnector($loop);
$dnsResolverFactory = new React\Dns\Resolver\Factory();
$dns = $dnsResolverFactory->createCached('8.8.8.8', $loop);
$dnsConnector = new React\Socket\DnsConnector($tcpConnector, $dns);

$connector = new SecureConnector($dnsConnector, $loop, array(
  'allow_self_signed' => true,
  'verify_peer' => false,
  'verify_peer_name' => false,
  'dns' => false,
  'local_cert' => 'client.pem',
  'crypto_method' => STREAM_CRYPTO_METHOD_SSLv23_CLIENT
));

$connector->connect('tls://' . $host . ':6467')->then(function (ConnectionInterface $connection) use ($host) {
  $connection->on('data', function ($data) use ($connection) {
    $dataLen = strlen($data);
    echo "data recv => ".$data." (".strlen($data).")\n";
  });
  
  // below we can send the first message
  $connection->write(/* first message here */);
}, 'printf');

$loop->run();
?>
```

## PAIRING_REQUEST(10)

As soon as we are connected to the server, we send a first message – each message is actually the length of the JSON string that will sent, followed by the JSON string itself.

The first message to send is:
> {"protocol_version":1,"payload":{"service_name":"androidtvremote","client_name":"CLIENT_NAME"},"type":10,"status":200}

The `type` to send is `10`.

The PHP code:
```php
<?php
[…]

$connector->connect('tls://' . $host . ':6467')->then(function (ConnectionInterface $connection) use ($host) {
  $connection->on('data', function ($data) use ($connection) {
    $dataLen = strlen($data);
    echo "data recv => ".$data." (".strlen($data).")\n";
  });
  
  // build the JSON string
  $json = new stdClass();
  $json->protocol_version = 1;
  $json->payload = new stdClass();
  $json->payload->service_name = "androidtvremote";
  $json->payload->client_name = "CLIENT_NAME";
  $json->type = 10;
  $json->status = 200;
  $payload = json_encode($json);
  $payloadLen = strlen($payload);

  // start by sending the size of the message
  $connection->write(getTaille($payloadLen));
  // then send the message
  $connection->write($payload);
}, 'printf');

$loop->run();
?>
```

## PAIRING_REQUEST_ACK(11)

## OPTIONS(20)

## CONFIGURATION(30)

## CONFIGURATION_ACK(31)

## SECRET(40)
## SECRET_ACK(41)