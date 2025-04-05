# Project Summary

    A summary wiki page explaining:
        How each member contributed (a table works).
        Summary of issues you have had to consider and resolve
        Estimated time spent by each team member. Create a table and put individual contributions and time spent.
        A list of all documents produced in the Wiki (with links).
        Have you achieved what you planned for the first semester?
        What is your plan for the second semester (one paragraph). 



## Contributions


| Member         | Contributions                                                   | Time (11 weeks) |
| -------------- | --------------------------------------------------------------- | --------------- |
| Rémi Gros-Jean | Project manager, back-end (user tables, dashboards), deployment | 10 hours/week   |
| Madeline Orr   | Initial architecture, back-end (user management)                |                 |
| Jeremy Dufour  | UI design and front-end (user tables, dashboards), testing      | 10 hours/week   |
| Baba Ly        | Front-end (home page, user table import/export), meeting notes  | 5 hours/week    |


## Issues encountered

Here is a list of each issue we've encountered and how we fixed them:

**Child table design and implementation**

We had some initial trouble designing the data structures and database schema to allow users to create child tables. we initially though about creating a recursive data structure where a field can refer to a another table. We decided against it and instead, each table has an optional parent ID. Child tables are identical to regular tables except that they contain a reference to an entry in the parent table. This made it so almost no API changes were necessary.


**Charts and axis creation API**

Designing the chart and axis creation API was challenging because we wanted a generic API that applies to all different chart types. So, we took inspiration from Tableau software and decided to represent every kind of data visualisation as a list of axes. Each axis refers to a field in a table and can optionally have an aggregate function. This made creating the dynamic SQL view for the chart simple. We also assign an axis type for each axis for the front-end to know how do build the chart (e.g. x and y axis, label, tooltip, etc).

** Field Kind Editing **

When implementing the Field kind editor, where users are able to change certain field parameters like the range of acceptable values, chronicle needed to dynamically change the number and types of inputs depending on the type of field being edited. For example, an Integer field would need two number inputs to set a range, while the Text Field only needs a checkbox-type input to indicate whether it is required. To solve this, a custom component, VariableInput, was built. Alongside a new InputParameter type, it allowed Chronicle to change the inputs on display based on the current state of the fields.

** Field edit summary **

One goal for the field editor was to provide an overview of all changes made to the fields to the user before confirming their changes. Creating and maintaining such a list over the course of the editing session manually would have been a nightmare to debug, as users make and undo changes at will. Instead, Svelte's `$derived` was leveraged. When the field editor first starts up, it imports the table as it is stored in the backend. This table is subsequently copied, and this copy is what gets modified by the user during the editing session. `$derived` values are then used to determine the difference between the old table and the new table as the reactive states are updated. In this way, changes are tracked automatically, and can then be converted to a human-readable format when necessary.



## Wiki documents

- [Home page](Home.md)
- [Client Meetings](Client-Meetings.md)
- [Deployement and Installation](Deployment-and-Installation.md)
- [Design Specifications](Design-Specifications.md)
- [Implementation-Details](Implementation-Details.md)
- [System Architecture](System-Architecture.md)
- [System Requirements](System-Requirements.md)
- [Testing](Testing.md)
- [User Guide](User-Guide.md)
- [References](References.md)
- [Project Proposal](Project-Proposal-(OLD).md)

## Plan reflection

For the first semester, we have completed everything we planned to include in our MVP:
- UI and functionality for the following
  - User table management
     - CRUD for tables, fields, and entries
     - Field types: text, integer, decimal, money, progress, datetime, web link, checkbox, ennumeration 
     - Field type conversion
     - Import/export for CSV and Excel
     - Sub-tables
  - Dashboard management
     - CRUD for dashboards, charts, and axes
     - Chart types: bar, line, table
     - Axis aggregates: sum, average, min, max, count
     - Axis types: x, y, label, detail
     - Chart generation
  - User authentication and authorization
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
