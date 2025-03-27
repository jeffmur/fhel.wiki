
At the core of this library is an abstract wrapper around existing FHE libraries via Abstract FHE (Afhe) Layer. The Afhe library exposes a set of basic functionalities around existing libraries. The Dart adapter layer, FHE, acts as a lower level C API interface between Flutter and Afhe. Using Object Oriented Programming (OOP) Dart models itself as a library with basic functionalities of the desired backend library.

## Topology

| Class   | Language | Description
| ---     | ---      | ---
| Seal    | Dart     | Entrypoint for end-user API, inherits Afhe
| Afhe    | Dart     | FHE Adapter from C to Dart
| FHE     | C        | Expose basic functionalities, passed by reference
| SEAL    | C++      | Concrete implementation of AFHE
| AFHE    | C++      | Abstract definition of FHE functionalities


## Foreign Function Interface (FFI)

Figure 1 demonstrates a simplified example of how Dart, `Afhe`, performs C calls with the Interface, `FHE`, and interacts with C objects, `SEAL`, within the memory stack. The glue between `Afhe` and `FHE` uses [dart:ffi](https://pub.dev/packages/ffi) to facilitate communication between components.


```mermaid

---
title: Figure 1 - Foreign Function Interface Between Dart & C/C++ Libraries
config:
  theme: neutral
---
sequenceDiagram
participant Afhe_Dart
participant fhe_C
participant SEAL_C

%% Data Flow
Afhe_Dart->>fhe_C: init_backend <br> backend_t::seal
fhe_C->>SEAL_C: Create Object
activate SEAL_C
SEAL_C->>fhe_C: Memory Address<br>0x12345
note over Afhe_Dart,fhe_C: Store address as a Pointer<br>Referenced on subsequent calls
Afhe_Dart->>fhe_C: generate_context()<br>{polyModDegree, ptMod}
fhe_C->>SEAL_C: ContextGen()<br>{4096, 1024}
SEAL_C->>fhe_C: Validate Parameters
fhe_C->>Afhe_Dart: success: valid
fhe_C->>Afhe_Dart: error: reason
Afhe_Dart->>fhe_C: free()
fhe_C->>SEAL_C: Destroy Object
deactivate SEAL_C
```

## Adapter

Adapter Fully Homomorphic Encryption (Afhe) package implements the C interface, [fhe](./Abstraction.md) in Dart.

The [adapter](https://refactoring.guru/design-patterns/adapter) design of this library interfaces with the abstraction layer, written in C. Using [dart:ffi](https://pub.dev/packages/ffi), Dart can execute C functions, reference memory addresses of C objects, and convert primitive data types.

```mermaid

---
title: Figure 2 - Adapter
config:
  theme: neutral
---
classDiagram
direction LR
    class Seal_Dart~Afhe_Dart~ {
	    int backend = 0
	    Seal(Scheme)
    }
    class Afhe_Dart {
	    int backend
	    String scheme
	    Pointer library
	    Afhe(int, string)
	    subtractPlain(Ciphertext, Plaintext): Ciphertext
	    square(Ciphertext): Ciphertext
	    encodeDouble(double): Plaintext
    }
    class fhe_C {
        subtract_plain(Pointer, Ciphertext, Ciphertext): Ciphertext
	    square(Pointer, Ciphertext): Ciphertext
	    encode_double(Pointer, double, int): Plaintext
    }

	<<Abstract>> Afhe_Dart
	<<Interface>> fhe_C

    Seal_Dart --|> Afhe_Dart : inherit
    Afhe_Dart --> fhe_C : invoke


```

**Legend**:

* `Seal_Dart`: Instanciates Microsoft SEAL backend library, exposes additional methods to simplify api.

* `Afhe_Dart`: Models the desired backend FHE library and encryption schemas. Enables callers execute basic FHE functionalities.

* `fhe_C`: Interface layer between Dart and C, exposes basic functionalities of the desired backend library.

## Bridge

Abstract Fully Homomorphic Encryption (AFHE) defines a set of commands to perform basic functionalities of existing Fully Homomorphic Encryption (FHE) libraries.

The [bridge](https://refactoring.guru/design-patterns/bridge) design of this library implements an abstraction layer over existing FHE libraries. Through abstraction, we can interface with various backend libraries via the same function calls. The interface layer, FHE, exposes AFHE concrete classes, ex. Aseal, lower level C function to be consumed by the Implementation Layer. Through the use of pointers, we can create/destroy/reference AFHE objects from Dart.

```mermaid

---
title: Figure 3 - Bridge
config:
    theme: neutral
---
classDiagram
direction LR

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

class Afhe_C {
    <<Abstract>>
    int scheme_t
    subtract(Ciphertext, Plaintext): Ciphertext
    square(Pointer, Ciphertext): Ciphertext
    encode_double(Pointer, double, int): Plaintext
}

class SEAL_C~Afhe_C~ {
    int backend_t = 0
}

class OpenFHE_C~Afhe_C~ {
    int backend_t = 1
}

Afhe_C --* "1" backend_t: must have
Afhe_C --* "1" scheme_t: must have

SEAL_C ..|> Afhe_C: realize
OpenFHE_C ..|> Afhe_C: realize
```

**Legend**:

* `Afhe_C`: An abstract class representing the main functionality of the library. It has an integer attribute scheme_t that determines the encryption scheme(s) are supported. It provides methods for generating keys, encrypting and decrypting data, and performing addition operations.

* `SEAL_C`: A concrete, refined abstraction, class that extends Afhe and represents a specific implementation of the library using the SEAL encryption scheme. It provides its own implementations of the encryption, decryption, and addition methods.

* `backend_t`: An enumeration class representing different Fully Homomorphic Encryption libraries.

* `scheme_t`: An enumeration class representing different encryption schemes, including BFV, BGV, and CKKS.

