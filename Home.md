## Fully Homomorphic Encryption Library (FHEL)



```mermaid

---
title: Foreign Function Interface of Dart to C/C++ Libraries
---

sequenceDiagram
participant Dart
link Dart: Code @ https://github.com/jeffmur/fhel/tree/main/dart
link Dart: Wiki @ https://github.com/jeffmur/fhel/wiki/Implementation-Dart
participant FHE
link FHE: Code @ https://github.com/jeffmur/fhel/blob/main/include/fhe.h
link FHE: Wiki @ https://github.com/jeffmur/fhel/wiki/Abstract-C
participant Afhe
link Afhe: Code @ https://github.com/jeffmur/fhel/blob/main/include/afhe.h
link Afhe: Wiki @ https://github.com/jeffmur/fhel/wiki/Abstract-C
participant SEAL
link SEAL: Code @ https://github.com/microsoft/SEAL

%% Data Flow
Dart->>FHE: FHE("seal")
FHE->>Afhe: init_backend <br> backend_t::seal
Afhe->>SEAL: Create Object
activate SEAL
SEAL->>FHE: Memory Address<br>0x12345
Dart->>FHE: genContext()<br>{polyModDegree, ptMod}
FHE->>Afhe: generate_context()<br>{4096, 1024}
Afhe->>SEAL: Reference SEAL<br>0x12345
Afhe->>FHE: success: valid
Afhe->>FHE: [afhe_function] error: reason
Dart->>FHE: FHE.free()
FHE->>SEAL: Free Allocated Memory
deactivate SEAL
```

