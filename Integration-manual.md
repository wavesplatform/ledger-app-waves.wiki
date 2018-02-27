# Introduction

The integration of the application consists of several parts: the development of an application for the device and the protocol of interaction (check this repo) and the integration of the communication library, implementation of the protocol of interaction with the device in the final application.

# Ledger Application

The source code for the application is contained in this repository. The build and install instructions is [here](https://github.com/wavesplatform/nanos-app-waves/wiki#setup-env).

# Application protocol

At this moment (the application is in development), there are 2 commands: obtaining a public key (also returns a private key and the test message signature for debugging, in production it is necessary to remove) and the signature of the passed message.

# Cryptography protocol

Waves uses ED25519 signature with X25519 keys (Montgomery form), but Ledger (like most of integrated cryptography devices) don't support X25519 keys. But there're the libraries with conversion functions from ED25519 keys to X25519 (Curve25519) `crypto_sign_ed25519_pk_to_curve25519(curve25519_pk, ed25519_pk)` for public key and
`crypto_sign_ed25519_sk_to_curve25519(curve25519_sk, ed25519_skpk)` for private key:

* [C](https://download.libsodium.org/doc/advanced/ed25519-curve25519.html)
* [JS](https://github.com/dchest/ed2curve-js)
* [Java](https://github.com/muquit/libsodium-jna) 
* [Other languages Libsodium bindings](https://download.libsodium.org/doc/bindings_for_other_languages/)

I use the ED25519 keys and the signature inside the Ledger application, then you need to convert the keys from the device to X25519 format using that function on the client side. Looks like the ED25519 algo from Ledger SDK already installs 'sign' bit into the signature from the public key, so no any additional convertation for signature are needed ([unlike the signature of libsodium](https://gist.github.com/Tolsi/d64fcb09db4ead75e5eeeab445284c93)).

## Getting a public key

hex message bytes

`80 04 000000`

### Answer

If request success:

`[32 bytes public key] [32 bytes private key] [64 bytes signature] 9000`

The error code will returns in error cause. 

# Example:

```
=> 8004000000
<= d0e04a0c8c1c8f78c893548df9c3890b0ec77de234548b670aa36512c9a66e67353b7f52aae133cb8643abb7bebd6b6d5e9c0ed3f1b7962d0b7a8d5c86068d18ae0d77c072456b3da3b651dfbb0a9229fc295c7c3cef5b3964a2ce64c54ccf569b240cb122c7a9b8da3aac1c8bf11f9571a5210283c66ace0979a870af9dd70b9000
publicKey: d0e04a0c8c1c8f78c893548df9c3890b0ec77de234548b670aa36512c9a66e67
privateKey: 353b7f52aae133cb8643abb7bebd6b6d5e9c0ed3f1b7962d0b7a8d5c86068d18
signature: ae0d77c072456b3da3b651dfbb0a9229fc295c7c3cef5b3964a2ce64c54ccf569b240cb122c7a9b8da3aac1c8bf11f9571a5210283c66ace0979a870af9dd70b
```

## Sign message

Big message should be chunked by 128 bytes

hex message for chunks

`80 02 00 00 [chunk size byte] [chunk bytes]`

hex message for last part

`80 02 80 00 [chunk size byte] [chunk bytes]`

### Answer

`9000` after each chunk

`[64 bytes signature] 9000` after last one

The error code will returns in error cause.

Example:

```
=> 8002000080a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03
<= 9000
=> 8002000080a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03
<= 9000
=> 8002000080a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03
<= 9000
=> 8002000080a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03
<= 9000
=> 8002000080a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03a548b271aaec21b6297e381f22e69327c4cb135087c93683e60a1cf820d4c52a0619d4ef7330f9cedd69eda092839d21c8cee1891025e760c8aaab57b4a6ad03
<= 9000
=> 800280000411111111
<= 87b43e64d13ae8018afecca71c03e43e74e0fee2e68196983d5d428304785b9f7e7a2d1e668cc6170b53b0f8519eaf5b0287fc61a102325449c6fabf1acbb40e9000
signature 87b43e64d13ae8018afecca71c03e43e74e0fee2e68196983d5d428304785b9f7e7a2d1e668cc6170b53b0f8519eaf5b0287fc61a102325449c6fabf1acbb40e
```

# Communication library

You should pick one for your project language:

* [JS](https://github.com/LedgerHQ/ledgerjs)
* [Python](https://github.com/LedgerHQ/blue-loader-python)
* [.NET](https://github.com/LedgerHQ/ledger-dotnet-api)

[There](https://github.com/wavesplatform/nanos-app-waves/blob/master/python/ledger-waves.py) is a test Python implementation of communication with ledger Waves app.