Since September 2021, Google deployed version 2 of its Remote Service.

# Draft

Note: if you get a negative number, then you must convert the unsigned decimal to a signed one, using https://onlinetoolz.net/unsigned-signed#base=10&value=-14&bits=8. For example, `-56` is actually `200`.

# 1) Sending the Pairing message

We need to build the payload with an **array of bytes**:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200`: it's the **status code** 200
  - `1, 82, 43, 10`: it's the [type of message](https://android.googlesource.com/platform/external/google-tv-pairing-protocol/+/refs/heads/sdk-release/proto/polo.proto), with `10` as `MESSAGE_TYPE_PAIRING_REQUEST`
  - `LENGTH_OF_NEXT_STRING, BYTES_OF_THE_STRING_THAT_IS_THE_SERVICE_NAME`: it's the **service name**    
    e.g. `[21, 105,110,102,111,46,107,111,100,111,110,111,46,97,115,115,105,115,116,97,110,116]`, with `21` the size, and `105,110,102,111,46,107,111,100,111,110,111,46,97,115,115,105,115,116,97,110,116` for `info.kodono.assistant`
  - `18`: separator
  - `LENGTH_OF_NEXT_STRING, BYTES_OF_THE_STRING_THAT_IS_THE_CLIENT_NAME`: it's the **client name**    
    e.g. `[13, 105, 110, 116, 101, 114, 102, 97, 99, 101, 32, 119, 101, 98]`, with `13` the size, and `105, 110, 116, 101, 114, 102, 97, 99, 101, 32, 119, 101, 98` for `interface web`

So we need to send a first message with the size of our payload, and then the payload:
> [ 45 ]    
> [ 8, 2, 16, 200, 1, 82, 43, 10, 21, 105, 110, 102, 111, 46, 107, 111, 100, 111, 110, 111, 46, 97, 115, 115, 105, 115, 116, 97, 110, 116, 18, 13, 105, 110, 116, 101, 114, 102, 97, 99, 101, 32, 119, 101, 98 ]

The server acknowledges with the 2 messages, one that is the size, and then the message itself:
> [7]
> [8,2,16,200,1,90,0]

# 2) Sending the Option message

We respond wit the below payload:
  - `8, 2`: it's the **protocol version** 2
  - `16, 200`: it's the **status code** 200
  -  `1, 162, 1, 8, 10, 4, 8, 3, 16, 6, 24, 1`: in that crap we have the **type of message** (that should be 20 for `MESSAGE_TYPE_OPTIONS`), the **output encoding type** (that should be 3 for `ENCODING_TYPE_HEXADECIMAL`), and the **preferred role** (that should be 1 for `ROLE_TYPE_INPUT`).

