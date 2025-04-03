# Project Summary

## Contributions


| Member         | Contributions                                                   | Time (11 weeks) |
| -------------- | --------------------------------------------------------------- | --------------- |
| Rémi Gros-Jean | Project manager, back-end (user tables, dashboards), deployment | 10 hours/week   |
| Madeline Orr   | Initial architecture, back-end (user management)                |                 |
| Jeremy Dufour  | UI design and front-end (user tables, dashboards), testing      | 9.5 hours/week (estimated)             |
| Baba Ly        | Front-end (home page, user table import/export), meeting notes  |                 |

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

## Remaining issues

These are the issues that remain to be fixed:
- Field type conversion causes error sometimes.
- Deleting users not implemented.
- Deleteting table with linked charts not implemented.
- Dashboard grid canvas is unfinished.
- Axis creation is not tested enough.
- Excel export should allow users to provide an existing worksheet.
- Unable to change UI deployment URL when using the Vercel GitHub action.