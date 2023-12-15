```mermaid
graph TD
    A[Start] --> B[Check AP]
    B --> |More than 1 AP| C[Find Possible Targets]
    B --> |Only 1 AP| F[Check for Adjacent Heroes]
    B --> |No AP| G[End Turn]
    C --> |No Targets| D[Make a Random Move]
    C --> |Targets Available| E[Compare and Choose Target]
    D --> G
    E --> H[Move to Target]
    H --> I[Attack Target]
    I --> B
    F --> |Adjacent Heroes| I
    F --> |No Adjacent Heroes| G

```
