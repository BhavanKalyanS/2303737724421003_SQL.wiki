1.
CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(30)
);

![Screenshot (2)](https://github.com/user-attachments/assets/622d484f-399c-4965-b9fb-d9a718564604)

2.
INSERT INTO department VALUES (1, 'HR');
INSERT INTO department VALUES (2, 'Finance');
INSERT INTO department VALUES (3, 'IT');
INSERT INTO department VALUES (4, 'Sales');

![Screenshot (3)](https://github.com/user-attachments/assets/4392c3ab-7aeb-4feb-a1f3-0b3e72e4f2fb)

3.
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30),
    emp_salary DECIMAL(10,2),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

![Screenshot (4)](https://github.com/user-attachments/assets/d38efd93-30b3-48af-8090-90529624368d)

4.
INSERT INTO employee VALUES (1, 'Alice', 85000.00, 1);
INSERT INTO employee VALUES (2, 'Bob', 95000.00, 2);
INSERT INTO employee VALUES (3, 'Charlie', 78000.00, 3);
INSERT INTO employee VALUES (4, 'Diana', 105000.00, 4);
INSERT INTO employee VALUES (5, 'Ethan', 92000.00, 1);
INSERT INTO employee VALUES (6, 'Fiona', 88000.00, 2);
INSERT INTO employee VALUES (7, 'George', 76000.00, 3);
INSERT INTO employee VALUES (8, 'Hannah', 99000.00, 4);

![Screenshot (5)](https://github.com/user-attachments/assets/82355ce4-b1ca-477d-b61c-cf81279c9bc2)

5.
SELECT * FROM employee;

![Screenshot (6)](https://github.com/user-attachments/assets/0437f4a4-fa99-42a6-b82b-95741abd3434)


