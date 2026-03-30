# PART 1 - MONGO DB

## 1 QUERY

test> use shop
switched to db shop
shop> db.orders.insertMany([
|   {"order_id": "001", "customer": "Alice", "country": "Cambodia", "product": "Laptop", "amount": 1200, "date": "2024-01-15"},
|   {"order_id": "002", "customer": "Bob",   "country": "Thailand", "product": "Phone",  "amount": 800,  "date": "2024-01-16"},
|   {"order_id": "003", "customer": "Alice", "country": "Cambodia", "product": "Mouse",  "amount": 25,   "date": "2024-01-17"},
|   {"order_id": "004", "customer": "Carol", "country": "Vietnam",  "product": "Laptop", "amount": 1100, "date": "2024-01-18"},
|   {"order_id": "005", "customer": "Bob",   "country": "Thailand", "product": "Tablet", "amount": 600,  "date": "2024-01-19"}
| ])
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('69ca225feb73f2ecffd805db'),
    '1': ObjectId('69ca225feb73f2ecffd805dc'),
    '2': ObjectId('69ca225feb73f2ecffd805dd'),
    '3': ObjectId('69ca225feb73f2ecffd805de'),
    '4': ObjectId('69ca225feb73f2ecffd805df')
  }
}


## 2 QUERY

shop> db.orders.find({ country: "Cambodia" })
[
  {
    _id: ObjectId('69ca225feb73f2ecffd805db'),
    order_id: '001',
    customer: 'Alice',
    country: 'Cambodia',
    product: 'Laptop',
    amount: 1200,
    date: '2024-01-15'
  },
  {
    _id: ObjectId('69ca225feb73f2ecffd805dd'),
    order_id: '003',
    customer: 'Alice',
    country: 'Cambodia',
    product: 'Mouse',
    amount: 25,
    date: '2024-01-17'
  }
]


## 3 QUERY

shop> db.orders.find(
|   { amount: { $gt: 500 } },
|   { _id: 0, customer: 1, product: 1 }
| )
[
  { customer: 'Alice', product: 'Laptop' },
  { customer: 'Bob', product: 'Phone' },
  { customer: 'Carol', product: 'Laptop' },
  { customer: 'Bob', product: 'Tablet' }
]


## 4 QUERY

shop> db.orders.updateOne(
|   { customer: "Bob", product: "Phone" },
|   { $set: { amount: 850 } }
| )
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}


## 5 QUERY

shop> db.orders.find({ customer: "Bob", product: "Phone" })
[
  {
    _id: ObjectId('69ca225feb73f2ecffd805dc'),
    order_id: '002',
    customer: 'Bob',
    country: 'Thailand',
    product: 'Phone',
    amount: 850,
    date: '2024-01-16'
  }
]
shop>

# PART 2 -CASSANDRA

## 1 	QUERY

cqlsh> CREATE KEYSPACE shop
   ... WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

## 2 	QUERY

cqlsh> USE shop;
cqlsh:shop> CREATE TABLE orders (
        ...   order_id text,
        ...   customer text,
        ...   country text,
        ...   product text,
        ...   amount int,
        ...   date text,
        ...   PRIMARY KEY (country, order_id)
        ... );

## 3 	QUERY

cqlsh:shop> INSERT INTO orders (order_id, customer, country, product, amount, date)
        ... VALUES ('001', 'Alice', 'Cambodia', 'Laptop', 1200, '2024-01-15');
cqlsh:shop>
cqlsh:shop> INSERT INTO orders (order_id, customer, country, product, amount, date)
        ... VALUES ('002', 'Bob', 'Thailand', 'Phone', 800, '2024-01-16');
cqlsh:shop>
cqlsh:shop> INSERT INTO orders (order_id, customer, country, product, amount, date)
        ... VALUES ('003', 'Alice', 'Cambodia', 'Mouse', 25, '2024-01-17');
cqlsh:shop>
cqlsh:shop> INSERT INTO orders (order_id, customer, country, product, amount, date)
        ... VALUES ('004', 'Carol', 'Vietnam', 'Laptop', 1100, '2024-01-18');
cqlsh:shop>
cqlsh:shop> INSERT INTO orders (order_id, customer, country, product, amount, date)
        ... VALUES ('005', 'Bob', 'Thailand', 'Tablet', 600, '2024-01-19');

## 4 	QUERY

cqlsh:shop> SELECT * FROM orders WHERE country = 'Cambodia';

 country  | order_id | amount | customer | date       | product
----------+----------+--------+----------+------------+---------
 Cambodia |      001 |   1200 |    Alice | 2024-01-15 |  Laptop
 Cambodia |      003 |     25 |    Alice | 2024-01-17 |   Mouse

(2 rows)

## 5 	QUERY

cqlsh:shop> SELECT * FROM orders WHERE customer = 'Alice';
InvalidRequest: Error from server: code=2200 [Invalid query] message="Cannot execute this query as it might involve data filtering and thus may have unpredictable performance. If you want to execute this query despite the performance unpredictability, use ALLOW FILTERING"
cqlsh:shop>
