```
mermaid
flowchart LR
    A[Pengguna] --> B[NLP Engine]
    B --> C[State ⊕ Memory]
    C --> D[RL Policy Manager]
    D --> E[Respons]
    E --> F[Memory Embedding]
    F --> C
```