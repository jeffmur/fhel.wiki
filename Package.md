## Dart Implementation Layer

Abstract Fully Homomorphic Encryption (Afhe) package implements the C interface, [fhe](./Abstraction.md) in Dart.

The [adapter](https://refactoring.guru/design-patterns/adapter) design of this library interfaces with the abstraction layer, written in C. Using [dart:ffi](https://pub.dev/packages/ffi), Dart can execute C functions, reference memory addresses of C objects, and convert primitive data types.

```mermaid

---
title: Figure 1 - Adapter
---

classDiagram
class Plaintext {
    String text
    Backend backend
    Pointer obj

    Plaintext(Backend, String)
    Plaintext(Backend, Pointer)
}

class Ciphertext {
    Backend backend
    Pointer library

    Ciphertext(Backend)
}

class Backend {
    int value
    String name

    Backend(String)
}

class Scheme {
    int value
    String name

    Scheme(String)
}

Afhe --* "1" Backend: Must have
Afhe --* "1" Scheme: Must have
Afhe --o "1..n" Plaintext: Contains
Afhe --o "1..n" Ciphertext: Contains

class Afhe {
    Backend backend
    Scheme scheme
    Pointer library

    Afhe(Backend)
    Afhe(Backend, Scheme)

    genContext(Map): void
    genKeys()
    encrypt(Plaintext): Ciphertext
    decrypt(Ciphertext): Plaintext
    invariantNoiseBudget(Ciphertext): int
    encodeVecInt(List~int~): Plaintext
    decodeVecInt(Plaintext, int): List~int~
    add(Ciphertext, Ciphertext): Ciphertext
    addPlain(Ciphertext, Plaintext): Ciphertext
    subtract(Ciphertext, Ciphertext): Ciphertext
    subtractPlain(Ciphertext, Plaintext): Ciphertext
}

class Seal~Afhe~{
    Seal(Scheme)

    plain(String): Plaintext
    cipher(): Ciphertext
}

Seal --|> Afhe: Inherits

```

**Legend**:

* `Seal`: Instanciates Microsoft SEAL backend library, exposes additional methods to simplify api.

* `Afhe`: Models the desired backend FHE library and encryption schemas. Enables callers execute basic FHE functionalities.

* `Plaintext`: Represents a plaintext value and contains a Pointer with the memory address of AFHE Plaintext.

* `Ciphertext`: Represents an encrypted ciphertext value and contains a Pointer with the memory address of AFHE Ciphertext.

* `Backend`: Contains integer and string value to convert to C Enum backend, for example `backend_t::seal`.

* `Scheme`: Contains integer and string value to convert to C Enum scheme, for example `scheme_t::bfv`.

