# Project-2

use practice;

create table customers (customerid int primary key, firstname varchar(100), lastname varchar(100), email varchar(100), registrationdate date);

create table orders (orderid int primary key, customerid int, orderdate date, totalamount decimal(10,2), foreign key (customerid) references customers(customerid));

create table employees (employeeid int primary key, firstname varchar(100), lastname varchar(100), department varchar(100), hiredate date, salary decimal(10,2));

insert into customers values (1,'John','Doe','john.doe@email.com','2022-03-15'),
							 (2,'Jane','Smith','jane.smith@email.com','2021-11-02');

insert into orders values (101,1,'2023-07-01',150.50),
					  	  (102,2,'2023-07-03',200.75);

insert into employees values (1,'Mark','Johnson','Sales','2020-01-15',50000),
							 (2,'Susan','Lee','HR','2021-03-20',55000);

select * from orders inner join customers on orders.customerid=customers.customerid;

select * from customers left join orders on customers.customerid=orders.customerid;

select * from customers right join orders on customers.customerid=orders.customerid;

select * from customers left join orders on customers.customerid=orders.customerid union select * from customers right join orders on customers.customerid=orders.customerid;

select distinct customers.* from customers join orders on customers.customerid=orders.customerid where orders.totalamount>(select avg(totalamount) from orders);

select * from employees where salary>(select avg(salary) from employees);

select orderdate,year(orderdate),month(orderdate) from orders;

select orderdate,datediff(curdate(),orderdate) as days from orders;

select date_format(orderdate,'%d-%b-%Y') as formatted_date from orders;

select concat(firstname,' ',lastname) as fullname from customers;

select upper(firstname),lower(lastname) from customers;

select trim(email) from customers;

select orderid,totalamount,sum(totalamount) over(order by orderdate,orderid) from orders;

select orderid,totalamount,rank() over(order by totalamount desc)  from orders;
