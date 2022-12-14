<img width="1337" alt="Screenshot 2022-12-13 at 10 02 04 PM" src="https://user-images.githubusercontent.com/92420431/207518676-90b639de-d755-4d3a-b0e2-d7aef85b326d.png">


### Users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| first_name     | varchar(20)    |   not null |
| last_name     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(320) | not null, unique|
|preview_image| varchar(256)| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### Products
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|user_id| int| not null, foreign_key |
|category_id| int| not null, foreign_key |
|preview_image| varchar | |
|title| varchar| not null |
|price| float| not null |
|original_price| float|  |
|inventory| int| not null |
|desc| varchar(500)|  |
|shipping_fee| float|  |
|delivery_date| datetime|  |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### CartSessions
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|customer_id|int| not null, foreign key |
|amount|float|  |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### CartItems
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|session_id|int| not null, foreign key |
|product_id|int| not null, foreign key |
|quantity|int| not null |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### Orders
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|customer_id|int| not null, foreign key |
|payment_method|varchar| not null |
|address|varchar| not null |
|amount_paid|float| not null |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### OrderItems
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|order_id|int| not null, foreign key |
|product_id|int| not null, foreign key |
|quantity|int| not null |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### Categories
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|name|varchar| not null |
|preview_image|varchar| not null |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### Images
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|product_id|int| not null, foreign key |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|