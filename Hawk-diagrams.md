## High level overview of Hawk processing pipeline
```mermaid
sequenceDiagram
  box Edge
    participant C as Sensor
    participant S as Hawk Scout
  end
  box Cloud
    participant H as Hawk Home
    actor U as Human Labeler
  end
  destroy C
  C->>S: Event stream
  S->>S: Inference events with ML model
  S-->>H: Events with high confidence score (TP/FP)
  H->>U: Present examples to User
  U->>H: Decides example is Positive or Negative
  H->>S: Send label result (positive/negative)
  S->>S: Train new ML model
```