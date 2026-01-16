erDiagram
    USER {
        string username PK
        string password
        string name
        string account_number
        decimal balance
    }

    TRANSACTION {
        int trans_id PK
        string username FK
        string type
        decimal amount
        datetime date_time
    }

    BUDGET {
        int budget_id PK
        string username FK
        string category
        decimal limit_amount
    }

    GOAL {
        int goal_id PK
        string username FK
        string goal_name
        decimal target_amount
        decimal saved_amount
    }

    BILL {
        int bill_id PK
        string username FK
        string bill_name
        decimal amount
        int due_day
    }

    USER ||--o{ TRANSACTION : "performs"
    USER ||--o{ BUDGET : "sets"
    USER ||--o{ GOAL : "creates"
    USER ||--o{ BILL : "tracks"
