# PostgreSQL
## Error: Can't seed my database
Error Message: 

`Seed failed Error: SASL: SCRAM-SERVER-FIRST-MESSAGE: client password must be a string`

Solution:
This is due to the PostgreSQL login details in your .env file, under `DATABASE_URL` being incorrect. Check that your login details to your CineCritic database match with your .env file.


