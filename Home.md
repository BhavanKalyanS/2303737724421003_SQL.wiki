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

![6](https://github.com/user-attachments/assets/fbe9e422-a3f5-485f-af6b-17d1469e491b)

7.
SELECT * FROM employee WHERE emp_salary > 90000;

![7](https://github.com/user-attachments/assets/9490c900-3485-4508-8b3d-635e40f3a6f5)

8.
SELECT * FROM employee WHERE dept_id IN (1, 2);

![8](https://github.com/user-attachments/assets/c6d5cbe6-473d-4872-a289-9f32aa767ca5)

9.
SELECT * FROM employee WHERE dept_id NOT IN (3, 4);

![9](https://github.com/user-attachments/assets/bfd97e81-4cc6-4dc9-acc4-9b7f914694ed)

10.
SELECT * FROM employee WHERE emp_salary BETWEEN 80000 AND 95000;

![10](https://github.com/user-attachments/assets/306661fb-d87a-4d0e-9e13-ff4f32e61aef)

11.
SELECT * FROM employee WHERE emp_salary BETWEEN 90000 AND 110000 AND dept_id = 4;

![11](https://github.com/user-attachments/assets/c2a38872-1b53-4808-9299-ebdccd35c835)

12.
SELECT * FROM employee WHERE emp_name LIKE '%a%';

![12](https://github.com/user-attachments/assets/bef76f41-42dd-4078-8c33-bb694a9b925a)

13.
SELECT * FROM employee WHERE emp_name NOT LIKE '%o%';

![13](https://github.com/user-attachments/assets/47878a5e-4fe4-437e-b407-0f4013e53ac7)

14.
SELECT * FROM employee WHERE emp_name LIKE '%n%';

![14](https://github.com/user-attachments/assets/0fb7dd78-fbc5-47be-9257-e02c3170b600)

15.
SELECT * FROM employee WHERE emp_name LIKE 'A%';

![15](https://github.com/user-attachments/assets/9632bfd2-18d7-4f18-8299-e35efc044a0e)

16.
UPDATE employee SET emp_salary = emp_salary * 1.10;

![16](https://github.com/user-attachments/assets/8f237e0c-c831-4f5b-820a-b9ec8402f512)

17.
SELECT * FROM employee LIMIT 5;

![17](https://github.com/user-attachments/assets/2bbb7aeb-e9d1-4cb8-a854-a44d38589836)

18.
DELETE FROM employee WHERE emp_id = 5;

![18](https://github.com/user-attachments/assets/a63da407-373d-4531-9f74-9b46da8957ec)

19.
SELECT DISTINCT dept_id FROM employee;

![20](https://github.com/user-attachments/assets/73568925-3c1e-4896-b935-5b497ce5bedb)

20.
SELECT * FROM employee ORDER BY emp_salary;

![19A](https://github.com/user-attachments/assets/80b5a725-9ace-4d35-82b6-84984e944179)

21.
SELECT emp_id, emp_name, emp_salary FROM employee ORDER BY emp_salary DESC;

![WhatsApp Image 2024-11-04 at 20 02 20 (1)](https://github.com/user-attachments/assets/aaed858c-df25-44b2-89bd-5dc9c2d6cb4f)

22.
SELECT * FROM employee ORDER BY emp_salary, dept_id;

![WhatsApp Image 2024-11-04 at 20 02 20 (5)](https://github.com/user-attachments/assets/a39c74c3-b1e7-45c8-b099-86c43ecb6db1)

23.
SELECT * FROM employee WHERE dept_id = 1 ORDER BY emp_salary;

![WhatsApp Image 2024-11-04 at 20 02 20 (3)](https://github.com/user-attachments/assets/eb81aaa3-f2c5-4eee-b691-d932d591a939)

24.
SELECT * FROM employee ORDER BY emp_salary;

![WhatsApp Image 2024-11-04 at 20 02 20 (4)](https://github.com/user-attachments/assets/d2bbc4f5-e021-460f-b935-d197588e3787)

25.
SELECT * FROM employee ORDER BY (CASE dept_id WHEN 1 THEN 1 WHEN 2 THEN 2 WHEN 3 THEN 3 WHEN 4 THEN 4 ELSE 10 END);

26.
SELECT * FROM employee ORDER BY (CASE dept_id WHEN 1 THEN 1 WHEN 2 THEN 2 WHEN 3 THEN 3 WHEN 4 THEN 4 ELSE 10 END), emp_name;

27.
SELECT COUNT(*) AS employee_count FROM employee;

![WhatsApp Image 2024-11-04 at 20 02 20 (7)](https://github.com/user-attachments/assets/d9f32889-d79f-4943-acdd-545485c2568b)

28.
SELECT COUNT(*) AS total_hr FROM employee WHERE dept_id = 1;

![WhatsApp Image 2024-11-04 at 20 02 20 (8)](https://github.com/user-attachments/assets/b953e822-5280-41ef-95d9-01148c5c4b91)

29.
SELECT AVG(emp_salary) AS average_salary FROM employee WHERE dept_id = 1;

![WhatsApp Image 2024-11-04 at 20 02 20 (9)](https://github.com/user-attachments/assets/feb8a75d-6440-42d4-956d-ee8619ba5bbf)

30.
SELECT SUM(emp_salary) AS total_salary FROM employee WHERE dept_id = 1;


31.
SELECT MAX(emp_salary) AS max_salary FROM employee WHERE dept_id = 1;

![WhatsApp Image 2024-11-04 at 20 02 20 (10)](https://github.com/user-attachments/assets/d31c908d-f44c-4eb1-b9b0-01fe71984cfc)

32.
SELECT MIN(emp_salary) AS min_salary FROM employee WHERE dept_id = 1;

![WhatsApp Image 2024-11-04 at 20 02 20 (14)](https://github.com/user-attachments/assets/4cb20d59-e31f-4ba9-b30a-3e4c30e73619)

33.
SELECT * FROM employee WHERE emp_salary > (SELECT AVG(emp_salary) FROM employee);


34.
SELECT * FROM employee WHERE emp_salary < (SELECT AVG(emp_salary) FROM employee);

![WhatsApp Image 2024-11-04 at 20 02 20 (12)](https://github.com/user-attachments/assets/c6c1fcf0-68b0-4b40-ba46-9402011b9c7f)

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
SELECT 
    e.emp_id,
    e.emp_name,
    e.emp_salary,
    d.dept_name
FROM 
    employee e
INNER JOIN 
    department d ON e.dept_id = d.dept_id;

![Screenshot (22)](https://github.com/user-attachments/assets/9f543b1d-0cbb-42ed-9089-51403f14648b)

42.
SELECT 
    e.emp_id,
    e.emp_name,
    e.emp_salary,
    d.dept_name
FROM 
    employee e
LEFT JOIN 
    department d ON e.dept_id = d.dept_id;

![Screenshot (23)](https://github.com/user-attachments/assets/283c5001-3fbb-4466-a819-da930e210516)

43.
GRANT SELECT, INSERT, UPDATE ON employee TO user_name;

44.
REVOKE UPDATE ON employee FROM user_name;

45.
BEGIN;

UPDATE employee SET emp_salary = emp_salary * 1.10 WHERE dept_id = 1;  

COMMIT;

46.
BEGIN;

UPDATE employee SET emp_salary = emp_salary * 2 WHERE dept_id = 1; 

ROLLBACK;

47.
BEGIN;

UPDATE employee SET emp_salary = emp_salary * 1.10 WHERE dept_id = 1; 
SAVEPOINT after_hr_increase;
UPDATE employee SET emp_salary = emp_salary * 1.05 WHERE dept_id = 2;  
ROLLBACK TO after_hr_increase;
COMMIT;
