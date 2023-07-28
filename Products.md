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