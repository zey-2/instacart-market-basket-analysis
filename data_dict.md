# Instacart Market Basket Analysis Data Dictionary

## aisles.csv

- **aisle_id**: Unique identifier for each aisle (integer)
- **aisle**: Name of the aisle (string)

## departments.csv

- **department_id**: Unique identifier for each department (integer)
- **department**: Name of the department (string)

## products.csv

- **product_id**: Unique identifier for each product (integer)
- **product_name**: Name of the product (string)
- **aisle_id**: Foreign key referencing `aisles.csv` (integer)
- **department_id**: Foreign key referencing `departments.csv` (integer)

## order_products**train.csv / order_products**prior.csv

- **order_id**: Unique identifier for each order (integer)
- **product_id**: Unique identifier for each product in the order (integer)
- **add_to_cart_order**: The sequence in which the product was added to the cart (integer)
- **reordered**: Whether the product was reordered (1 = yes, 0 = no)

## orders.csv

- **order_id**: Unique identifier for each order (integer)
- **user_id**: Unique identifier for each user (integer)
- **eval_set**: Which dataset split the order belongs to (e.g., 'prior', 'train', 'test')
- **order_number**: The order sequence for the user (integer)
- **order_dow**: Day of week the order was placed (integer, 0=Sunday)
- **order_hour_of_day**: Hour of day the order was placed (integer, 0-23)
- **days_since_prior_order**: Days since the previous order (float, may be null for first order)
