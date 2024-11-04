1.
CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(30)
);

![Annotation 2024-11-04 023018](https://github.com/user-attachments/assets/fd793868-f509-4311-85c7-a9a1c499d1a0)

2.
INSERT INTO department VALUES (1, 'HR');
INSERT INTO department VALUES (2, 'Finance');
INSERT INTO department VALUES (3, 'IT');
INSERT INTO department VALUES (4, 'Sales');

![2](https://github.com/user-attachments/assets/69c19732-1a67-41b3-906b-42bf31a73b4e)

3.
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30),
    emp_salary DECIMAL(10,2),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

![3](https://github.com/user-attachments/assets/3136179d-ab5a-4cac-963a-600c8a99411d)

4.
INSERT INTO employee VALUES (1, 'Alice', 85000.00, 1);
INSERT INTO employee VALUES (2, 'Bob', 95000.00, 2);
INSERT INTO employee VALUES (3, 'Charlie', 78000.00, 3);
INSERT INTO employee VALUES (4, 'Diana', 105000.00, 4);
INSERT INTO employee VALUES (5, 'Ethan', 92000.00, 1);
INSERT INTO employee VALUES (6, 'Fiona', 88000.00, 2);
INSERT INTO employee VALUES (7, 'George', 76000.00, 3);
INSERT INTO employee VALUES (8, 'Hannah', 99000.00, 4);

![4](https://github.com/user-attachments/assets/c75a1dcc-744d-4f7e-8b54-c19fe926bdfa)

5.
SELECT * FROM employee;

![5](https://github.com/user-attachments/assets/07cc5072-7726-4745-8465-f31bf91ee005)

6.
SELECT * FROM employee WHERE emp_name = 'Ethan';

7.
SELECT * FROM employee WHERE emp_salary > 90000;

8.
SELECT * FROM employee WHERE dept_id IN (1, 2);

9.
SELECT * FROM employee WHERE dept_id NOT IN (3, 4);

10.
SELECT * FROM employee WHERE emp_salary BETWEEN 80000 AND 95000;

11.
SELECT * FROM employee WHERE emp_salary BETWEEN 90000 AND 110000 AND dept_id = 4;

12.
SELECT * FROM employee WHERE emp_name LIKE '%a%';

13.
SELECT * FROM employee WHERE emp_name NOT LIKE '%o%';

14.
SELECT * FROM employee WHERE emp_name LIKE '%n%';

15.
SELECT * FROM employee WHERE emp_name LIKE 'A%';

16.
UPDATE employee SET emp_salary = emp_salary * 1.10;

17.
SELECT * FROM employee LIMIT 5;

18.
DELETE FROM employee WHERE emp_id = 5;

19.
SELECT DISTINCT dept_id FROM employee;

20.
SELECT * FROM employee ORDER BY emp_salary;

21.
SELECT emp_id, emp_name, emp_salary FROM employee ORDER BY emp_salary DESC;

22.
SELECT * FROM employee ORDER BY emp_salary, dept_id;

23.
SELECT * FROM employee WHERE dept_id = 1 ORDER BY emp_salary;

24.
SELECT * FROM employee ORDER BY emp_salary;

25.
SELECT * FROM employee ORDER BY (CASE dept_id WHEN 1 THEN 1 WHEN 2 THEN 2 WHEN 3 THEN 3 WHEN 4 THEN 4 ELSE 10 END);

26.
SELECT * FROM employee ORDER BY (CASE dept_id WHEN 1 THEN 1 WHEN 2 THEN 2 WHEN 3 THEN 3 WHEN 4 THEN 4 ELSE 10 END), emp_name;

27.
SELECT COUNT(*) AS employee_count FROM employee;

28.
SELECT COUNT(*) AS total_hr FROM employee WHERE dept_id = 1;

29.
SELECT AVG(emp_salary) AS average_salary FROM employee WHERE dept_id = 1;

30.
SELECT SUM(emp_salary) AS total_salary FROM employee WHERE dept_id = 1;

31.
SELECT MAX(emp_salary) AS max_salary FROM employee WHERE dept_id = 1;

32.
SELECT MIN(emp_salary) AS min_salary FROM employee WHERE dept_id = 1;

33.
SELECT * FROM employee WHERE emp_salary > (SELECT AVG(emp_salary) FROM employee);

34.
SELECT * FROM employee WHERE emp_salary < (SELECT AVG(emp_salary) FROM employee);

35.
SELECT * FROM employee WHERE emp_salary = (SELECT AVG(emp_salary) FROM employee);

36.
SELECT * FROM employee WHERE emp_salary > (SELECT AVG(emp_salary) FROM employee WHERE dept_id = 1) AND dept_id = 1;

37.
SELECT * FROM employee WHERE emp_salary < (SELECT AVG(emp_salary) FROM employee WHERE dept_id = 1) AND dept_id = 1;

38.
SELECT * FROM employee WHERE emp_salary = (SELECT AVG(emp_salary) FROM employee WHERE dept_id = 1) AND dept_id = 1;

39.
SELECT * FROM employee WHERE emp_salary > (SELECT AVG(emp_salary) FROM employee WHERE dept_id = 1) AND dept_id = 1;

40.
SELECT * FROM employee WHERE emp_salary < (SELECT AVG(emp_salary) FROM employee WHERE dept_id = 1) AND dept_id = 1;

41.
GRANT SELECT, INSERT, UPDATE ON employee TO user_name;

42.
REVOKE UPDATE ON employee FROM user_name;

43.
BEGIN;

UPDATE employee SET emp_salary = emp_salary * 1.10 WHERE dept_id = 1;  

COMMIT;

44.
BEGIN;

UPDATE employee SET emp_salary = emp_salary * 1.10 WHERE dept_id = 1; 

ROLLBACK;

45.
BEGIN;

UPDATE employee SET emp_salary = emp_salary * 1.10 WHERE dept_id = 1; 
SAVEPOINT after_hr_increase;
UPDATE employee SET emp_salary = emp_salary * 1.05 WHERE dept_id = 2;  
ROLLBACK TO after_hr_increase;
COMMIT;
