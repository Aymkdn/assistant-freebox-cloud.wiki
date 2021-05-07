This page explains how we can pair with a remote Android/Google TV to then send command (like changing the channel, the volume, etc). Thanks to @hubertlejaune for his tremendous help.

The Android TV (aka `server` in this document) should have 2 open ports: 6466 and 6467.

To know more about the Android TV, we can enter the below Linux command:
> openssl s_client -connect ANDROID_TV_IP:6467 -prexit -state -debug

Which will return some information, including the **server's public certificate**.

If you only want the server's public certificate:
> openssl s_client -showcerts -connect 82.64.124.77:6467 </dev/null 2>/dev/null|openssl x509 -outform PEM > server.pem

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
    // deal with the messages received from the server
  });
  
  // below we can send the first message
  $connection->write(/* first message here */);
}, 'printf');

$loop->run();
?>
```

## Protocol

### PAIRING_REQUEST(10)

As soon as we are connected to the server, we send a _PAIRING_REQUEST(10)_ message (`type` = `10`).

Attention, each message is actually the JSON string length that will be sent, followed by the JSON string itself.

The first message to send is:
> {"protocol_version":1,"payload":{"service_name":"androidtvremote","client_name":"CLIENT_NAME"},"type":10,"status":200}

The server returns a _PAIRING_REQUEST_ACK(11)_ message with `type` is `11` and `status` is `200`.

### OPTIONS(20)

Then the client replies with a _OPTIONS(20)_ message (`type` = `20`):
> {"protocol_version":1,"payload":{"output_encodings":[{"symbol_length":4,"type":3}],"input_encodings":[{"symbol_length":4,"type":3}],"preferred_role":1},"type":20,"status":200}

The server returns a _OPTIONS(20)_ message with `type` is `20` and `status` is `200`.

### CONFIGURATION(30)

Then the client replies with a _CONFIGURATION(30)_ message (`type` = `30`):
> {"protocol_version":1,"payload":{"encoding":{"symbol_length":4,"type":3},"client_role":1},"type":30,"status":200}

The server returns a _CONFIGURATION_ACK(31)_ message with type is `31` and `status` is `200`.

**The code appears on the TV screen!**

### SECRET(40)

Then the client replies with a _SECRET(40)_ message (`type` = `40`):
> {"protocol_version":1,"payload":{"secret":"encodedSecret"},"type":40,"status":200}

At this stage, the TV screen shows a code with 4 characters (e.g. 4D35).

To find the `encodedSecret`:
- we use a SHA-256 hash;
- we add the client public key's `modulus` to the hash;
- we add the client public key's `exponent` to the hash;
- we add the server public key's `modulus` to the hash;
- we add the server public key's `exponent` to the hash;
- we add the last 2 characters of the code to the hash (in the example it's `35`).

The result of the hash is then encoded in base64.

The server returns a _SECRET_ACK(41)_ message with type is `41` and `status` is `200`, as well as an encoded secret that permits to verify – we didn't try to decode it, but it's probably the first 2 characters of the code.

## PHP Code

(you can find [some Java code](https://github.com/laxathom/google-tv-pairing-protocol/blob/dd60fe0e840c1db3832daaf6b6bc7803b70706be/java/src/com/google/polo/pairing/PairingSession.java#L474) that produces pretty much the same)

Here is the related PHP code:
```php
<?php
?>
```