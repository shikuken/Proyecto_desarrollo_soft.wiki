```mermaid
flowchart LR
  U1["Operador / Vendedor"] -->|HTTP JSON| APP["Sistema de Ventas e Inventario\nMonolito Express"]
  APP -->|Archivo .db| DB[(SQLite)]
  subgraph "Entorno Local"
    APP
    DB
  end
```
