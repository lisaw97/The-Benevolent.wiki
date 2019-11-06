# Database Schema

### `users`
| column name       	| data type 	| details                   	|
|-------------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null, indexed, unique 	|
| `email`           	| string    	| not null                  	|
| `first_name`        	| string    	| not null                  	|
| `last_name`           | string    	| not null                  	|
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
| `company_name`| string    	| not null                      |
| `ticker`      | string    	| not null, indexed, unique 	|
| `description` | string    	| not null              	|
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
| `buying_power`                | float     	| not null              	        |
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

### `historic_prices`
| column name    	| data type 	| details                   	|
|----------------	|-----------	|---------------------------	|
| `id`           	| integer   	| not null, primary key     	|
| `stock_id`     	| integer   	| not null, indexed, unique 	|
| `date`         	| date      	| not null                  	|
| `time`         	| time      	| not null                  	|
| `market_price` 	| float     	| not null                  	|
* `stock_id` references `stocks`
* index on `stock_id`