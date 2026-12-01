# Team A Updated Database Documentation

## 1. Overview

Team A is responsible for the course catalog, prerequisites, course offerings, degree requirement data, and user-related database components for our CMSC 447 project.

We use PostgreSQL to store course information retrieved from the Johns Hopkins University (JHU) SIS API. The database is also hosted on Supabase, so other teams can access the data for their parts of the project.

This document summarizes what we completed in Sprint 1, the updates made during Sprint 2, and the database updates made during Sprint 3, and the final database status.

## 2. Sprint 1 Summary

During Sprint 1, we created the original database structure with 7 tables:

1. `schools`
2. `departments`
3. `courses`
4. `terms`
5. `offerings`
6. `prerequisite_groups`
7. `prerequisites`

These tables store course information, academic terms, course offerings, and prerequisite relationships.

We also worked on importing course information from the JHU SIS API into our local PostgreSQL database.

For prerequisites, we created two tables to support AND/OR conditions and nested prerequisite groups. This allows us to represent more complicated prerequisite requirements, such as `(Course A AND Course B) OR Course C`.

After setting up the local database, we migrated the 7 tables and their data to Supabase.

At the time of the original Sprint 1 documentation (October 9), the database contained:

- 13 schools
- 26 departments
- 566 courses
- 8 terms
- 889 offerings
- 57 prerequisite groups
- 119 prerequisites

These numbers are from the original Sprint 1 snapshot, not the current database totals.

The following sections focus on the changes made during Sprints 2 and 3.

## 3. Sprint 2 Updates

### 3.1 Degree Requirement Schema

During Sprint 2, we added 4 new tables to support degree requirements. We started with the Johns Hopkins Computer Science B.S. program, but the same database structure can also be used for other majors, such as Mathematics and Physics.

The new tables are connected to our existing `departments` and `courses` tables, so we can reuse the course information we already imported instead of storing the same data again.

**New Tables**

1. `degree_programs`

   Stores information about each degree program, such as the program name, degree type, department, catalog year, and total credits required.

2. `degree_requirement_groups`

   Organizes degree requirements into categories, such as CS Core, Mathematics, Basic Sciences, and Electives. It also supports nested groups using `parent_group_id`.

3. `degree_requirements`

   Stores the requirements students need to complete, such as a minimum number of courses or credits.

4. `degree_requirement_courses`

   Connects degree requirements to the courses in our existing `courses` table. A requirement can include multiple eligible courses, and a course can be connected to multiple requirements.

**How It Works**

The system starts with a degree program, finds its requirement groups, checks the requirements in each group, and then finds the courses that can satisfy those requirements.

For example:

`Computer Science B.S. → Mathematics → Minimum 16 credits → Eligible courses`

If a student has completed 13 eligible mathematics credits, the system can determine that the student still needs 3 more credits.

Some degree requirements may also involve different course combinations, similar to the AND/OR prerequisite structure we created during Sprint 1.

**Implementation**

All 4 tables were created and tested in our local PostgreSQL database before being migrated to Supabase.

We also verified the table relationships and foreign key constraints to make sure the new tables connect correctly to the existing database.

The implementation and migration were completed during Sprint 2.

### 3.2 CS B.S. Sample Data

After creating the 4 new tables, we imported sample degree requirement data for the Johns Hopkins Computer Science B.S. program to test how the tables work together.

We added a total of 33 records:

| Table | Records |
|---|---:|
| `degree_programs` | 1 |
| `degree_requirement_groups` | 12 |
| `degree_requirements` | 10 |
| `degree_requirement_courses` | 10 |
| **Total** | **33** |

The sample data includes the Computer Science B.S. program, requirement groups, and course mappings.

For example, the program can have different requirement groups, such as CS Core, Mathematics, Basic Sciences, and Electives. Each group can contain requirements that specify how many courses or credits a student needs to complete.

The `degree_requirement_courses` table connects these requirements to the courses already stored in our database.

**Testing and Verification**

After importing the sample data, we checked the relationships between the 4 new tables and the existing tables.

The sample data was also migrated to Supabase.

**Note:** These records are sample data used to test the database structure. They do not represent the complete graduation requirements for the Computer Science B.S. program. More requirements can be added later.

### 3.3 Course Description Updates

During Sprint 2, we also worked on adding course descriptions from the JHU SIS API to our existing `courses` table.

We imported a total of **473 course descriptions** into Supabase.

The descriptions provide more information about what each course covers. We updated the existing `course_description` column instead of creating a new table.

**Note:** Not all courses in our database have descriptions yet. Some descriptions may be missing from the JHU SIS API, and additional descriptions can be imported later if needed.

### 3.4 Database Verification and Security

After implementing the new degree requirement tables and importing the sample data, we performed several checks to make sure the database was working correctly.

**Database Verification**

- Verified the relationships between the new tables and existing tables.
- All foreign key and database integrity checks passed.
- Synchronized the ID sequences for all 4 new tables to prevent conflicts when inserting new records.
- Confirmed that the new tables and sample data were successfully migrated to Supabase.

## 4. Sprint 3 Updates

### 4.1 User Management Schema

During Sprint 3, we added 4 new tables to support user management and student academic history. These tables allow the other teams to access student information for prerequisite evaluation, course planning, and degree evaluation.

**New Tables**

| Table | Description |
|---|---|
| `users` | Stores user information, including first name, last name, email, and role. The user ID is connected to Supabase Authentication. |
| `student_profiles` | Stores student-specific information, including student number, student type, degree program, admission year, catalog year, and expected graduation date. |
| `course_history` | Stores courses taken by students, including the course, term, grade, status, and credits earned. |
| `external_credits` | Stores transfer and AP credits, including original course or exam information, equivalent courses, awarded credits, and approval status. |

