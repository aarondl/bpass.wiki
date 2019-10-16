# v1 Cryptography

## Payload Format

```text
magic|version|salt|iv|(sha|pt) where () denotes encryption
magic    = hardcoded ascii string "blobpass" for payload identification
version  = 8 digit 0-left-padded ascii string containing version (eg. 00000001)
salt     = 32 byte password salt for use in key derivation
iv       = blockSize(allCryptoAlgs) = 40 bytes with v1 algorithms (16+16+8)
sha      = sha512(magic|version|salt|iv|pt)
           essentially a checksum of both the unencrypted headers as well
           as the plaintext which is used to verify we've decrypted
           correctly and that nothing was tampered with
pt       = the original plain text that was to be protected
```

## Encryption

The encryption of the `(sha|pt)` in the previous section is performed with several ciphers running in `CBC` mode using pkcs7 padding. In this mode of operation each cipher requires a key (`k`) and an initialization vector (`iv`).

The ciphers (in proper encryption order) chosen for v1 are noted below.

```text
AES      ks=32, bs=16
Camellia ks=32, bs=16
CAST5    ks=16, bs=8
(ks = keysize, bs = blocksize)
```

This means that `k` for v1 should be of length 80 bytes, and `iv` should be 40 bytes. Each cipher should use `ks` bytes of `k` in order (never overlapping), and similarly should use `bs` bytes of `iv`.

These ciphers are run in order on the `(sha|pt)`.

## Decryption

In order to decrypt, derive the key using the `salt` from within the payload and the user's passphrase. Run the ciphers in reverse order (in CBC mode, pkcs7 unpadding) using `iv` from the payload.

The most important part of decryption is to verify the sha512 to ensure both that the user supplied the correct password and that the payload was not tampered with.

## Key Derivation

Key derivation is done with the scrypt algorithm using the following parameters:

```text
n (cost1)    = 524288
r (cost2)    = 8
p (parallel) = 1
```

This is higher than the parameters documented for 2017:
```text
n (cost1)    = 32768
r (cost2)    = 8
p (parallel) = 1
```

The length of the key is essentially `keySize(allCipherAlgorithms)`