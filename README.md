# Домашнее задание к занятию "`Расширенные возможности SQL`" - `Скобелкин А.В.`


### Задание 1

Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:

- фамилия и имя сотрудника из этого магазина;
- город нахождения магазина;
- количество пользователей, закреплённых в этом магазине.

```
SELECT
    ANY_VALUE(CONCAT(s.last_name, ' ', s.first_name)) AS Seller,
    c2.city AS City,
    COUNT(DISTINCT c.customer_id) AS Customer
FROM staff s
JOIN store s2 ON s2.store_id = s.store_id
JOIN customer c ON c.store_id = s2.store_id
JOIN address a ON a.address_id = s2.address_id
JOIN city c2 ON c2.city_id = a.city_id
GROUP BY s2.store_id, c2.city
HAVING COUNT(DISTINCT c.customer_id) > 300;
```

![Задание 1](Screenshots/HW-12-02-Task-1.png)




### Задание 2

Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

```
SELECT COUNT(*) AS long_films_count
FROM film
WHERE length > (SELECT AVG(length) FROM film);

```

![Задание 2](Screenshots/HW-12-02-Task-2.png)




### Задание 3

Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.

```
SELECT
    DATE_FORMAT(payment_date, '%M %Y') AS payment_month,
    SUM(amount) AS total_amount,
    COUNT(rental_id) AS rentals_count
FROM payment
GROUP BY payment_month
ORDER BY total_amount DESC
LIMIT 1;
```

![Задание 3](Screenshots/HW-12-02-Task-3.png)

