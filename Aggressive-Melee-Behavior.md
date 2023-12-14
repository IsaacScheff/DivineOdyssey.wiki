```mermaid
graph TD
    A[Start] --> B[Check AP]
    B --> |More than 1 AP| C[Find Possible Targets]
    B --> |Only 1 AP| F[Check for Adjacent Heroes]
    C --> |No Targets| D[Make a Random Move]
    C --> |Targets Available| E[Compare and Choose Target]
    D --> G[End Turn]
    E --> H[Move to Target]
    H --> I[Attack Target]
    I --> G
    F --> |Adjacent Heroes| J[Compare and Decide Which to Attack]
    F --> |No Adjacent Heroes| G
    J --> K[Attack Chosen Hero] B
    K --> G
```
