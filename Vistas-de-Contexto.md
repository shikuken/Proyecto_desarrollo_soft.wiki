```mermaid
flowchart LR
  U1[Operador/Vendedor] ---|HTTP/JSON| APP[Sistema Ventas & Inventario<br/>(Monolito Express)]
  U2[Analista] ---|HTTP/JSON| APP
  APP ---|Archivo .db| DB[(SQLite)]
  APP ---|CSV Import/Export| FS[Archivos locales]
  subgraph Entorno Local
    APP
    DB
  end
```
