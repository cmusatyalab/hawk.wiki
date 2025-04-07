## High level overview of Hawk processing pipeline
```mermaid
sequenceDiagram
  box Edge
    participant S2 as Hawk Scout 2
    participant C as Sensor 1
    participant S as Scout 1
  end
  box Cloud
    participant H as Hawk Home
    actor U as Human Labeler
  end
  destroy C
  C->>S: Event stream
  note over S: Scout assigns unique objectids<br/>to events for later retrieval
  S->>S: Inference events with ML model
  S-->>H: Events with high confidence score (TP/FP)<br/>(objectid + score + example image)
  H->>U: Present example image to User
  U->>H: Decision if example image is Positive or Negative
  H->>S: Send label result<br/>(objectid + positive/negative)
  S->>S2: Forward positive<br/>(retrieved event data from objectid)
  par When new positives > threshold
    S->>S: Train new ML model
    S2->>S2: Train new ML model
  end
```