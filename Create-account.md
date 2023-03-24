POST `/api/v1/accounts`
Create a new account with the specified details.

Request:
* URL: `/api/v1/accounts`
* Method: `POST`
* Headers: [
  `Content-Type: application/json`
  `Authorization: Bearer <access_token>`
]
* Request body:
> `{`
>     `"balance": 2000.0,`
>     `"color": "#0077c0",`
>     `"currency": "USD",`
>     `"name": "Savings",`
>     `"type": "savings"`
> `}`