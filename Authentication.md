The authentication mechanism is managed by JWT. To get a token, you must go to the endpoint [POST] /login and have in the request body the user object with *username* and *password*.

If the login success, user will be returned back with an attribute token like:

    Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJpZCIsInN1YiI6ImFkbWluIiwiYXV0aG9yaXRpZXMiOiJST0xFX0FETUlOIiwiaWF0IjoxNjEyMzU5MzI1LCJleHAiOjE2MTIzNTk5MjV9.8wmWrl1DKRdvH6pkmQiK433vMnlbTZKJAoK75b2RcRiLojoJJKiFg2gsIC4yN6c7ZXLBTglcMzwwVvMk2fw8ng

This token should be present in the request header *Authentication* in order to be able to use the API endpoints. As an example, below is the header described.

![Postman screenshot auth header](images/AuthHeader.png)

This token expires after 10 minutes since its creation.
