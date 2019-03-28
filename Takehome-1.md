## Preamble

For this takehome challenge, create one Github repo in your Github profile named `kaziplus-takehome-1` and save all your work there.

## A. Basic CSS Skills

Given the following layout, write a CSS code snippet for it.
The parent `div` (outer box) is has ID `#home`, with `width=750px`, `height=600px`, `margin-top=100px`, `margin-left/right = auto`.

<img width="562" alt="Screen Shot 2019-03-28 at 12 41 02 PM" src="https://user-images.githubusercontent.com/261265/55147130-e0ad4580-5156-11e9-99a7-81a964aff01b.png">

Save your code in a file called `basic.css`.

## B. Database Skills

Kazi+, an IT HR recruitment firm, wishes to develop a _Timesheet_ program that logs the amount of work spent on projects by its employees. The following is a simplified database design for the app.

Create a MySQL database called `timesheet_app` with the following tables. Use referential integrity (foreign keys).

Here are the details about the tables:

```
employee:
- employee_id (primary key)
- first_name
- last_name
- phone
- email
- password

project:
- project_id (primary key)
- name
- start_date
- end_date

task:
- task_id (primary key)
- employee_id (foreign key)
- project_id (foreign key)
- date_done
- task
- time_taken (in minutes)
- comments
```

Save the schema in a file called `kazi_timesheet.sql`

## C. Server-side

> In a framework selected recommended by the recruiter (e.g. Laravel, Django, etc), 

See attached [mock-up wireframes here](https://github.com/kaziplus/chx/files/3017272/kazi-timesheet.pdf) as guideline.

### i. Sessions
Create a simple login mechanism for the application. An employee logs in with his/her email and password and the system redirects to home page. The system should be able to preserve the session until log out.

### ii. Timesheet Module
Create a form with the following fields:

- `Project Name:` a drop­down list, select from available projects. You can pre-populate the projects manually in the database.
- `Task:` a textbox for name for the particular task
- `Comments:` a textarea for more description and comments about the task
- `Date:` the date the project was done
- Add button (submit)

On submitting this form, the data should be inserted as records in the Task table in the DB.

Save all your work in a folder called `timesheet` within your repo.