# ER diagram

The database has 14 tables. The diagram shows their keys and main columns, and only the links that the database enforces with foreign keys.

```mermaid
erDiagram
    users ||--o| venues : owns
    users ||--o{ orders : places
    users |o--o{ deliveries : "carries as courier"
    users |o--o{ delivery_issues : "reports or resolves"
    users ||--o| wallets : has
    users ||--o{ wallet_transactions : has
    venues ||--o{ products : offers
    venues ||--o{ orders : receives
    products ||--o{ modifier_groups : has
    modifier_groups ||--o{ modifiers : contains
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "ordered as"
    order_items ||--o{ order_item_modifiers : has
    modifiers ||--o{ order_item_modifiers : "chosen in"
    orders ||--o{ order_status_history : logs
    orders ||--o| deliveries : "delivered by"
    deliveries ||--o{ delivery_status_history : logs
    deliveries ||--o{ delivery_issues : has

    users {
        bigint id PK
        varchar phone UK
        varchar name
        varchar role "CLIENT, VENUE_OWNER, ADMIN"
    }
    venues {
        bigint id PK
        bigint owner_id FK, UK
        varchar name
        boolean is_working
        boolean can_deliver
    }
    products {
        bigint id PK
        bigint venue_id FK
        varchar name
        numeric price
        smallint category "food or drink"
        boolean in_stock
    }
    modifier_groups {
        bigint id PK
        bigint product_id FK
        varchar name
        boolean is_required
    }
    modifiers {
        bigint id PK
        bigint modifier_group_id FK
        varchar name
        numeric price_delta
    }
    orders {
        bigint id PK
        bigint user_id FK
        bigint venue_id FK
        smallint status
        numeric total_sum
        varchar payment_method "KASPI or POINTS"
        integer pickup_code
    }
    order_items {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        integer count
        numeric price_at_purchase
    }
    order_item_modifiers {
        bigint order_item_id PK, FK
        bigint modifier_id PK, FK
    }
    order_status_history {
        bigint id PK
        bigint order_id FK
        smallint old_status
        smallint new_status
    }
    deliveries {
        bigint id PK
        bigint order_id FK, UK
        bigint courier_id FK
        varchar status
        numeric courier_fee
    }
    delivery_status_history {
        bigint id PK
        bigint delivery_id FK
        varchar old_status
        varchar new_status
    }
    delivery_issues {
        bigint id PK
        bigint delivery_id FK
        bigint reporter_id FK
        bigint resolved_by_id FK
        varchar type
        varchar status
    }
    wallets {
        bigint user_id PK, FK
        bigint balance
    }
    wallet_transactions {
        bigint id PK
        bigint user_id FK
        bigint amount
        varchar type
    }
```

## Design decisions

- **The price is copied into the order** (`price_at_purchase`), so later menu changes do not affect old orders.
- **Products are marked as deleted, not removed**, so that order history stays complete.
- **Modifiers are options for a dish**, such as size or sauce. One order item can have several.
- **One-time login codes are not here.** They are short-lived and stored in Redis.

Source: the migrations in `src/main/resources/db/migration/`.
