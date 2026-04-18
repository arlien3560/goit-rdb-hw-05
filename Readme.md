Task 1

```sql 
SELECT 
	order_id, product_id, 
	quantity, 
	(SELECT customer_id FROM orders WHERE id = od.order_id) as customer_id  
FROM order_details od;
```


Task 2


```sql 
SELECT 
	order_id, product_id, 
	quantity
FROM order_details od
WHERE order_id IN (SELECT id FROM orders WHERE shipper_id = 3);
```

Task 3


```sql 
SELECT 
	order_id, AVG(quantity)
FROM (SELECT * FROM order_details WHERE quantity > 10) as sub_order
GROUP BY order_id;
```


Task 4


```sql 
WITH temp AS (SELECT * FROM order_details WHERE quantity > 10)
SELECT 
	order_id, AVG(quantity)
FROM temp
GROUP BY order_id;
```

Task 5

```sql 
DROP FUNCTION IF EXISTS Division;

DELIMITER //

CREATE FUNCTION Division(input_number FLOAT, input_number_second FLOAT)
RETURNS FLOAT
DETERMINISTIC 
NO SQL
BEGIN
    DECLARE result FLOAT;
    IF input_number_second = 0 THEN
        RETURN NULL;
    END IF;
    SET result = input_number / input_number_second;
    RETURN result;
END //

DELIMITER ;

SELECT order_id, Division(quantity, 2) FROM order_details;
```