# Mitigations

For this application, many practices were used to secure the data stored and transferred by the user and server. Primarily, all data coming from the server gets validated, verified, and sanitized if needed, with said data being securely transmitted over HTTPS. This will help to prevent any malicious data being pushed to the server and database, as well as prevent sensitive credentials being leaked when being sent. With the addition of roles, this allows for different users to have only the required permissions they need without having any greater access. Further, limiting is put on inputs to prevent their use in spamming requests and taking the service offline. As for any data that will be sent to or stored on the database, the data was validated by the server and said data is parametrized to prevent the use of injection attacks.

## Password Hashes

- **Secure programming practice:** Storing hashed passwords instead of plaintexts. Login and Registration use 
- **Where used:** `server/index.js` (`/api/db-register` and `/api/db-login`)
- **External library/tool:** `bcrypt`, used to generate salts, hash passwords, and verify password attempts.

## Input Validation

- **Secure programming practice:** Input Validation. Ensures that correct data types are used when passing as parameters to endpoints, etc.
- **Where used:** `server/index.js`
- **External library/tool:** `isNumeric()`, `isInt()`, etc.

## Input Sanitation

- **Secure programming practice:** Sanitization. Converts data into the correct types to be used in the program.
- **Where used:** `server/index.js`
- **External library/tool:** `toInt()`, etc.

## User Authorization Checks

- **Secure programming practice:** User Authorization Routing. Makes sure users can only access information allowed to their level of authorization.
- **Where used:** `server/index.js`, `client/pages` 
- **External library/tool:** `jsonwebtoken`

## Rate Limiting

- **Secure programming practice:** Rate Limiting. Works against brute forcing API calls, and locks out users after too many attempts.
- **Where used:** `server/index.js` (`/api/db-register` and `/api/db-login`)
- **External library/tool:** `react-rate-limit`