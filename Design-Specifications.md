# Design Specifications

## Database Schema

**Data mangement**
```mermaid
erDiagram
    User {
        username String
        password_hash String
    }

    Table {
        name String
        description String
    }
    Field {
        name String
        ordering i32
        field_kind Json_FieldKind_
    }
    Entry {
        f_id_ Cell "Based on Field"
        _ _ "Zero to many Field"
    }

    User ||--o{ Table: manages
    Table ||--o{ Field: has
    Table ||--|| "SQL table": defines
    Field ||--|| "SQL column": defines
    Entry ||--|| "SQL table": is
    Entry ||--o{ "SQL column": "defined by"
    "SQL table" ||--o{ "SQL column": has
```


**Dashboard canvas**
```mermaid
erDiagram
    User {
        username String
        password_hash String
    }
    Dashboard {
        name String
        description String
    }
    Chart {
        name String
        chart_kind ChartKind
    }
    Axis {
        axis_kind AxisKind
        aggregate Aggregate
    }
    Vizualisation {
        c_id_ Cell "Based on Axis"
        _ _ "Zero to many Axis"
    }
    Table {
        name String
        description String
    }
    Field {
        name String
        ordering i32
        field_kind Json_FieldKind_
    }

    User ||--o{ Dashboard: manages
    Dashboard ||--o{ Chart: has
    Chart ||--|| Table: reads
    Table ||--|| "SQL table": defines
    "SQL table" ||--o{ "SQL column": has
    Chart ||--o{ Axis: has
    Chart ||--|| "SQL view": defines
    "SQL view" ||--|| "SQL table": "based on"
    "SQL view" ||--o{ "SQL expression": has
    Axis ||--|| "SQL expression": defines
    Axis ||--|| Field: reads
    Field ||--|| "SQL column": defines
    "SQL expression" ||--|| "SQL column": "based on"
    Vizualisation ||--|| "SQL view": is
    Vizualisation ||--o{ "SQL expression": "defined by"
```

## API Endpoints

## UI/UX Design
