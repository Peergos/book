# Quantum resistance

Peergos aims to be a long term secure file storage system, and hence we have architected it with an awareness of quantum computer based attacks (many of us are ex physicists).

Files that you store but don't share with anyone are already resistant to quantum computer based attacks. This is because the process from logging in to decrypting them only involves hashing and symmetric encryption, neither of which are significantly weakened by a quantum computer.

Files that have been shared are secured using a post-quantum hybrid of X25519 and ML-KEM-1024.

## Signatures

Signatures are what prove that a change to your data was made by you. Since version 1.47 these are post-quantum too:

- Writes to your filesystem are signed with a hybrid of Ed25519 and [ML-DSA-44](https://csrc.nist.gov/pubs/fips/204/final). A signature is only valid if both parts verify, so an attacker has to break both to forge one.
- Your identity key, which signs your username claim and authorises the keys that can write to your filesystem, uses [SLH-DSA-SHA2-128f](https://csrc.nist.gov/pubs/fips/205/final). Its signatures are bigger (17 KB) and slower to make, but it relies only on the security of a hash function.

New accounts use these from the start. Older accounts are moved to them automatically at login, once their home server is new enough to support them.
