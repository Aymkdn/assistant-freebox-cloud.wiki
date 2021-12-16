Since September 2021, Google deployed version 2 of its Remote Service.

# Draft

Note:
* if you get a negative number, then you must convert the unsigned decimal to a signed one, using https://onlinetoolz.net/unsigned-signed#base=10&value=-14&bits=8. For example, `-56` is actually `200`.
* you can use https://www.rapidtables.com/convert/number/ascii-hex-bin-dec-converter.html to convert between decimal and ascii.

# Pairing 

## 1) Send the Pairing message

We need to build the payload with an **array of bytes**:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200, 1`: it's the **status code** `OK`
  - `82`: it's the **message tag**
  - `43`: it's the **length of the message**
  - `10`: it's the **service name tag**
  - `LENGTH_OF_NEXT_STRING, BYTES_OF_THE_STRING_THAT_IS_THE_SERVICE_NAME`: it's the **service name**    
    e.g. `[21, 105,110,102,111,46,107,111,100,111,110,111,46,97,115,115,105,115,116,97,110,116]`, with `21` the size, and `105,110,102,111,46,107,111,100,111,110,111,46,97,115,115,105,115,116,97,110,116` for `info.kodono.assistant`
  - `18`: it's the **tag device name**
  - `LENGTH_OF_NEXT_STRING, BYTES_OF_THE_STRING_THAT_IS_THE_CLIENT_NAME`: it's the **client name**    
    e.g. `[13, 105, 110, 116, 101, 114, 102, 97, 99, 101, 32, 119, 101, 98]`, with `13` the size, and `105, 110, 116, 101, 114, 102, 97, 99, 101, 32, 119, 101, 98` for `interface web`

So we need to send a first message with the size of our payload, and then the payload:
> [ 45 ]    
> [ 8, 2, 16, 200, 1, 82, 43, 10, 21, 105, 110, 102, 111, 46, 107, 111, 100, 111, 110, 111, 46, 97, 115, 115, 105, 115, 116, 97, 110, 116, 18, 13, 105, 110, 116, 101, 114, 102, 97, 99, 101, 32, 119, 101, 98 ]

The server acknowledges with the 2 messages, one that is the size, and then the message itself:
> [ 7 ]   
> [ 8, 2, 16, 200, 1, 90, 0 ]

We can split the response:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200, 1`: it's the **status code** `OK` (it could be `16, 144, 3` for `ERROR`, or `16, 145, 3` for `BAD_CONFIGURATION`)

## 2) Send the Option message

We respond with the below payload:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200, 1`: it's the **status code** `OK`
  - `162`: it's the **message tag**??
  - `1`: ??
  - `8`: it's the **encoding output**??
  - `10`: ??
  - `4`: the **size**??
  - `8`: it's the **tag type**??
  - `3`: it's the **encoding type** (`0` for `ENCODING_TYPE_UNKNOWN`, `1` for `ENCODING_TYPE_ALPHANUMERIC`, `2` for `ENCODING_TYPE_NUMERIC`, `3` for `ENCODING_TYPE_HEXADECIMAL`, `4` for `ENCODING_TYPE_QRCODE`)
  - `16`: it's the **size tag**??
  - `6`: it's the **symbol length**??
  - `24`: it's the **preferred role tag**??
  - `1`: it's the **preferred role** (`1` for `ROLE_TYPE_INPUT`)

So we need to send a first message with the size of our payload, and then the payload:
> [ 16 ]    
> [ 8, 2, 16, 200, 1, 162, 1, 8, 10, 4, 8, 3, 16, 6, 24, 1 ]

The server acknowledges with the 2 messages, one that is the size, and then the message itself:
> [ 16 ]   
> [ 8, 2, 16, 200, 1, 162, 1, 8, 18, 4, 8, 3, 16, 6, 24, 1 ]

## 3) Send the Configuration message

We respond with the below payload:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200, 1`: it's the **status code** `OK`
  - `242`: it's the **message tag**??
  - `1`: ??
  - `8`: it's the **encoding tag**??
  - `10`: ??
  - `4`: it's the **size**??
  - `8`: it's the **type tag**
  - `3`: it's the **protocol encoding** (`0` for `ENCODING_TYPE_UNKNOWN`, `1` for `ENCODING_TYPE_ALPHANUMERIC`, `2` for `ENCODING_TYPE_NUMERIC`, `3` for `ENCODING_TYPE_HEXADECIMAL`, `4` for `ENCODING_TYPE_QRCODE`)
  - `16`: it's the **size tag**??
  - `6`: it's the **symbol length**??
  - `16`: it's the **preferred role tag**??
  - `1`: it's the **preferred role** (`1` for `ROLE_TYPE_INPUT`)

So we need to send a first message with the size of our payload, and then the payload:
> [ 16 ]    
> [ 8, 2, 16, 200, 1, 242, 1, 8, 10, 4, 8, 3, 16, 6, 16, 1 ]

