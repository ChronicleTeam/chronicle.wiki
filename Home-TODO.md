# Project Summary

## Contributions


| Member         | Contributions                      | Time (22 weeks) |
| -------------- | ---------------------------------- | --------------- |
| Rémi Gros-Jean | Client liason, backend, deployment | 10 hours/week   |
| Madeline Orr   | Initial architecture, backend      | 10 hours/week   |
| Jeremy Dufour  | UI design, frontend                | 10 hours/week   |
| Baba Ly        | Frontend                           | 10 hours/week   |


## First semester

Here is a list of each issue we've encountered and how we fixed them:

### Challenges

**Child table design and implementation**

We had some initial trouble designing the data structures and database schema to allow users to create child tables. we initially though about creating a recursive data structure where a field can refer to a another table. We decided against it and instead, each table has an optional parent ID. Child tables are identical to regular tables except that they contain a reference to an entry in the parent table. This made it so almost no API changes were necessary.


**Charts and axis creation API**

Designing the chart and axis creation API was challenging because we wanted a generic API that applies to all different chart types. So, we took inspiration from Tableau software and decided to represent every kind of data visualisation as a list of axes. Each axis refers to a field in a table and can optionally have an aggregate function. This made creating the dynamic SQL view for the chart simple. We also assign an axis type for each axis for the front-end to know how do build the chart (e.g. x and y axis, label, tooltip, etc).

**Field kind editing**

When implementing the Field kind editor, where users are able to change certain field parameters like the range of acceptable values, chronicle needed to dynamically change the number and types of inputs depending on the type of field being edited. For example, an Integer field would need two number inputs to set a range, while the Text Field only needs a checkbox-type input to indicate whether it is required. To solve this, a custom component, VariableInput, was built. Alongside a new InputParameter type, it allowed Chronicle to change the inputs on display based on the current state of the fields.

**Field edit summary**

One goal for the field editor was to provide an overview of all changes made to the fields to the user before confirming their changes. Creating and maintaining such a list over the course of the editing session manually would have been a nightmare to debug, as users make and undo changes at will. Instead, Svelte's `$derived` was leveraged. When the field editor first starts up, it imports the table as it is stored in the backend. This table is subsequently copied, and this copy is what gets modified by the user during the editing session. `$derived` values are then used to determine the difference between the old table and the new table as the reactive states are updated. In this way, changes are tracked automatically and can then be converted to a human-readable format when necessary.

### Work completed

For the first semester, we have completed everything we planned to include in our MVP:
- Features
  - Data management
     - CRUD for tables, fields, and entries
     - Field types: text, integer, decimal, money, progress, datetime, web link, checkbox, ennumeration 
     - Field type conversion
     - Import/export for CSV and Excel
     - Sub-tables
  - Data visualization
     - CRUD for dashboards, charts, and axes
     - Chart types: bar, line, table
     - Axis aggregates: sum, average, min, max, count
     - Axis types: x, y, label, detail
     - Chart generation
  - User authentication
- Back-end and front-end remote deployement using managed services

Our plan for the second semester are to complete the following tasks:
- Back-end and front-end unit testing
- UI design review and user feedback
- Table and dashboard sharing, access control, and ownership transfer
- Allow users to move charts on a canvas grid in their dashboards
- User disk storage metrics
- Administrator page
  - Create/delete users
  - Setting disk usage limits
  - Managing user ressources
- Integration and deployment for client organization

## Second semester

### Challenges TODO

**Testing dynamic SQL**

Chronicle's backend features dynamic SQL queries that change structure depedending on user input. These queries were difficult to verify and were the greatest source of bugs. Additionally, these queries accomodate many different data types depending on field kinds and axis aggregates, which makes testing all combinations and edge cases unreasonable.

**Testing coverage**

Chronicle has a high flexibility in user inputs which allows for many possible combinations. For instance, users may attempt operations with an invalid access role or may create tables with different combinations of fields. This necessitates testing many scenarios and edge cases and results in a time consuming effort to achieve a satifying coverage.

### Work completed

For the second semester, we completed our main tasks and features:
- Features:
  - Table and dashboard sharing with access control
  - User management by admin users
- UI design enhancements
- Deployment on GCP
- CI/CD pipeline
- Near complete backend testing coverage
- Frontend testing coverage of critical features
- Backend OpenAPI documentation

Here's what we did not have the time or resources to do:
- Features:
  - Filtering table data
  - Sorting table columns
- Client on-site deployment
- Gather comprehensive user feedback

## Lessons Learned TODO



## Final Achievements TODO

