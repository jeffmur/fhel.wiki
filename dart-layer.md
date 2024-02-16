## Dart Implementation Layer

Abstract Fully Homomorphic Encryption (Afhe) implements the C interface, [fhe](./c-layer.md).

The [adapter](https://refactoring.guru/design-patterns/adapter) design of this library interfaces with the abstraction layer. Using [dart:ffi](https://pub.dev/packages/ffi), Dart can execute C functions, reference memory addresses of C objects, and convert primitive data types.

```mermaid

---
title: Afhe Adapter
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

Plaintext --> FHE
Ciphertext --> FHE
Backend --> FHE
Scheme --> FHE

class FHE {
    Backend backend
    Scheme scheme
    Pointer library

    FHE(Backend)
    FHE(Backend, Scheme)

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

```

**Legend**:

* `FHE`: Models the desired backend FHE library and encryption schemas. Enables callers execute basic FHE functionalities.

* `Plaintext`: Represents a plaintext value and contains a Pointer with the memory address of AFHE Plaintext.

* `Ciphertext`: Represents an encrypted ciphertext value and contains a Pointer with the memory address of AFHE Ciphertext.

* `Backend`: Contains integer and string value to convert to C Enum backend, for example `backend_t::seal`.

* `Scheme`: Contains integer and string value to convert to C Enum scheme, for example `scheme_t::bfv`.

