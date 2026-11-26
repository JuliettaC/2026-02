```sql
-- parte 1 agregar valores
-- AD_ACADEMIC_SESSIONS
INSERT INTO ad_academic_sessions (id, name) VALUES (100, 'SPRING SESSION');
INSERT INTO ad_academic_sessions (id, name) VALUES (200, 'FALL SESSION');
INSERT INTO ad_academic_sessions (id, name) VALUES (300, 'SUMMER SESSION');

-- AD_DEPARTMENTS 
INSERT INTO ad_departments (id, name, head) VALUES (10, 'ACCOUNTING',       'MARK SMITH');
INSERT INTO ad_departments (id, name, head) VALUES (20, 'BIOLOGY',          'DAVE GOLD');
INSERT INTO ad_departments (id, name, head) VALUES (30, 'COMPUTER SCIENCE', 'LINDA BROWN');
INSERT INTO ad_departments (id, name, head) VALUES (40, 'LITERATURE',       'ANITA TAYLOR');

--  AD_PARENT_INFORMATION
ALTER TABLE ad_parent_information READ WRITE;
INSERT INTO ad_parent_information VALUES (600, 'NEIL',    'SMITH',  'DORIS', 'SMITH');
INSERT INTO ad_parent_information VALUES (610, 'WILLIAM', 'BEN',    'NITA',  'BEN');
INSERT INTO ad_parent_information VALUES (620, 'SEAN',    'TAYLOR', 'RHEA',  'TAYLOR');
INSERT INTO ad_parent_information VALUES (630, 'DAVE',    'CARMEN', 'CATHY', 'CARMEN');
INSERT INTO ad_parent_information VALUES (640, 'JOHN',    'AUDRY',  'JANE',  'AUDRY');

-- AD_STUDENTS 
INSERT INTO ad_students VALUES (720, 'JACK',   'SMITH',  DATE '2012-01-01', 'JSMITH@SCHOOL.EDU',  600);
INSERT INTO ad_students VALUES (730, 'NOAH',   'AUDRY',  DATE '2012-01-01', 'NAUDRY@SCHOOL.EDU',  640);
INSERT INTO ad_students VALUES (740, 'RHONDA', 'TAYLOR', DATE '2012-09-01', 'RTAYLOR@SCHOOL.EDU', 620);
INSERT INTO ad_students VALUES (750, 'ROBERT', 'BEN',    DATE '2012-03-01', 'RBEN@SCHOOL.EDU',    610);
INSERT INTO ad_students VALUES (760, 'JEANNE', 'BEN',    DATE '2012-03-01', 'JBEN@SCHOOL.EDU',    610);
INSERT INTO ad_students VALUES (770, 'MILLS',  'CARMEN', DATE '2013-04-01', 'MCARMEN@SCHOOL.EDU', 630);

-- AD_COURSES
INSERT INTO ad_courses VALUES (195, 'CELL BIOLOGY',                        200, 20, NULL,     NULL,       'BUILDING D', '401', 'MWF 9-10');
INSERT INTO ad_courses VALUES (190, 'PRINCIPLES OF ACCOUNTING',            100, 10, NULL,     NULL,       'BUILDING A', '101', 'MWF 12-1');
INSERT INTO ad_courses VALUES (191, 'INTRODUCTION TO BUSINESS LAW',        100, 10, NULL,     NULL,       'BUILDING B', '201', 'THUR 2-4');
INSERT INTO ad_courses VALUES (192, 'COST ACCOUNTING',                     100, 10, NULL,     NULL,       'BUILDING C', '301', 'TUES 5-7');
INSERT INTO ad_courses VALUES (193, 'STRATEGIC TAX PLANNING FOR BUSINESS', 100, 10, 'TAX123', 'PASSWORD', NULL,         NULL,  NULL);
INSERT INTO ad_courses VALUES (194, 'GENERAL BIOLOGY',                     200, 20, 'BIO123', 'PASSWORD', NULL,         NULL,  NULL);

-- AD_FACULTY
INSERT INTO ad_faculty VALUES (800, 'JILL',   'MILLER', 'JMILL@SCHOOL.EDU',  10000, 'HEALTH',               NULL, 20);
INSERT INTO ad_faculty VALUES (810, 'JAMES',  'BORG',   'JBORG@SCHOOL.EDU',  30000, 'HEALTH,DENTAL',        NULL, 10);
INSERT INTO ad_faculty VALUES (820, 'LYNN',   'BROWN',  'LBROWN@SCHOOL.EDU', NULL,  NULL,                   50,   30);
INSERT INTO ad_faculty VALUES (830, 'ARTHUR', 'SMITH',  'ASMITH@SCHOOL.EDU', NULL,  NULL,                   40,   10);
INSERT INTO ad_faculty VALUES (840, 'SALLY',  'JONES',  'SJONES@SCHOOL.EDU', 50000, 'HEALTH,DENTAL,VISION', NULL, 40);

-- AD_EXAM_TYPES
INSERT INTO ad_exam_types VALUES ('MCE', 'Multiple Choice Exams',    'CHOOSE MORE THAN ONE ANSWER');
INSERT INTO ad_exam_types VALUES ('TF',  'TRUE AND FALSE Exams',     'CHOOSE EITHER TRUE OR FALSE');
INSERT INTO ad_exam_types VALUES ('ESS', 'ESSAY Exams',              'WRITE PARAGRAPHS');
INSERT INTO ad_exam_types VALUES ('SA',  'SHORT ANSWER Exams',       'WRITE SHORT ANSWERS');
INSERT INTO ad_exam_types VALUES ('FIB', 'FILL IN THE BLANKS Exams', 'TYPE IN THE CORRECT ANSWER');

-- AD_EXAMS
INSERT INTO ad_exams VALUES (500, DATE '2013-09-12', 'MCE', 190);
INSERT INTO ad_exams VALUES (510, DATE '2013-09-15', 'SA',  191);
INSERT INTO ad_exams VALUES (520, DATE '2013-09-18', 'FIB', 192);
INSERT INTO ad_exams VALUES (530, DATE '2014-03-21', 'ESS', 193);
INSERT INTO ad_exams VALUES (540, DATE '2014-04-02', 'TF',  194);

-- AD_EXAM_RESULTS 
INSERT INTO ad_exam_results VALUES (720, 190, 500, 91);
INSERT INTO ad_exam_results VALUES (730, 195, 540, 87);
INSERT INTO ad_exam_results VALUES (730, 194, 530, 85);
INSERT INTO ad_exam_results VALUES (750, 195, 510, 97);
INSERT INTO ad_exam_results VALUES (750, 191, 520, 78);
INSERT INTO ad_exam_results VALUES (760, 192, 510, 70);
INSERT INTO ad_exam_results VALUES (720, 193, 520, 97);
INSERT INTO ad_exam_results VALUES (750, 192, 500, 60);
INSERT INTO ad_exam_results VALUES (760, 192, 540, 65);
INSERT INTO ad_exam_results VALUES (760, 191, 530, 60);

-- AD_STUDENT_ATTENDANCE
INSERT INTO ad_student_attendance VALUES (730, 200, 180, 11, 'Y');
INSERT INTO ad_student_attendance VALUES (740, 300, 180, 12, 'Y');
INSERT INTO ad_student_attendance VALUES (770, 300, 180, 13, 'Y');
INSERT INTO ad_student_attendance VALUES (720, 100, 180, 21, 'Y');
INSERT INTO ad_student_attendance VALUES (750, 100, 180, 14, 'Y');
INSERT INTO ad_student_attendance VALUES (760, 200, 180, 15, 'Y');

-- AD_STUDENT_COURSE_DETAILS
INSERT INTO ad_student_course_details VALUES (720, 190, 'A');
INSERT INTO ad_student_course_details VALUES (750, 192, 'A');
INSERT INTO ad_student_course_details VALUES (760, 190, 'B');
INSERT INTO ad_student_course_details VALUES (770, 194, 'A');
INSERT INTO ad_student_course_details VALUES (720, 193, 'B');
INSERT INTO ad_student_course_details VALUES (730, 191, 'C');
INSERT INTO ad_student_course_details VALUES (740, 195, 'F');
INSERT INTO ad_student_course_details VALUES (760, 192, 'C');
INSERT INTO ad_student_course_details VALUES (770, 192, 'D');
INSERT INTO ad_student_course_details VALUES (770, 193, 'F');

-- AD_FACULTY_COURSE_DETAILS
INSERT INTO ad_faculty_course_details VALUES (800, 192, 3);
INSERT INTO ad_faculty_course_details VALUES (800, 193, 4);
INSERT INTO ad_faculty_course_details VALUES (800, 190, 5);
INSERT INTO ad_faculty_course_details VALUES (800, 191, 3);
INSERT INTO ad_faculty_course_details VALUES (810, 194, 4);
INSERT INTO ad_faculty_course_details VALUES (810, 195, 5);

-- AD_FACULTY_LOGIN_DETAILS
-- 01-JUN-17 05.10.39 PM = 2017-06-01 17:10:39
INSERT INTO ad_faculty_login_details VALUES (800, TIMESTAMP '2017-06-01 17:10:39');
INSERT INTO ad_faculty_login_details VALUES (800, TIMESTAMP '2017-06-01 17:13:15');
INSERT INTO ad_faculty_login_details VALUES (810, TIMESTAMP '2017-06-01 17:13:21');
INSERT INTO ad_faculty_login_details VALUES (840, TIMESTAMP '2017-06-01 17:13:26');
INSERT INTO ad_faculty_login_details VALUES (820, TIMESTAMP '2017-06-01 17:13:31');
INSERT INTO ad_faculty_login_details VALUES (830, TIMESTAMP '2017-06-01 17:13:36');

COMMIT;
-- parte 2
-- 1. Agregar la columna DETAILS (VARCHAR2(50), admite nulos)
ALTER TABLE ad_faculty_login_details ADD (details VARCHAR2(50));

-- 2. Consultar los LOGIN_DATE_TIME (son parte de la llave primaria)
SELECT faculty_id, login_date_time FROM ad_faculty_login_details;

-- 3. Actualizar al menos 2 registros
UPDATE ad_faculty_login_details
SET    details = 'Inicio de sesion desde laboratorio'
WHERE  faculty_id = 800
AND    login_date_time = TIMESTAMP '2017-06-01 17:10:39';

UPDATE ad_faculty_login_details
SET    details = 'Inicio de sesion desde oficina'
WHERE  faculty_id = 810
AND    login_date_time = TIMESTAMP '2017-06-01 17:13:21';

COMMIT;

-- 4. Verificar que DETAILS se actualizo
SELECT * FROM ad_faculty_login_details;

```

6.5
```sql
--parte 1
CREATE TABLE AD_STUDENT_TEST_DETAILS
(
    STUDENT_ID        NUMBER NOT NULL,
    FIRST_NAME        VARCHAR2(50),
    STUDENT_REG_YEAR  DATE
);

ALTER TABLE AD_STUDENT_TEST_DETAILS ADD (EMAIL_ADDR VARCHAR2(100) UNIQUE);
SAVEPOINT ALTER_DONE;
ROLLBACK;

```