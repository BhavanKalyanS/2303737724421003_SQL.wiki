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