The server acknowledges with the 2 messages, one that is the size, and then the message itself:
> [ 8 ]   
> [ 8, 2, 16, 200, 1, 250, 1, 0 ]

**The TV screen should display a code with 6 characters**.

## 4) Send the secret

### Encode the secret

We first need to encode the secret.

To find the encoded secret:
- we use a SHA-256 hash;
- we add the client public key's `modulus` to the hash;
- we add the client public key's `exponent` to the hash;
- we add the server public key's `modulus` to the hash;
- we add the server public key's `exponent` to the hash;
- we add the last 2 characters of the code (the one displayed on the TV screen) to the hash.

In Java, the function looks like that:
```java
public byte[] computeAlphaValue(byte[] bArr) {
  PublicKey publicKey = this.clientCertificate.getPublicKey();
  PublicKey publicKey2 = this.serverCertificate.getPublicKey();
  verboseDebug("computeAlphaValue, nonce=" + bytesToHexString(bArr));
  if (!(publicKey instanceof RSAPublicKey) || !(publicKey2 instanceof RSAPublicKey)) {
      Log.e(TAG, "Expecting RSA public key");
      return null;
  }
  RSAPublicKey rSAPublicKey = (RSAPublicKey) publicKey;
  RSAPublicKey rSAPublicKey2 = (RSAPublicKey) publicKey2;
  try {
      MessageDigest instance = MessageDigest.getInstance("SHA-256");
      byte[] byteArray = rSAPublicKey.getModulus().abs().toByteArray();
      byte[] byteArray2 = rSAPublicKey.getPublicExponent().abs().toByteArray();
      byte[] byteArray3 = rSAPublicKey2.getModulus().abs().toByteArray();
      byte[] byteArray4 = rSAPublicKey2.getPublicExponent().abs().toByteArray();
      byte[] removeLeadingNullBytes = removeLeadingNullBytes(byteArray);
      byte[] removeLeadingNullBytes2 = removeLeadingNullBytes(byteArray2);
      byte[] removeLeadingNullBytes3 = removeLeadingNullBytes(byteArray3);
      byte[] removeLeadingNullBytes4 = removeLeadingNullBytes(byteArray4);
      verboseDebug("Hash inputs, in order: ");
      verboseDebug("   client modulus: " + bytesToHexString(removeLeadingNullBytes));
      verboseDebug("  client exponent: " + bytesToHexString(removeLeadingNullBytes2));
      verboseDebug("   server modulus: " + bytesToHexString(removeLeadingNullBytes3));
      verboseDebug("  server exponent: " + bytesToHexString(removeLeadingNullBytes4));
      verboseDebug("            nonce: " + bytesToHexString(bArr));
      instance.update(removeLeadingNullBytes);
      instance.update(removeLeadingNullBytes2);
      instance.update(removeLeadingNullBytes3);
      instance.update(removeLeadingNullBytes4);
      instance.update(bArr);
      return instance.digest();
  } catch (NoSuchAlgorithmException unused) {
      Log.e(TAG, "no sha-256 implementation");
      return null;
  }
}
```

In PHP:
```php
// get the client's certificate
$clientPub = openssl_get_publickey(file_get_contents(__DIR__.'/client.pem'));
$clientPubDetails = openssl_pkey_get_details($clientPub);
// get the server's certificate
$serverPub = openssl_get_publickey($serverCertificate);
$serverPubDetails = openssl_pkey_get_details($serverPub);

// get the client's certificate modulus
$clientModulus = $clientPubDetails['rsa']['n'];
// get the client's certificate exponent
$clientExponent = $clientPubDetails['rsa']['e'];
// get the server's certificate modulus
$serverModulus = $serverPubDetails['rsa']['n'];
// get the server's certificate exponent
$serverExponent = $serverPubDetails['rsa']['e'];

// use SHA-256
$ctxHash = hash_init('sha256');
hash_update($ctxHash, $clientModulus);
hash_update($ctxHash, $clientExponent);
hash_update($ctxHash, $serverModulus);
hash_update($ctxHash, $serverExponent);
// only keep the last two characters of the code
$codeBin = hex2bin(substr($code, 2, 4));
hash_update($ctxHash, $codeBin);
$alpha = hash_final($ctxHash, true);

// change it to an array of bytes that will use in the payload
$alphaHex = bin2hex($alpha);
for ($i=0; $i<strlen($alphaHex); $i+=2) {
  array_push($payload, hexdec(substr($alphaHex, $i, 2)));
}
```

### Send the encoded secret

We send it with the below payload:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200, 1`: it's the **status code** `OK`
  - `194, 2, 34, 10`: ??
  - `32`: it's the *size of the encoded secret**
  - `THE_ENCODED_SECRET_ON_32_BYTES`

The server replies with the same kind of encoding, because we're supposed to verify we're dealing with the correct server:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200, 1`: it's the **status code** `OK`
  - several bytes…

# Communication

Once the pairing is done, we can communicate with the server.