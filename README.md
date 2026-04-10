# Appliquer-des-filtres-aux-requ-tes-SQL

Project Description

This project demonstrates the use of SQL queries with filters to retrieve specific information from a database. The goal is to showcase how SQL can be applied to extract meaningful insights by narrowing down results based on conditions.

Retrieve After Hours Failed Login Attempts

SELECT *
FROM LoginAttempts
WHERE status = 'failed'
  AND (TIME(login_time) < '08:00:00' OR TIME(login_time) > '18:00:00');

Description: This query retrieves all failed login attempts that occurred outside regular business hours (before 8 AM or after 6 PM).

Retrieve Login Attempts on Specific Dates

SELECT *
FROM LoginAttempts
WHERE DATE(login_time) IN ('2026-04-01', '2026-04-02', '2026-04-03');

Description: This query filters login attempts to only those that happened on the specified dates.

Retrieve Login Attempts Outside of Mexico

SELECT *
FROM LoginAttempts
WHERE country <> 'Mexico';

Description: This query retrieves login attempts from all countries except Mexico.

Retrieve Employees in Marketing

SELECT *
FROM Employees
WHERE department = 'Marketing';

Description: This query lists all employees who work in the Marketing department.

Retrieve Employees in Finance or Sales

SELECT *
FROM Employees
WHERE department IN ('Finance', 'Sales');

Description: This query retrieves employees who belong to either the Finance or Sales departments.

Retrieve All Employees Not in IT

SELECT *
FROM Employees
WHERE department <> 'IT';

Description: This query lists all employees except those in the IT department.

Summary

This portfolio highlights practical SQL filtering techniques to extract targeted data:

Time-based filters for login attempts.

Date-specific queries.

Country-based exclusions.

Department-based employee retrieval.

By applying these filters, SQL queries become powerful tools for analyzing system activity and organizational data.
