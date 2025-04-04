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
One major part of fulfilling Chronicle's goal to make data analysis simpler is to make an easy-to-use interface. With that in mind, the top priority when designing the UI is to not overwhelm the user. To accomplish this, functionality is split across multiple screens each accessible by buttons in plain sight. Wherever feasible, type-specific input fields are used as passive input validation. 

Colors are mostly neutral, with important buttons (e.g. cancel / delete buttons) in more vibrant colors to make them stand out. A generally "rounder" look is used in the designs to make the UI feel more inviting.

The UI mockups for the data management side of the app can be found in the [Data Management Section](https://github.com/ChronicleTeam/).