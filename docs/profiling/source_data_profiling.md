# Olist Ecommerce Lakehouse

## Data Profiling

### 1. Dataset Profiling

| dataset              |   total_rows |   total_columns |
|:---------------------|-------------:|----------------:|
| customers            |        99441 |               5 |
| orders               |        99441 |               8 |
| order_items          |       112650 |               7 |
| payments             |       103886 |               5 |
| reviews              |       104162 |               7 |
| products             |        32951 |               9 |
| sellers              |         3095 |               4 |
| category_translation |           71 |               2 |
| geolocation          |      1000163 |               5 |

### 2. Column Level Profiling

| dataset              | column                        |   null_count |   null_percentage |
|:---------------------|:------------------------------|-------------:|------------------:|
| customers            | customer_id                   |            0 |              0    |
| customers            | customer_unique_id            |            0 |              0    |
| customers            | customer_zip_code_prefix      |            0 |              0    |
| customers            | customer_city                 |            0 |              0    |
| customers            | customer_state                |            0 |              0    |
| orders               | order_id                      |            0 |              0    |
| orders               | customer_id                   |            0 |              0    |
| orders               | order_status                  |            0 |              0    |
| orders               | order_purchase_timestamp      |            0 |              0    |
| orders               | order_approved_at             |          160 |              0.16 |
| orders               | order_delivered_carrier_date  |         1783 |              1.79 |
| orders               | order_delivered_customer_date |         2965 |              2.98 |
| orders               | order_estimated_delivery_date |            0 |              0    |
| order_items          | order_id                      |            0 |              0    |
| order_items          | order_item_id                 |            0 |              0    |
| order_items          | product_id                    |            0 |              0    |
| order_items          | seller_id                     |            0 |              0    |
| order_items          | shipping_limit_date           |            0 |              0    |
| order_items          | price                         |            0 |              0    |
| order_items          | freight_value                 |            0 |              0    |
| payments             | order_id                      |            0 |              0    |
| payments             | payment_sequential            |            0 |              0    |
| payments             | payment_type                  |            0 |              0    |
| payments             | payment_installments          |            0 |              0    |
| payments             | payment_value                 |            0 |              0    |
| reviews              | review_id                     |            1 |              0    |
| reviews              | order_id                      |         2236 |              2.15 |
| reviews              | review_score                  |         2380 |              2.28 |
| reviews              | review_comment_title          |        92157 |             88.47 |
| reviews              | review_comment_message        |        63079 |             60.56 |
| reviews              | review_creation_date          |         8764 |              8.41 |
| reviews              | review_answer_timestamp       |         8785 |              8.43 |
| products             | product_id                    |            0 |              0    |
| products             | product_category_name         |          610 |              1.85 |
| products             | product_name_lenght           |          610 |              1.85 |
| products             | product_description_lenght    |          610 |              1.85 |
| products             | product_photos_qty            |          610 |              1.85 |
| products             | product_weight_g              |            2 |              0.01 |
| products             | product_length_cm             |            2 |              0.01 |
| products             | product_height_cm             |            2 |              0.01 |
| products             | product_width_cm              |            2 |              0.01 |
| sellers              | seller_id                     |            0 |              0    |
| sellers              | seller_zip_code_prefix        |            0 |              0    |
| sellers              | seller_city                   |            0 |              0    |
| sellers              | seller_state                  |            0 |              0    |
| category_translation | product_category_name         |            0 |              0    |
| category_translation | product_category_name_english |            0 |              0    |
| geolocation          | geolocation_zip_code_prefix   |            0 |              0    |
| geolocation          | geolocation_lat               |            0 |              0    |
| geolocation          | geolocation_lng               |            0 |              0    |
| geolocation          | geolocation_city              |            0 |              0    |
| geolocation          | geolocation_state             |            0 |              0    |


### 3. Relationship Level Profiling

| child       | parent    |   Child_row_count |   null_Key_count |   unmatched_count |
|:------------|:----------|------------------:|-----------------:|------------------:|
| orders      | customers |             99441 |                0 |                 0 |
| order_items | orders    |            112650 |                0 |                 0 |
| order_items | products  |            112650 |                0 |                 0 |
| order_items | sellers   |            112650 |                0 |                 0 |
| payments    | orders    |            103886 |                0 |                 0 |


### 4. Key Findings

- All nine Olist datasets were profiled.
- Five relationships were validated.
- No NULL or unmatched foreign keys were found
  in the five tested relationships.
- Column-level null findings require further review.

### 5. Engineering Decisions

- Preserve original CSV files in the landing volume.
- Store source records in Bronze Delta tables.
- Perform data cleaning and validation in Silver.
- Implement incremental ingestion in a later phase.
