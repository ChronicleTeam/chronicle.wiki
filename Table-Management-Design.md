Use this as inspiration https://github.com/giowck/symphytum

## Field types

| Field name        | Description                                | Options                                                |
| ----------------- | ------------------------------------------ | ------------------------------------------------------ |
| Text              | Generic text.                              | is required                                            |
| Number            | Any real number.                           | is required, value range, number format                |
| Money             | An amount of money.                        | is required, currency type, value range, number format |
| Date              | A date and time in the future or past.     | is required, time format                               |
| Time              | A time value.                              | is required, value range, time format                  |
| Web link          | URL.                                       | is required                                            |
| Email             | An email address.                          | is required                                            |
| Checkbox          | A checkbox indicating a true or false.     |                                                        |
| Enumeration       | A drop-down list of possible items.        | is required, possible items, default item              |
| Creation date     | Shows the creation date of the record.     | time format                                            |
| Modification date | Shows the modification date of the record. | time format                                            |
| Progress          | A progress bar for a task.                 | total steps                                            |
| Image             | An image file.                             | is required                                            |
| File              | An generic file.                           | is required                                            |
| Table             | A reference to another table               | depends on the reference table's fields                |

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