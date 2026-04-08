# A. SQL Proficiency (Hotel Management System)

# 1\. Get user\_id and last booked room\_no for every user

SELECT b.user\_id, b.room\_no  
FROM bookings b  
JOIN (  
    SELECT user\_id, MAX(booking\_date) AS last\_booking  
    FROM bookings  
    GROUP BY user\_id  
) lb  
ON b.user\_id \= lb.user\_id   
AND b.booking\_date \= lb.last\_booking;

# 2\.  booking\_id and total billing amount for bookings created in November 2021

SELECT bc.booking\_id,  
       SUM(bc.item\_quantity \* i.item\_rate) AS total\_billing  
FROM booking\_commercials bc  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE MONTH(bc.bill\_date) \= 11  
AND YEAR(bc.bill\_date) \= 2021  
GROUP BY bc.booking\_id;

# 3\.  bill\_id and bill amount raised in October 2021 with amount \> 1000

SELECT bc.bill\_id,  
       SUM(bc.item\_quantity \* i.item\_rate) AS bill\_amount  
FROM booking\_commercials bc  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE MONTH(bc.bill\_date) \= 10  
AND YEAR(bc.bill\_date) \= 2021  
GROUP BY bc.bill\_id  
HAVING bill\_amount \> 1000;

# 4\. Most ordered and least ordered item of each month in 2021

WITH item\_orders AS (  
SELECT   
    MONTH(bc.bill\_date) AS month,  
    i.item\_name,  
    SUM(bc.item\_quantity) AS total\_qty  
FROM booking\_commercials bc  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE YEAR(bc.bill\_date) \= 2021  
GROUP BY MONTH(bc.bill\_date), i.item\_name  
),

ranked AS (  
SELECT \*,  
       RANK() OVER(PARTITION BY month ORDER BY total\_qty DESC) AS most\_rank,  
       RANK() OVER(PARTITION BY month ORDER BY total\_qty ASC) AS least\_rank  
FROM item\_orders  
)

SELECT \*  
FROM ranked  
WHERE most\_rank \= 1 OR least\_rank \= 1;

# 5\. Customers with second highest bill value of each month in 2021

WITH monthly\_bills AS (  
SELECT   
    b.user\_id,  
    MONTH(bc.bill\_date) AS month,  
    SUM(bc.item\_quantity \* i.item\_rate) AS bill\_value  
FROM booking\_commercials bc  
JOIN bookings b ON bc.booking\_id \= b.booking\_id  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE YEAR(bc.bill\_date) \= 2021  
GROUP BY b.user\_id, MONTH(bc.bill\_date)  
),

ranked AS (  
SELECT \*,  
       DENSE\_RANK() OVER(PARTITION BY month ORDER BY bill\_value DESC) AS rnk  
FROM monthly\_bills  
)

SELECT \*  
FROM ranked  
WHERE rnk \= 2;

# B. SQL Proficiency (Clinic Management System)

# 

# 1\. Get user\_id and last booked room\_no for every user

SELECT b.user\_id, b.room\_no  
FROM bookings b  
JOIN (  
    SELECT user\_id, MAX(booking\_date) AS last\_booking  
    FROM bookings  
    GROUP BY user\_id  
) lb  
ON b.user\_id \= lb.user\_id   
AND b.booking\_date \= lb.last\_booking;

# 2\. booking\_id and total billing amount for bookings created in November 2021

SELECT bc.booking\_id,  
       SUM(bc.item\_quantity \* i.item\_rate) AS total\_billing  
FROM booking\_commercials bc  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE MONTH(bc.bill\_date) \= 11  
AND YEAR(bc.bill\_date) \= 2021  
GROUP BY bc.booking\_id;

# 3\. bill\_id and bill amount raised in October 2021 with amount \> 1000

SELECT bc.bill\_id,  
       SUM(bc.item\_quantity \* i.item\_rate) AS bill\_amount  
FROM booking\_commercials bc  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE MONTH(bc.bill\_date) \= 10  
AND YEAR(bc.bill\_date) \= 2021  
GROUP BY bc.bill\_id  
HAVING bill\_amount \> 1000;

# 4\. Most ordered and least ordered item of each month in 2021

WITH item\_orders AS (  
SELECT   
    MONTH(bc.bill\_date) AS month,  
    i.item\_name,  
    SUM(bc.item\_quantity) AS total\_qty  
FROM booking\_commercials bc  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE YEAR(bc.bill\_date) \= 2021  
GROUP BY MONTH(bc.bill\_date), i.item\_name  
),

ranked AS (  
SELECT \*,  
       RANK() OVER(PARTITION BY month ORDER BY total\_qty DESC) AS most\_rank,  
       RANK() OVER(PARTITION BY month ORDER BY total\_qty ASC) AS least\_rank  
FROM item\_orders  
)

SELECT \*  
FROM ranked  
WHERE most\_rank \= 1 OR least\_rank \= 1;

# 5\. Customers with second highest bill value of each month in 2021

WITH monthly\_bills AS (  
SELECT   
    b.user\_id,  
    MONTH(bc.bill\_date) AS month,  
    SUM(bc.item\_quantity \* i.item\_rate) AS bill\_value  
FROM booking\_commercials bc  
JOIN bookings b ON bc.booking\_id \= b.booking\_id  
JOIN items i ON bc.item\_id \= i.item\_id  
WHERE YEAR(bc.bill\_date) \= 2021  
GROUP BY b.user\_id, MONTH(bc.bill\_date)  
),

