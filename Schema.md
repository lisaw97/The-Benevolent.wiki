# Database Schema

### `users`
| column name       	| data type 	| details                   	|
|-------------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null, indexed, unique 	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `stocks`
| column name  	| data type 	| details                   	|
|--------------	|-----------	|---------------------------	|
| `id`          | integer   	| not null, primary key     	|
| `company_name`| string    	| not null|
| `ticker`      | string    	| not null, indexed, unique 	|
* index on `ticker, unique: true`

### `transactions`
| column name           	| data type 	| details               	        |
|-----------------------	|-----------	|-------------------------------	|
| `id`                  	| integer   	| not null, primary key 	        |
| `user_id`             	| integer   	| not null, indexed, foreign key     	|
| `stock_id`            	| integer   	| not null, indexed, foreign key     	|
| `shares`              	| integer   	| not null              	        |
| `price`        	        | float     	| not null              	        |
* `user_id` references `users`
* `stock_id` references `stocks`
* index on `user_id`
* index on `stock_id`

### `portfolio`
| column name           	| data type 	| details               	        |
|-----------------------	|-----------	|--------------------------------       |
| `id`                  	| integer   	| not null, primary key 	        |
| `user_id`             	| integer   	| not null, indexed, foreign key     	|
| `balance`        	        | float     	| not null              	        |
* `user_id` references `users`
* index on `user_id`

### `watchlist`
| column name 	| data type 	| details                   	        |
|-------------	|-----------	|--------------------------------	|
| `id`        	| integer   	| not null, primary key     	        |
| `stock_id`  	| integer   	| not null, indexed, foreign key 	|
| `user_id`   	| integer   	| not null, indexed, foreign key        |
* `user_id` references `users`
* `stock_id` references `stocks`
* index on `user_id`
* index on `stock_id`