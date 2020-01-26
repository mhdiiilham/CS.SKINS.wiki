# BASE URL
All API access is over HTTP and accessed from `http://35.225.248.174`. All data is sent and received as JSON.

# ERRORS
There are multiple errors that might happen, and this section is intended to capture all those error, the cause, and possibly some ways to resolve the issue.
### 500: Internal Server Error
* The server encountered an unexpected condition which prevented it from fulfilling the request.
### 409: Conflict
* Occur when Sign Up, this is because the email that user input are already exist at database. 
### 404: Not Found
* This error could happen when server could find the data that you ask.
### 400: Bad Request
* User validation error: Often happens on Sign Up. Require you to check whether you've sent correct data, all required fields were filled, and all validation passed. Change all fields causing error, and resend your data. Example message: fullname email and password is required, Password min length 6 and max 12.
### 401: Unauthorized
* This might happen when you try to access some endpoint that require authentication (such as create, update, etc)
### 403: Forbidden
* This happen when you want to delete and/or update some data that not belong to you.

# API REFERENCE
### **SIGN UP**
> **POST** /user/register

**Body:**
* fullname: _**REQUIRED**_
* email: _**REQUIRED**_
* password: _**REQUIRED**_

**Response:**

Status: 201
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlMWMwYmRhODYxOTg0MzhhMGZkZDg4ZiIsImVtYWlsIjoiYWRtaW5AaG90YmxvZy5jb20iLCJpYXQiOjE1Nzg4OTYzNDZ9.pbRYw-xiOK7aE4ONHumbS6T6q2fVRdoTHnUdcj0v4zA",
    "fullname": "admin hotblog"
    "email": "admin@admin.com"
}
```

### **SIGN IN**

> **POST** /user

**Body:**
* email: _**REQUIRED**_
* password: _**REQUIRED**_

**Response:**

Status: 202
```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlMWMwYmRhODYxOTg0MzhhMGZkZDg4ZiIsImVtYWlsIjoiYWRtaW5AaG90YmxvZy5jb20iLCJpYXQiOjE1Nzg4OTYzNDZ9.pbRYw-xiOK7aE4ONHumbS6T6q2fVRdoTHnUdcj0v4zA",
    "fullname": "admin",
    "email": "admin@admin.com"
}
```

