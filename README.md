### Use Case: Student Records System
The system tracks **students**, **courses**, **enrollments**, and **departments** for a university. It’s designed to manage student info, their course registrations, and academic departments, with relationships to ensure data integrity. We’ll include:
- **Tables**: Students, Courses, Departments, Enrollments.
- **Constraints**: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE.
- **Relationships**: 
  - One-to-Many: One department has many courses.
  - Many-to-Many: Students and courses (via Enrollments table).
  - One-to-One: Each student has a unique email.


### Explanation of the Schema
This schema is a lean, mean machine for managing student records, built to handle real-world academic needs with zero bloat. Here’s the breakdown:

1. **Departments Table**:
   - **Purpose**: Stores academic departments (e.g., "Computer Science", "Physics").
   - **Columns**:
     - `department_id`: Auto-incrementing primary key.
     - `department_name`: Department name (e.g., "Mathematics"), required.
     - `department_code`: Unique code (e.g., "MATH"), required and unique.
     - `created_at`: Timestamp for record creation.
   - **Constraints**: PRIMARY KEY on `department_id`, UNIQUE on `department_code`, NOT NULL on name and code.

2. **Students Table**:
   - **Purpose**: Tracks student info with unique identifiers.
   - **Columns**:
     - `student_id`: Auto-incrementing primary key.
     - `first_name`, `last_name`: Required name fields.
     - `email`: Unique for each student (e.g., "john.doe@university.com").
     - `date_of_birth`: Optional DOB for flexibility.
     - `created_at`: Timestamp.
   - **Constraints**: PRIMARY KEY on `student_id`, UNIQUE on `email`, NOT NULL on names and email.

3. **Courses Table**:
   - **Purpose**: Stores course details, linked to departments.
   - **Columns**:
     - `course_id`: Auto-incrementing primary key.
     - `course_name`: Course title (e.g., "Introduction to Algorithms"), required.
     - `course_code`: Unique code (e.g., "CS101"), required.
     - `department_id`: Links to `departments`, required.
     - `credits`: Positive integer for course credits.
     - `created_at`: Timestamp.
   - **Constraints**: PRIMARY KEY on `course_id`, UNIQUE on `course_code`, FOREIGN KEY to `departments` with `ON DELETE RESTRICT` (prevents deleting a department with active courses), CHECK for positive credits.

4. **Enrollments Table**:
   - **Purpose**: Manages the Many-to-Many relationship between students and courses.
   - **Columns**:
     - `enrollment_id`: Auto-incrementing primary key.
     - `student_id`, `course_id`: Foreign keys linking to `students` and `courses`.
     - `enrollment_date`: Date of enrollment, required.
     - `grade`: Optional grade (e.g., "A", "B+").
     - `created_at`: Timestamp.
   - **Constraints**: PRIMARY KEY on `enrollment_id`, FOREIGN KEYs to `students` and `courses` with `ON DELETE CASCADE` (deletes enrollments if student/course is removed), UNIQUE constraint on `(student_id, course_id)` to prevent duplicate enrollments.

**Relationships**:
- **One-to-Many**: One department can have many courses (`department_id` in `courses`).
- **Many-to-Many**: Students and courses are linked via `enrollments` (a student can take many courses, a course has many students).
- **One-to-One**: Implicitly enforced by UNIQUE on `students.email`.

---

### Installation and Usage Guidelines

#### Installation
1. **Set Up MySQL**:
   - Install MySQL if not already present:
     ```bash
     sudo apt update
     sudo apt install mysql-server
     ```
   - Start MySQL service:
     ```bash
     sudo systemctl start mysql
     ```
   - Log in to MySQL:
     ```bash
     mysql -u root -p
     ```

2. **Create the Database**:
   - Save the above SQL code as `student_records.sql`.
   - Run it in MySQL:
     ```sql
     SOURCE student_records.sql;
     ```
     - Or paste the contents directly into the MySQL prompt.
   - Verify creation:
     ```sql
     SHOW DATABASES;
     USE student_records;
     SHOW TABLES;
     ```

3. **Optional: Add Test Data**:
   To test the schema, insert sample data:
   ```sql
   -- Insert departments
   INSERT INTO departments (department_name, department_code) VALUES
   ('Computer Science', 'CS'),
   ('Mathematics', 'MATH');

   -- Insert students
   INSERT INTO students (first_name, last_name, email, date_of_birth) VALUES
   ('John', 'Doe', 'john.doe@university.com', '2000-05-15'),
   ('Jane', 'Smith', 'jane.smith@university.com', '2001-03-22');

   -- Insert courses
   INSERT INTO courses (course_name, course_code, department_id, credits) VALUES
   ('Introduction to Algorithms', 'CS101', 1, 3),
   ('Calculus I', 'MATH101', 2, 4);

   -- Insert enrollments
   INSERT INTO enrollments (student_id, course_id, enrollment_date, grade) VALUES
   (1, 1, '2025-09-01', 'A'),
   (2, 2, '2025-09-01', 'B+');
   ```

#### Usage
- **Access the Database**:
  - Use MySQL client or tools like phpMyAdmin, DBeaver, or MySQL Workbench to interact with `student_records`.
  - Query examples:
    - List all students: `SELECT * FROM students;`
    - Get courses in a department: `SELECT course_name FROM courses WHERE department_id = 1;`
    - View student enrollments: `SELECT s.first_name, c.course_name, e.grade FROM enrollments e JOIN students s ON e.student_id = s.student_id JOIN courses c ON e.course_id = c.course_id;`

- **Maintenance**:
  - Add new students, courses, or departments via `INSERT`.
  - Update records with `UPDATE` (e.g., `UPDATE students SET email = 'new.email@university.com' WHERE student_id = 1;`).
  - Delete with `DELETE` (e.g., `DELETE FROM enrollments WHERE student_id = 1;`—cascades remove enrollments if a student is deleted).
  - Constraints ensure integrity (e.g., can’t delete a department with courses due to `ON DELETE RESTRICT`).

- **Testing Integrity**:
  - Try inserting a duplicate email: `INSERT INTO students (first_name, last_name, email) VALUES ('Test', 'User', 'john.doe@university.com');`—fails due to UNIQUE.
  - Delete a student: `DELETE FROM students WHERE student_id = 1;`—removes their enrollments (CASCADE).
  - Try deleting a department with courses: `DELETE FROM departments WHERE department_id = 1;`—fails (RESTRICT).