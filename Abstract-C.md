## C/C++ Abstraction Layer

Abstract Fully Homomorphic Encryption (Afhe) defines a set of commands to perform basic functionalities of existing Fully Homomorphic Encryption (FHE) libraries.

The [bridge](https://refactoring.guru/design-patterns/bridge) design of this library implements an abstraction layer over existing FHE libraries. Through abstraction, we can interface with various backend libraries via the same function calls. The interface layer, FHE, exposes Afhe concrete classes, ex. Aseal, lower level C function to be consumed by the Implementation Layer. Through the use of pointers, we can create/destroy/reference Afhe objects from [Dart](./Implementation-Dart.md).

```mermaid

---
title: Afhe Bridge
---
classDiagram

class backend_t {
    <<Enumeration>>
    SEAL
    OpenFHE
}

class scheme_t {
    <<Enumeration>>
    NONE
    BFV
    BGV
    CKKS
}

class Plaintext{
    to_string(): String
}

class Ciphertext{
    size(): Int
}

class Afhe {
    <<Abstract>>
    scheme_t scheme

    ContextGen(scheme_t): string
    KeyGen(): void
    encrypt(Plaintext): void
    decrypt(Ciphertext): void
    invariant_noise_budget(Ciphertext): int
    encode_int(vector~uint64_t~, Plaintext): void
    decode_int(Plaintext, vector~uint64~): void
    add(Ciphertext, Ciphertext, Ciphertext): void
    subtract(Ciphertext, Ciphertext, Ciphertext): void
}

class SEAL~Afhe~{
    setPublicKey(seal::PublicKey)
    setSecretKey(seal::SecretKey)
}

class FHE {
    <<interface>>
    backend_t_from_string(String): backend_t
    scheme_t_from_string(String): scheme_t
    init_backend(backend_t): Afhe
    init_plaintext(backend_t): Plaintext
    init_ciphertext(backend_t): Ciphertext
    generate_context(backend_t, Afhe, scheme_t): String
    generate_keys(backend_t, Afhe): void
    encrypt(backend_t, Afhe, Plaintext): Ciphertext
    decrypt(backend_t, Afhe, Ciphertext): Plaintext
    invariant_noise_budget(backend_t, Afhe, Ciphertext): int
    encode_int(backend_t, Afhe, uint64_t, int): Plaintext
    decode_int(backend_t, Afhe, Plaintext): unint64
    add(backend_t, Afhe, Ciphertext, Ciphertext): Ciphertext
    add_plain(backend_t, Afhe, Ciphertext, Plaintext): Ciphertext
    subtract(backend_t, Afhe, Ciphertext, Ciphertext): Ciphertext
    add_subtract(backend_t, Afhe, Ciphertext, Plaintext): Ciphertext
}

Afhe --* "1" backend_t: Must have
Afhe --* "1" scheme_t: Must have

Afhe --o "1..*" Plaintext: Contains
Afhe --o "1..*" Ciphertext: Contains

SEAL --|> Afhe: Inherits
FHE ..> "1..*" Afhe: Depends on


```

**Legend**:

* `Afhe`: An abstract class representing the main functionality of the library. It has an integer attribute scheme_t that determines the encryption scheme(s) are supported. It provides methods for generating keys, encrypting and decrypting data, and performing addition operations.

* `SEAL`: A concrete, refined abstraction, class that extends Afhe and represents a specific implementation of the library using the SEAL encryption scheme. It provides its own implementations of the encryption, decryption, and addition methods.

* `FHE`: An interface that defines a method get_backend for obtaining an instance of Afhe based on a given backend library type, SEAL, that will execute the appropriate function call.

* `Plaintext` & `Ciphertext`: An abstract class representing the basic functionality of text objects. Used as the main interface for backend required parameters.

* `backend_t`: An enumeration class representing different Fully Homomorphic Encryption libraries.

* `scheme_t`: An enumeration class representing different encryption schemes, including BFV, BGV, and CKKS.

