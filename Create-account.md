POST `/api/v1/accounts`
> Create a new account with the specified details.

<!------------REQUEST------------>
## Request:
* URL: `/api/v1/accounts`
* Method: `POST`
*  Headers:
   - `Content-Type: application/json`
   - `Authorization: Bearer <access_token>`
* Request body:
```
"balance": 2012.0,
"color": "#0077c0",
"currency": "USD",
"name": "Savings",
"type": "savings"
```
* **_balance_** (required, Double): The starting balance of the account.
* **_color_** (required, String): The color code to use for the account.
* **_currency_** (required, String): The currency code to use for the account.
* **_name_** (required, String): The name of the account.
* **_type_** (required, String): The type of account (e.g., "savings", "checking").

<!------------RESPONSE------------>
## Response:
* Status code: `201 Created`
* Responce body:
```
"id": 1234,
"balance": 2012.0,
"color": "#0077c0",
"currency": "USD",
"name": "Savings",
"type": "savings"
```
* **_id_** (Long): The ID of the newly created account.
* **_balance_** (Double): The starting balance of the account.
* **_color_** (String): The color code to use for the account.
* **_currency_** (String): The currency code to use for the account.
* **_name_** (String): The name of the account.
* **_type_** (String): The type of account (e.g., "savings", "checking").

<!------------EXCEPTIONS------------>

## Error Responses:
### Status code: `400 Bad Request`
* Response body:
```
"error": "Invalid input. 'balance' must be a number."
```
* **_error_** (String): The error message indicating what went wrong.
### Status code: `401 Unauthorized`
* Response body:
```
"error": "Invalid or missing authentication credentials."
```
* **_error_** (String): The error message indicating what went wrong.