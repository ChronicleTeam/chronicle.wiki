# Design Specifications

## Database Schema

```mermaid
erDiagram
    User {
        username String
        password_hash String
        role UserRole
    }

    Table {
        name String
        description String
    }
    Field {
        name String
        ordering i32
        field_kind FieldKind
    }
    Entry {
        f_id_ Cell "Based on Field"
        _ _ "Zero to many columns"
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

    User ||--o{ Table: manages
    Table ||--o{ Table: "is parent"
    Table ||--o{ Field: has
    Table ||--o{ Entry: has

    User ||--o{ Dashboard: manages
    Dashboard ||--o{ Chart: has
    Chart ||--|| Table: reads
    Chart ||--o{ Axis: has
    Axis ||--|| Field: reads
```

## API Endpoints
TODO: Rémi

## UI/UX Design
TODO: Jeremy