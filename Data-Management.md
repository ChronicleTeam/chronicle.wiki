Use this as inspiration https://github.com/giowck/symphytum

## Operations

- CRUD for the following
  - Tables
  - Fields
  - Entries
- Import and export for CSV and Excel

## Field types

| Field name        | Description                                | Options                                           |
| ----------------- | ------------------------------------------ | ------------------------------------------------- |
| Text              | Generic text.                              | is required                                       |
| Integer           | A whole number.                            | is required, value range                          |
| Decimal           | Any real number.                           | is required, value range, number format           |
| Money             | Monetary amount.                           | is required, value range                          |
| Progress          | A progress bar for a task.                 | total steps                                       |
| Date Time         | A date and/or time.                        | is required, value range, time format             |
| Interval          | An interval of time.                       | is required, value range, time format             |
| Web link          | URL.                                       | is required                                       |
| Email             | An email address.                          | is required                                       |
| Checkbox          | A checkbox indicating a true or false.     | default on or off                                 |
| Enumeration       | A drop-down list of possible items.        | is required, possible items, default item         |
| Creation date     | Shows the creation date of the record.     | time format                                       |
| Modification date | Shows the modification date of the record. | time format                                       |
| Image             | An image file.                             | is required                                       |
| File              | An generic file.                           | is required                                       |
| Table             | A reference to another table               | depends on the reference table's fields           |

Here an example:
**Team**
| Project name (Text) | Funding (Money) | Members (Table) | Progress (Progress) |
| ------------------- | --------------- | --------------- | ------------------- |
| Project Alpha       | $30 000         | 001             | 60/100              |
| Project Beta        | $40 000         | 002             | 20/100              |


**001**:
| Name (Text) | Email (Email)    |
| ----------- | ---------------- |
| John        | john@example.com |
| Jane        | jane@example.com |

**002**:
| Name (Text) | Email (Email)      |
| ----------- | ------------------ |
| Jack        | jack@example.com   |
| Juliet      | juliet@example.com |


## Database schema


## Table sharing


## User interface
**Main Page**
![image](https://github.com/user-attachments/assets/fd2ec97d-257b-414d-89f6-03eb0ab042e5)

**Adding a Row**
![image](https://github.com/user-attachments/assets/7ae67ae7-106e-491d-baa8-8969e5d48d16)
![image](https://github.com/user-attachments/assets/77de36dc-0453-4b49-9849-c27cad42958a)
![image](https://github.com/user-attachments/assets/561fbaf7-d48c-45e4-9cf9-2fedef08c37b)

**Editing a Table**
![image](https://github.com/user-attachments/assets/c97ce484-b724-48fd-98af-b9d95114b1dc)
![image](https://github.com/user-attachments/assets/997cb2cc-7c6f-4fd1-b2d7-7a5fc45e2c8e)