**User Types**

We use three user roles: student, counselor, and admin. Students are further divided into regular and transfer students in the `student_profiles` table.

**Table Relationships**

- Each user can have one student profile if the user is a student.
- Each student profile can be connected to a degree program.
- Each student can have multiple course history and external credit records.
- Course history records reference the existing `courses` and `terms` tables.
- External credit records can reference an equivalent course in the existing `courses` table. An equivalent course is not required to store an external credit record.

This structure allows us to reuse existing course information and store academic history separately from user information.

### 4.2 User and Student Sample Data

After creating the new tables, we imported sample user and academic history information to support testing and integration with Teams B and C.

The database structure supports regular students, transfer students, completed courses, repeated courses, and external credits such as transfer and AP credits.

The sample records are intended for development and testing. They do not represent a complete set of actual student academic records.

### 4.3 Grading System Updates

During Sprint 3, we updated the minimum-grade values in the `prerequisites` and `degree_requirements` tables to follow the grading system agreed upon by the teams.

The minimum-grade scale is A, B, C, D, and F. Plus and minus grades were converted to their base letter grades. For example, C+ and C- were converted to C.

| Table | Before | After |
|---|---|---|
| `prerequisites` | 3 C+, 116 NULL | 3 C, 116 NULL |
| `degree_requirements` | 8 C-, 2 C+, 4 NULL | 10 C, 4 NULL |

These counts reflect the grading update on November 22, not necessarily the final record totals.

We also added CHECK constraints to prevent invalid minimum-grade values. NULL values are retained when no minimum grade is specified.

**Agreed Grading Rules**

- The grade order is A > B > C > D > F.
- The best grade is used when a student repeats a course.
- P (Pass) satisfies a minimum grade of C or below.
- W (Withdrawal) and I (Incomplete) do not count as course completion.
- Approved external credits with an equivalent course can be considered by the evaluation logic according to the applicable requirements.
- Transfer credits without an equivalent course can be stored but are not used for prerequisite checks or course planning.

The `course_history` table supports A, B, C, D, F, P, W, and I. The rules above describe the agreed evaluation behavior; the database constraints alone do not implement all evaluation logic.

### 4.4 Database Security and RLS

We enabled Row Level Security (RLS) in Supabase for the following tables:

- `users`
- `student_profiles`
- `course_history`
- `external_credits`

We also created the `current_user_role()` function to support role-based access policies.

| Role | Intended access to academic history |
|---|---|
| Student | View their own academic history and profile. |
| Counselor | View student profiles and academic history; manage transfer history where authorized. |
| Admin | Manage catalog and equivalency information, but not view or edit student academic history through the application role. |

The implemented SELECT policies allow students to view their own information and counselors to view student information. Anonymous access to the four user-related tables was revoked, and SELECT access was granted to authenticated users, subject to RLS.

Counselor write access is an agreed requirement; the final write policies should be verified separately. The application admin role is different from the Supabase database owner or service role.

### 4.5 Database Integration

The existing course catalog, degree requirements, user profiles, course history, and external credit data are available to support integration with Teams B and C.

Team A maintains the catalog and prerequisite data and the shared academic history structure. Team B is responsible for storing and managing generated student plans, including adding, retrieving, and deleting plan records. Plan storage is separate from the Team A database components documented here.

## 5. Final Database Status

At the end of Sprint 3, Team A's database structure contains 15 application tables: 7 from Sprint 1, 4 from Sprint 2, and 4 from Sprint 3. This count excludes Supabase internal tables and tables created by other teams.

| Component | Tables | Sprint |
|---|---|---|
| Course catalog and offerings | `schools`, `departments`, `courses`, `terms`, `offerings` | 1 |
| Prerequisites | `prerequisite_groups`, `prerequisites` | 1 |
| Degree requirements | `degree_programs`, `degree_requirement_groups`, `degree_requirements`, `degree_requirement_courses` | 2 |
| Users and academic history | `users`, `student_profiles`, `course_history`, `external_credits` | 3 |
| **Total** | **15 tables** | |

### 5.1 Database Growth and Current Record Counts

The following counts were confirmed for the final documentation. The Sprint 1 column represents the original October 9 snapshot.

| Component | Sprint 1 | Latest confirmed count |
|---|---:|---:|
| Database tables | 7 | 15 |
| Courses | 566 | 2,293 |
| Course offerings | 889 | 5,996 |
| Course descriptions imported | — | 473 |
| Degree requirements | N/A | 14 |

The four user-related tables contain the following sample records:

| Table | Records |
|---|---:|
| `users` | 2 |
| `student_profiles` | 1 |
| `course_history` | 3 |
| `external_credits` | 1 |
| **Total** | **7** |

These sample records support testing of course planning, prerequisite evaluation, and graduation eligibility using student academic history and external credits.

### 5.2 Completed Work

- Created the course catalog, prerequisite, and degree requirement database structure.
- Imported course information, offerings, course descriptions, and sample degree requirements.
- Added user management and academic history tables.
- Imported sample user and academic history data for integration.
- Updated the minimum-grade values and added grade constraints.
- Enabled RLS and implemented role-based read access for the user-related tables.
- Updated the database documentation to reflect Sprint 3 changes.

## 6. Known Limitations and Future Work

- The database contains partial JHU catalog data. Some fields may be missing because the information was not available in the imported API data.
- The CS B.S. degree requirements are sample records and do not represent the complete graduation requirements. More programs and requirements can be added later.
- Additional transfer and AP equivalencies can be added as needed. External credits without an equivalent course are retained for reference.
- Current GPA support can be added in the future if needed for degree evaluation.
- Continue updating course information and offerings as new data becomes available.

## 7. References

- Johns Hopkins University SIS API — source of imported course information.