# Fully Homomorphic Encryption Library (FHEL)

```mermaid

---
title: Foreign Function Interface of Dart to C/C++ Libraries
---

sequenceDiagram
participant Dart
participant FHE
participant AFHE
participant SEAL
    Dart->>FHE: FHE("seal")
    FHE->>AFHE: init_backend <br> backend_t::seal
    AFHE->>SEAL: Create Object
    activate SEAL
    SEAL->>FHE: Memory Address<br>0x12345
    Dart->>FHE: genContext()<br>{polyModDegree, ptMod}
    FHE->>AFHE: generate_context()<br>{4096, 1024}
    AFHE->>SEAL: Reference SEAL<br>0x12345
    AFHE->>FHE: success: valid
    AFHE->>FHE: [afhe_function] error: reason
    Dart->>FHE: FHE.free()
    FHE->>SEAL: Free Allocated Memory
    deactivate SEAL
```

