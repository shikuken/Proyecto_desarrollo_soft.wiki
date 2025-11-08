```mermaid
erDiagram
  CLIENT ||--o{ SALE : tiene
  SALE ||--|{ SALE_LINE : contiene
  PRODUCT ||--o{ SALE_LINE : se_vende_en

  CLIENT { 
    int id PK
    string name
    string email
    string phone
    boolean active
  }
  PRODUCT { 
    int id PK
    string name
    decimal price
    int stock
    boolean active
    int version
  }
  SALE { 
    int id PK
    int client_id FK
    decimal total
    string status
    datetime created_at
  }
  SALE_LINE { 
    int id PK
    int sale_id FK
    int product_id FK
    int quantity
    decimal unit_price
    decimal subtotal
  }
```