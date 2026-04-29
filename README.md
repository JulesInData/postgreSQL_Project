# SQL Portfolio — School & Hospital Database Project

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

![SQL](https://img.shields.io/badge/SQL-DDL%20%7C%20DML%20%7C%20Joins%20%7C%20Window%20Functions-orange?style=for-the-badge)

![Schemas](https://img.shields.io/badge/Schemas-2%20Databases-blueviolet?style=for-the-badge)

A progressive SQL project built across two custom schemas — a secondary school database and a hospital system — covering everything from table design to advanced window functions.

---

## Overview

This project was built in PostgreSQL and spans two custom schemas:

- **`nairobi_academy`** — a secondary school with students, subjects, and exam results
- **`city_hospital`** — a hospital system with patients, doctors, appointments, and prescriptions

Rather than working on a pre-made dataset, I designed both schemas from scratch — creating the tables, defining relationships, inserting the data, and then querying across both. The work is split across three files that build on each other progressively.

---

## Files

| File | What it covers |
|---|---|
| `nairobi_academy.sql` | Schema design, data population, DDL/DML operations, filtering queries |
| `SQLAssgnment_Week2.sql` | String/number/date functions, multi-table joins, window functions |
| `SET_OPERATORS.sql` | union, union all, intersect across both schemas |

---

## What's Covered

### 1. Database Design & Setup (`nairobi_academy.sql`)

Built the full schema from scratch:

- Created tables with appropriate data types, primary key, not null, and unique constraints
- Inserted realistic Kenyan student, subject, and exam data
- Used alter table to add, rename, and drop columns
- Applied update and delete for data corrections

**Sample — schema creation:**
```sql
create table nairobi_academy.students (
    student_id    int primary key,
    first_name    varchar(50) not null,
    last_name     varchar(50) not null,
    gender        varchar(1),
    date_of_birth date,
    class         varchar(10),
    city          varchar(50)
);
```

**Sample — filtering queries:**
```sql
-- students in form 3 from nairobi
select * from students
where class = 'Form 3' and city = 'Nairobi';

-- names beginning with a or e
select * from students
where first_name like 'A%' or first_name like 'E%';
```

**Sample — case when labelling:**
```sql
select first_name, last_name, class,
    case
        when class in ('Form 3', 'Form 4') then 'Senior'
        else 'Junior'
    end as student_level
from students;
```

---

### 2. Functions, Joins & Window Functions (`SQLAssgnment_Week2.sql`)

#### String Functions
```sql
-- full name in uppercase, city in lowercase
select
    concat(upper(first_name), ' ', upper(last_name)) as upper_name,
    lower(city) as lower_city
from students;

-- first 4 characters of each subject name
select
    subject_name,
    substring(subject_name, 1, 4) as short_name,
    length(subject_name) as full_length
from subjects
order by full_length desc;
```

#### Number Functions
```sql
-- marks scaled to out-of-10 with round, ceil, floor
select
    result_id,
    marks,
    round(marks / 10.0, 1) as mark_out_of_ten,
    ceil(marks / 10.0)     as ceil_out_of_ten,
    floor(marks / 10.0)    as floor_out_of_ten
from exam_results;

-- apply 10% bonus to all marks
select
    result_id,
    marks as original_marks,
    round(marks * 1.10) as boosted_mark
from exam_results;
```

#### Date Functions
```sql
-- student age in complete years, oldest to youngest
select
    concat(first_name, ' ', last_name) as full_name,
    extract(year from age(date_of_birth)) as age_years
from students
order by age_years desc;

-- format exam date as a readable string
select
    to_char(exam_date, 'Day, DDth Month YYYY') as formatted_date
from exam_results;
```

#### Joins (across `city_hospital`)
```sql
-- inner join: appointments with patient name, doctor name, diagnosis
select
    a.diagnosis,
    a.appt_date,
    p.full_name as patient_name,
    d.full_name as doctor_name
from appointments a
    inner join patients p on a.patient_id = p.patient_id
    inner join doctors  d on a.doctor_id  = d.doctor_id;

-- left join + where is null: patients who have never had an appointment
select
    p.full_name,
    p.city
from patients p
    left join appointments a on a.patient_id = p.patient_id
where a.appointment_id is null;

-- three-table inner join: appointment + patient + doctor + prescription
select
    p.full_name  as patient_name,
    d.full_name  as doctor_name,
    a.appointment_id,
    pr.medicine_name
from appointments a
    inner join patients      p  on a.patient_id     = p.patient_id
    inner join doctors       d  on a.doctor_id      = d.doctor_id
    inner join prescriptions pr on a.appointment_id = pr.appointment_id;
```

#### Window Functions
```sql
-- row_number: rank exam results highest to lowest
select
    result_id,
    student_id,
    marks,
    row_number() over (order by marks desc) as row_num
from exam_results;

-- rank vs dense_rank side by side
select
    marks,
    rank()       over (order by marks desc) as rank_marks,
    dense_rank() over (order by marks desc) as dense_rank_marks
from exam_results;

-- ntile(3): divide results into top / middle / bottom performance bands
with ranked as (
    select
        result_id,
        marks,
        ntile(3) over (order by marks desc) as band
    from exam_results
)
select
    result_id,
    marks,
    case band
        when 1 then 'Top'
        when 2 then 'Middle'
        when 3 then 'Bottom'
    end as performance_band
from ranked;

-- lag: compare each student's current mark to their previous exam mark
select
    student_id,
    marks as current_mark,
    lag(marks) over (partition by student_id order by result_id) as previous_mark,
    marks - lag(marks) over (partition by student_id order by result_id) as improvement
from exam_results;
```

---

### 3. Set Operators (`SET_OPERATORS.sql`)

Queries that combine data across both the `nairobi_academy` and `city_hospital` schemas:

```sql
-- union: unique cities across students and patients
select city, 'student_city' as location_type from nairobi_academy.students
union
select city, 'patient_city' as location_type from patients
order by city;

-- intersect: cities that appear in both tables
select city from nairobi_academy.students
intersect
select city from patients
order by city;

-- union all: names from three sources labelled by type
select full_name, 'Patient' as source_label from patients
union all
select concat(first_name, ' ', last_name), 'Student' as source_label from nairobi_academy.students
union all
select full_name, 'Doctor' as source_label from doctors
order by source_label, full_name;
```

---

## Skills Demonstrated

| Category | Specifics |
|---|---|
| Schema Design | create table, data types, primary key, unique, not null |
| DDL Operations | alter table — add, rename, drop columns |
| DML Operations | insert, update, delete |
| Filtering | where, and/or, between, in, not in, like |
| Aggregation | count, avg, max, min, sum |
| String Functions | concat, upper, lower, length, substring |
| Number Functions | round, ceil, floor |
| Date Functions | to_char, extract, age |
| Conditional Logic | case when / then / else |
| Joins | inner join, left join, right join, multi-table joins |
| Set Operators | union, union all, intersect |
| Window Functions | row_number, rank, dense_rank, ntile, lag, avg over, partition by |
| CTEs | with … as for readable multi-step queries |

---

## How to Run

1. Install [PostgreSQL](https://www.postgresql.org/download/)
2. Open your SQL client (pgAdmin, DBeaver, or psql terminal)
3. Run the files in this order:
   - `nairobi_academy.sql` — creates and populates the school schema
   - `SQLAssgnment_Week2.sql` — runs the advanced queries (requires `city_hospital` schema for the join sections)
   - `SET_OPERATORS.sql` — runs the cross-schema set operator queries

**Note:** The `city_hospital` schema (patients, doctors, appointments, prescriptions, departments) needs to exist for the join and set operator sections to work. That schema's setup script is maintained separately.

---
