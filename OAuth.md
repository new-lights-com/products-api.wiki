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