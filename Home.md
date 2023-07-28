
> ### ENDPOINT 1: (/email/verification)(GET)
1. Receive the email_id.
1. Generate a random UUID (OTP).
1. Store the combination of the email_id and OTP in the H2 database.
1. Use the REST template to call the Slack webhook URL and send the OTP to the user's Slack.
1. Return an empty response with a status code of 200.

> ### ENDPOINT 2: (/email/authentication)(GET)
1. Receive the email_id and OTP.
1. Check if the combination of email_id and UUID exists in the H2 database.
1. If it does, send a response with a status code of 200; otherwise, send a response with a status code of 400.


***

> ### PRODUCTS ENDPOINT 1: (/products) (POST)
1. Receive the request body with all the fields.
1. Validate all the fields, if validation fails, throw 400 with error message that which field has failed and why.
1. If validation succeeds, create the product number like this, DCV-12345 (recommend to use annotations to do this stuff)
1. When Entity is ready, save to the DB along with createdAt and modifiedAt fields and  return 201.
1. Return an empty response with a status code of 200.

> ### PRODUCTS ENDPOINT 2: (/products?pageSize=10&pageNumber=1) (GET)
1. Receive the request with params pageSize and pageNumber.
1. Retrieve from DB based on params.
1. Return 200 response without createdAt and modifiedAt fields.

> ### PRODUCTS ENDPOINT 3: (/products/id) (GET)
1. Receive the productId in the params.
1. Check if the productId exist in DB, if no, throw 404 with message.
1. Return 200 response without createdAt and modifiedAt fields.


***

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
