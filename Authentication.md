# Authentication

### Registration - creating new user

POST Request to localhost:8080/auth/register with User JSON body. Response will be a JWT token, that could be used for authentication later. <br> <br>
example: <br>
Request: <br>
`{
    "firstName": "Janusz",
    "lastName": "Alfa",
    "email": "janusz.alfa@example.com",
    "password": "securepassword",
    "birthDate": "1990-01-01"
}` <br><br>
Response: <br>
`{
    "token": "eyJhbGciOiJIUzM4NCJ9.eyJzdWIiOiJqb2huLmRvZUBleGFtcGxlLmNvbSIsImlhdCI6MTcxNDA2ODY3NSwiZXhwIjoxNzE0MTU1MDc1fQ.Lj7_NSn-LC11PDaBOJQvFh6Z-bi0Bpf7RifRJ17Ng57FRVAKkkjanXmwpJLlwJOi"
}`

### Login - existing user
POST Request to localhost:8080/auth/login with User (only email and password needed) JSON body. Response will be a JWT token, that could be used for authentication later. <br> <br>
example: <br>
Request: <br>
`{
    "email": "john.doe@example.com",
    "password": "securepassword"
}` <br> <br>
Response: <br>
`{
    "token": "eyJhbGciOiJIUzM4NCJ9.eyJzdWIiOiJqb2huLmRvZUBleGFtcGxlLmNvbSIsImlhdCI6MTcxNDA2OTU5MiwiZXhwIjoxNzE0MTU1OTkyfQ.ucyL1KDCbBtfJ-i78BwwG2YjptF0q90AzIpU-WoPkChcE6hcX5cHITGAmVoau7bj"
}` <br> <br>
Wrong password or email will return 401 Unauthorized status

### Using JWT token
Set gained token as bearer token in Authorization header Http request