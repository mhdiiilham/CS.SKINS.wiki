# BASE URL
All API access is over HTTP and accessed from `http://35.225.248.174`. All data is sent and received as JSON.

# ERRORS
There are multiple errors that might happen, and this section is intended to capture all those error, the cause, and possibly some ways to resolve the issue.
### 500: Internal Server Error
* The server encountered an unexpected condition which prevented it from fulfilling the request.
### 404: Not Found
* This error could happen when server could find the data that you ask.
### 400: Bad Request
* When login, user input wrong username or/and passwrod.
* User validation error: Often happens on Sign Up. Require you to check whether you've sent correct data, all required fields were filled, and all validation passed. Change all fields causing error, and resend your data. Example message: username and password is required, Password min length 8 and max 12.
* when Sign Up, this is because the email that user input are already exist at database.
### 401: Unauthorized
* This might happen when you try to access some endpoint that require authentication (such as create, update, etc)
### 403: Forbidden
* This happen when you want to delete and/or update some data that not belong to you.