ranked AS (  
SELECT \*,  
       DENSE\_RANK() OVER(PARTITION BY month ORDER BY bill\_value DESC) AS rnk  
FROM monthly\_bills  
)

SELECT \*  
FROM ranked  
WHERE rnk \= 2;

# B. SQL Proficiency (Clinic Management System)

# 

# 1\. Revenue from each sales channel in a given year

SELECT sales\_channel,  
       SUM(amount) AS revenue  
FROM clinic\_sales  
WHERE YEAR(datetime) \= 2021  
GROUP BY sales\_channel;

# 2\. Top 10 most valuable customers in a given year

SELECT uid,  
       SUM(amount) AS total\_spent  
FROM clinic\_sales  
WHERE YEAR(datetime) \= 2021  
GROUP BY uid  
ORDER BY total\_spent DESC  
LIMIT 10;

# 3\. Month-wise revenue, expense, profit, and status

WITH revenue AS (  
SELECT MONTH(datetime) AS month,  
       SUM(amount) AS revenue  
FROM clinic\_sales  
WHERE YEAR(datetime) \= 2021  
GROUP BY MONTH(datetime)  
),

expense AS (  
SELECT MONTH(datetime) AS month,  
       SUM(amount) AS expense  
FROM expenses  
WHERE YEAR(datetime) \= 2021  
GROUP BY MONTH(datetime)  
)

SELECT r.month,  
       r.revenue,  
       e.expense,  
       (r.revenue \- e.expense) AS profit,  
       CASE   
           WHEN (r.revenue \- e.expense) \> 0 THEN 'Profitable'  
           ELSE 'Not Profitable'  
       END AS status  
FROM revenue r  
LEFT JOIN expense e  
ON r.month \= e.month;

# 4\. Most profitable clinic per city for a given month

WITH clinic\_profit AS (  
SELECT c.city,  
       c.cid,  
       SUM(cs.amount) \- COALESCE(SUM(e.amount),0) AS profit  
FROM clinics c  
JOIN clinic\_sales cs ON c.cid \= cs.cid  
LEFT JOIN expenses e ON c.cid \= e.cid  
WHERE MONTH(cs.datetime) \= 9  
GROUP BY c.city, c.cid  
),

ranked AS (  
SELECT \*,  
       RANK() OVER(PARTITION BY city ORDER BY profit DESC) AS rnk  
FROM clinic\_profit  
)

SELECT \*  
FROM ranked  
WHERE rnk \= 1;

# 5\. Second least profitable clinic per state for a given month

WITH clinic\_profit AS (  
SELECT c.state,  
       c.cid,  
       SUM(cs.amount) \- COALESCE(SUM(e.amount),0) AS profit  
FROM clinics c  
JOIN clinic\_sales cs ON c.cid \= cs.cid  
LEFT JOIN expenses e ON c.cid \= e.cid  
WHERE MONTH(cs.datetime) \= 9  
GROUP BY c.state, c.cid  
),

ranked AS (  
SELECT \*,  
       DENSE\_RANK() OVER(PARTITION BY state ORDER BY profit ASC) AS rnk  
FROM clinic\_profit  
)

SELECT \*  
FROM ranked  
WHERE rnk \= 2;

# Spreadsheet Proficiency

1. **Populate ticket\_created\_at in feedbacks table**  
   Use VLOOKUP / INDEX-MATCH  
   Example using VLOOKUP  
   \=VLOOKUP(A2, Ticket\!A:E, 2, FALSE)  
   

Explanation:

* `A2` → cms\_id in feedbacks  
* `Ticket!A:E` → ticket table  
* `2` → column with created\_at  
* `FALSE` → exact match

Better approach (INDEX \+ MATCH):

\=INDEX(Ticket\!B:B, MATCH(A2, Ticket\!E:E, 0))

Steps:

1. Match `cms_id` in feedbacks with ticket table.  
2. Fetch `created_at`.  
3. Populate column automatically.

### **2\. Outlet-wise count of tickets created and closed**

#### **Step 1-** 

#### **Created Day**

\=DATEVALUE(created\_at)

**Closed Day**  
\=DATEVALUE(closed\_at)

**Created Hour**  
\=HOUR(created\_at)

**Closed Hour**  
\=HOUR(closed\_at)

**A. Same Day**

Create condition column:  
\=IF(DATE(created\_at)=DATE(closed\_at),1,0)  (use pivot table)

Rows:  
 Outlet\_id  
Values:  
  Sum of same\_day

**B. Same Hour**  
\=IF(AND(DATE(created\_at)=DATE(closed\_at),  
HOUR(created\_at)=HOUR(closed\_at)),1,0)

# Python Proficiency

# 

# 1\. Convert minutes to human readable form

minutes \= int(input())

hours \= minutes // 60  
remaining\_minutes \= minutes % 60

if hours \== 0:  
    print(f"{remaining\_minutes} minutes")  
elif hours \== 1:  
    print(f"{hours} hr {remaining\_minutes} minutes")  
else:  
    print(f"{hours} hrs {remaining\_minutes} minutes")

# 2\. Remove duplicate characters using loop

string \= input()  
result \= ""

for char in string:  
    if char not in result:  
        result \+= char

print(result)

:

# 

