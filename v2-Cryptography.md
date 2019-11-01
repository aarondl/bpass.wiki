# v2 Cryptography

## Payload Format

```text
singleuser (user's derived key is the master key):
magic|version|0000|s1|iv1|(sha|pt)

() = encrypted with user's key

multiuser (user's derived key decrypts the master key):
magic|version|nusers|u1|s1|iv1|(mk)|u2|s2|iv2|(mk)|ivm|(sha|pt)

() = encrypted, each mk is encrypted using user's pieces: cbc(ivN, keyN)
     the mk is then used with ivm to encrypt the payload: (sha|pt) = cbc(ivm, mk)
*Note: In multiuser mode each additional user creates 32(u1)+32(iv1)+32(s1)+80(mk) bytes of overhead

magic    = hardcoded ascii string "blobpass" for payload identification
version  = 4 digit 0-left-padded ascii string containing version (eg. 0001)
nUsers   = 4 digit 0-left-padded ascii string containing nUsers  (eg. 0002)
u1|u2    = sha256 hash of a "username" identifying the user
s1|s2    = 32 byte password salt for use in key derivation (1 per user)
ivm      = blockSize(allCryptoAlgs) = 40 bytes with v1 algorithms (16+16+8)
           cryptographic nonce for each user
iv1|iv2  = the same as ivm, just specific to each user
mk       = the encrypted master key and iv used to decrypt the [sha|pt]
sha      = single: sha512(magic|version|0000|salt|iv|pt)
           multi:  sha512(magic|version|nusers|u1|s1|iv1|(mk)|u2|s2|iv2|(mk)|ivm|pt)
           essentially a checksum of both the unencrypted headers as well
           as the plaintext which is used to verify we've decrypted
           correctly and that nothing was tampered with
pt       = the original plain text that was to be protected
```

## Encryption

The encryption of both the `(mk)` and `(sha|pt)` in the previous section is performed with several ciphers running in `CBC` mode. Because `(mk)` should always be a multiple of the block sizes of the ciphers, no padding is necessary. For `(sha|pt)` it uses pkcs7 padding. In this mode of operation each cipher requires a key (`k`) and an initialization vector (`iv`).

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

In order to decrypt, derive a user key using the `salt` from within the payload and the user's passphrase. Run the ciphers in reverse order (in CBC mode, pkcs7 unpadding) using `iv` from the payload.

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