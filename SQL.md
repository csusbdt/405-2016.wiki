## Instructions

If you don't already have one, create a free account on Code School and complete their [Try SQL tutorial](https://www.codeschool.com/courses/try-sql).

Do the SQL tutorial at Code School.

Once you have finished, make your Code School profile page public so I can verify that you completed the work. There is a button near the upper right hand side of the report card page that lets you set your report card to public.  If I can not view your report card, you will not receive credit for this part of the assignment so make sure that you make it public.  To check that your report card is public, log out of code school and see if you can view your report card by following the link that you plan to send me.  Here is [my report card](http://www.codeschool.com/users/csusbdt) for example.

Read [the documentation on how to create and use a MySQL database on Cloud9](https://docs.c9.io/docs/setup-a-database).  Create a sample database named _store_ that is modeled after the idea of a store that has to keep track of an inventory and its employees.  Create this database so that it contains 2 tables with the following structures.

_employees table_

| name          | salary |
| --------------|--------|
| Mick Jagg     | 32000  |
| Seth Mitts    | 24000  |
| Unpaid Intern | NULL   |

_inventory table_

| id   | name           | quantity |
|------|----------------|----------|
|    1 | Beds           |        3 |
|    2 | Chairs         |        0 |
|    3 | Tables         |       12 |

This example was contributed by Mark Martinez.

## Command Line Notes

To start and stop the MySQL server:

    mysql-ctl start
    mysql-ctl stop

To open the MySQL command line interface:

    mysql-ctl cli

Other useful information about managing your Cloud9 MySQL server can be found in [Setting Up MySQL](https://docs.c9.io/docs/setting-up-mysql).

## Submission

To complete this assignment, email me a link to your public Code School report card and a link to your Cloud9 workspace so I can check that you created the database with the structure given above.

## Additional

The Code School tutorial is just an introduction to get you started.  Other SQL capabilities that you should learn about at an early stage include the following.

* primary keys
* foreign keys

The following are also important to learn about fairly early.

* SQL join clause
* transactions

Redundancy is an important topic when systems require high availability.  Crash recovery is important if preservation of the data is essential.  And for systems with large tables, you might need to look at sharding.  If you want to work with databases, you need to do a lot of research to build your knowledge and do experiments to attain full mastery.

## <s>Exam Questions</s>

There are no exams in this course.

<s>Consider the following table of data.</s>

_inventory_

| id   | name           | quantity |
|------|----------------|----------|
|    1 | Beds           |        3 |
|    2 | Chairs         |        2 |

Write the SQL statements need to create the inventory table and insert the 2 rows of data show above.

Write the SQL statement needed to retrieve the names of inventory items for which the store has 0 quantity.

Write the SQL statement needed to change the number of beds in the inventory table to 9.

Write the SQL statement that removes the row from the inventory table with id equal to 99.

Write the SQL statement needed to display all fields of data for the inventory items whose quantity is larger than 0.

Write the SQL statement that deletes the inventory table from the database.

