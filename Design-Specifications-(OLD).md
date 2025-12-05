# Design Specifications

> Merge this page with [Design](Design-TODO.md)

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

- `/api`: Root API path.
  - `/login` `GET`:Login user.
  - `/logout` `GET`: Logout user.
  - `/user` `GET`: Get currently logged in user.
  - `/users` `POST`: (Admin) Create an application user.
  - `/tables`: Routes for managing user tables.
    - `/` `POST`: Create a table.
    - `/` `GET`: Get all tables of the user.
    - `/{table-id}` `PATCH`: Update the table metadata.
    - `/{table-id}` `DELETE`: Delete the table and all sub-ressources.
    - `/{table-id}/children` `GET`: Get the table's child tables.
    - `/{table-id}/data` `GET`: Get the table, its fields, its entries, and its child tables.
    - `/excel` `POST`: Import a table from Excel.
    - `/{table-id}/excel` `POST`: Export a table to Excel.
    - `/csv` `POST`: Import a table from CSV.
    - `/{table-id}/csv` `POST`: Export a table to CSV.
    - `/{table-id}/fields`: Routes for managing table fields.
      - `/` `POST`: Create a field.
      - `/` `GET`: Get all fields of the table.
      - `/{field-id}` `PATCH`: Update the field metadata.
      - `/{field-id}` `DELETE`: Delete the field and all sub-ressources.
      - `/order` `PATCH`: Set the order of the table's fields.
    - `/tables/{table-id}/entries`: Routes for managing table entries.
      - `/` `POST`: Create an entry.
      - `/{entry-id}` `PATCH`: Update the entry.
      - `/{entry-id}` `DELETE`: Delete the entry.
  - `/dashboards`: Routes for managing user dashboards.
    - `/` `POST`: Create a dashboard.
    - `/` `GET`: Get all dashboards of the user.
    - `/{dashboard-id}` `PATCH`: Update the dashboard metadata.
    - `/{dashboard-id}` `DELETE`: Delete the dasboard and all sub-ressources.
    - `/{dashboard-id}/charts`: Routes for managing charts.
      - `/` `POST`: Create a chart.
      - `/` `GET`: Get all charts of the dashboard.
      - `/{chart-id}` `PATCH`: Update the chart metadata.
      - `/{chart-id}` `DELETE`: Delete the chart all sub-ressources.
      - `/{chart-id}/data` `GET`: Get the chart's metadata, axes metadata, and data points.
      - `/{chart-id}/axes`: Routes for managing axes.
        - `/` `PUT`: Set the axes of a chart.


## UI/UX Design
One major part of fulfilling Chronicle's goal to make data analysis simpler is to make an easy-to-use interface. With that in mind, the top priority when designing the UI is to not overwhelm the user. To accomplish this, functionality is split across multiple screens each accessible by buttons in plain sight. Wherever feasible, type-specific input fields are used as passive input validation. 

Colors are mostly neutral, with important buttons (e.g. cancel / delete buttons) in more vibrant colors to make them stand out. A generally "rounder" look is used in the designs to make the UI feel more inviting.

The UI mockups for the data management side of the app can be found in the [Data Management Section](https://github.com/ChronicleTeam/).