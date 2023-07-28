> ### CARTS ENDPOINT 1: (/carts) (POST) -
1. Receive the request body with productId and quantity.
1. Verify the token, if not valid, throw 401.
1. if valid, extract the emailId from token.
1. Save the emailId, productId and quantity into the carts table.
1. Return an empty response with a status code of 201.

> ### CARTS ENDPOINT 2: (/carts) (GET)
1. Receive the request with params pageSize and pageNumber.
1. Retrieve from DB based on params.
1. Return 200 response with records.

> ### CARTS ENDPOINT 3: (/carts/productId) (DELETE)
1. Receive the productId in the params.
1. Verify the token, if not valid, throw 401.
1. If valid, extract the emailId from token.
1. Delete the record from carts table with the combo of emailId and ProductId.
1. Return an empty response with a status code of 200.