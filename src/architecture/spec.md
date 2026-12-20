# Specification

The wire protocol is standard libp2p. This is specified [here](https://github.com/libp2p/specs).

The serialization format for blocks is [dag-cbor](https://ipld.io/specs/codecs/dag-cbor/spec/), or raw (unformatted).

Merkle links are encoded as Cids, whose specification is [here](https://github.com/multiformats/cid).

Public signing keys are encoded in cbor, as a list starting with the key type. The types are listed [here](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/PublicSigningKey.java), and their formats are:
- [Ed25519](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/curve25519/Ed25519PublicKey.java), used by older accounts
- [Hybrid Ed25519 and ML-DSA-44](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/mldsa/HybridEd25519MLDSAPublicKey.java), used for writing keys
- [SLH-DSA-SHA2-128f](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/slhdsa/SlhdsaPublicKey.java), used for identity keys

Public encryption keys are encoded in cbor, as a list starting with the key type. The types are listed [here](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/PublicBoxingKey.java), and their formats are:
- [Curve25519](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/curve25519/Curve25519PublicKey.java), used by older accounts
- [Hybrid Curve25519 and ML-KEM-1024](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/crypto/asymmetric/mlkem/HybridCurve25519MLKEMPublicKey.java)

The cryptree+ structure is specified [here](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/user/fs/cryptree/CryptreeNode.java).

The server API is specified [here](https://github.com/Peergos/Peergos/tree/master/src/peergos/server/net)

The Compressed Hash-Array Mapped Prefix-Tree (CHAMP) structure is specified and implemented [here](https://github.com/Peergos/Peergos/blob/master/src/peergos/shared/hamt/Champ.java).

The local (service worker based) REST API for applications is described [here](/features/apps.html).