# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
The table breaks the normalization rule of having **atomic values** in each cell and the rule of **columns depending solely on the primary key and not on other columns**. This makes the current table have **repetitive data** which could lead to **corruption**. To fix this we would need to make sure to have tables that just have columns that depend on the tables primary key. The current genres column's cells are holding multiple information **not following the atomic values rule**. To fix this we would need to create a genres table holding different genres with a specific id. To connect the books to genres we need a **association/bridge table** because genres can have many books and books can have many genres. This makes it so **data is not repetitive and makes data atomic**. We are then going to connect books and genres by creating that **association table** that can be called `book_genres`, and in this table it will have columns with `book_genre_id`, `genre_id`, and `book_id`. This connects books with genres, and makes sure we are not having repetitive data. We would have to also create a books table with a `book _id`, `title`, and `author_id` because an author can have many books. This means we would have to have a **authors table** with the columns, `author_id`, `name`, we would use `author_id` to connect books with an author. We then would have a **patrons table** with the columns of `patron_id`, `name`, and `email`. Then we would have a **checkout table** as well with the columns of `checkout_id`, `book_id` and `pateron_id`. This would connect the patrons to which books they would like to purchase. These tables and the relations that they have with one another would solve the issues that the flat table had, and follow all the normalization rules, avoiding redundancy and repetitive data.

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

A one-to-many relationship is when a row in one table can have many rows of another table. For example a **customer can have many orders but an order can't have many customers**, this makes a customers table to a orders table **one-to-many**. The way this would be represented in a relational database is, we would have a customers table with `customer_id`, and `customer_name`. Then we would have an orders table with `order_id` and `customer_id`. This connects the customer table with the orders table and for each time a customer makes an order it will make a new `order_id` and place the `customer_id` based on the customer that placed that order. A many-to-many relationship is when rows in one table can have many rows in another table and vice versa. For example there can be a product that can have many orders of that product and an order can have many products. If we try to connect each table with their ids it will cause repetitive data or will cause the values to not be atomic. To fix this we would need to create a **association/bridge table** that **will connect the two tables, keep values atomic and avoid repetitive data**. The way this would look in a relational database is there would be an orders table like the one that we just built before, with columns of `order_id`, and `customer_id`. Then we would have a products table with the columns of, `product_id`, `product_name`, and `product_price`. Then to connect the two tables we would create our **association/bridge table** which would be called order_products table, and the columns in this table would be `order_products_id`, `order_id`, and `products_id`. This table will then associate and bridge the orders table with the products table making sure that we are following **normalization rules**.

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

Referential integrity is **set of rules that makes it so data that a table is referring to in another table exist**. For example the orders table in the example before, since it references the customers table by having a `customer_id` for each `order_id` then referential integrity wouldn't allow any data into the orders table with a `customer_id` that doesn't exist in the customers table. This enforcement determines the order in which we need to create and drop tables because when creating tables we need to **first create the tables that do not depend on other tables** and then **create tables that depend and referrer to rows on those least-dependent tables**. So you would **create the least-dependent tables to most-dependent tables**. When dropping tables it would be in reverse. First you would need to drop the **most-depend tables** like **association/bridge tables** since they dependent on other tables, and then drop the **least-dependent tables last**.

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
An association table needs a `UNIQUE (col1, col2)` constraint on its two foreign key columns because you would want the **rows of that table to be unique, this makes it so no two rows are the same**. Making each column individually `UNIQUE` doesn't solve it because then this would make **each column be unique and not rows**, so one column won't be able to have many of the other columns which makes an **association/bridge** table pointless.
