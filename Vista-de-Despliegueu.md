```mermaid
graph LR
  PC["PC (Win/Linux)"] -->|localhost:3000| APP["Node.js (Express)"]
  APP --> DB[(SQLite .db)]
  APP --> LOGS["Logs / Audit"]
  APP --> CSV["CSV Import / Export"]
```
