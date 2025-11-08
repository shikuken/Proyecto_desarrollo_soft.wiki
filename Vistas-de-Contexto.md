flowchart LR
  A[Cliente/Operador] ---|HTTP/JSON| S[Sistema Ventas e Inventario<br/>(Monolito Express)]
  B[Analista] ---|HTTP/JSON| S
  S ---|Archivo .db| DB[(SQLite)]
  S ---|CSV Import/Export| F[Archivos CSV/Excel]
  subgraph Entorno
    S
    DB
  end
