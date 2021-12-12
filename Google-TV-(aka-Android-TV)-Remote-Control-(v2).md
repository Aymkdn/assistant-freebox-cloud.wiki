Since September 2021, Google deployed version 2 of its Remote Service.

# Draft

# 1) Sending Pairing Message

We need to build an **array of bytes**:
  - `8, 2`: to indicate it's protocol version 2
  - `16, 200`: to indicate a status code 200
  - `1, 82, 43, 10`: indicate the [type of message](https://android.googlesource.com/platform/external/google-tv-pairing-protocol/+/refs/heads/sdk-release/proto/polo.proto), with `10` as `MESSAGE_TYPE_PAIRING_REQUEST`
  - `LENGTH_OF_NEXT_STRING, BYTES_OF_THE_STRING_THAT_IS_THE_APP_NAME`
    e.g. `[21, 105,110,102,111,46,107,111,100,111,110,111,46,97,115,115,105,115,116,97,110,116]`, with `21` the size, and `105,110,102,111,46,107,111,100,111,110,111,46,97,115,115,105,115,116,97,110,116` for `info.kodono.assistant`
