# SQL queries

## Delayed orders containing rice

```sql
SELECT ORDERS_ID, EMPLOYEE_ID
 FROM ORDERS
 WHERE ITEMS LIKE '%arroz%'
  AND DELIVERY_TIME > 30;
```

## Top 5 users by number of orders

```sql
SELECT USER_ID, COUNT(ORDERS_ID) AS NUM_ORDERS
 FROM ORDERS
 GROUP BY USER_ID
 ORDER BY NUM_ORDERS DESC
 LIMIT 5;
```

## Employee salary check

```sql
SELECT E.EMPLOYEE_ID
 FROM EMPLOYEES E
 JOIN JOBS J ON E.JOB_ID = J.JOB_ID
 WHERE J.JOB_TYPE = 'gerencia'
  AND J.SALARY > 70000;
```

