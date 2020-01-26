# BASE URL
All API access is over HTTP and accessed from `http://35.225.248.174`. All data is sent and received as JSON.

# ERRORS
There are multiple errors that might happen, and this section is intended to capture all those error, the cause, and possibly some ways to resolve the issue.
### 500: Internal Server Error
* The server encountered an unexpected condition which prevented it from fulfilling the request.
### 404: Not Found
* This error could happen when server could find the data that you ask.
### 400: Bad Request
* Occur when Sign Up, this is because the email that user input are already exist at database. 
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

### GET PRODUCTS

> GET /products

**Reponse**
```json
[
  {
    "_id": "5e2d188905e59e62c210d297",
    "name": "KARAMBIT | DOPPLER (Ruby)",
    "image": "https://steamcommunity-a.akamaihd.net/economy/image/-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpovbSsLQJf2PLacDBA5ciJlY20heL2KoTcl3lT5MB4kOzFyoD8j1yg5UNkaz_xIdfEd1A5aQ3U-lPskunphJHptZvPwSM26CUht3_UmUe3gEpSLrs4ZlidBgY/",
    "wear": "FACTORY NEW",
    "stock": 1,
    "price": 38786883,
    "__v": 0
  },
  {
    "_id": "5e2d187a05e59e62c210d296",
    "name": "SOUVENIR AWP | DRAGON LORE",
    "image": "https://steamcommunity-a.akamaihd.net/economy/image/fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZYMUrsm1j-9xgEObwgfEh_nvjlWhNzZCveCDfIBj98xqodQ2CZknz56I_OKMyJYfwHGCKVIXfkF8BrtDig818Z0ROi6_rwOPWOz5cCRZq5_YtseF8HWUqODb1z07B1sg6IIecSApS3n3y3va2xbCka_-mgCzrWHpPI11dsTLfPm/",
    "wear": "FACTORY NEW",
    "stock": 2,
    "price": 240910826,
    "__v": 0
  },
  {
    "_id": "5e2d18d805e59e62c210d298",
    "name": "AK-47 | BLOODSPORT",
    "image": "https://steamcommunity-a.akamaihd.net/economy/image/-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpot7HxfDhnwMzJemkV0966m4-PhOf7Ia_ummJW4NFOhujT8om73ASy-0RqNW-hLYTAcg5vMgvT_Vm4wefthpO_v8yYwHVlsicr4C3fzQv330_79eypFA/",
    "wear": "FIELD-TESTED",
    "stock": 31,
    "price": 650641,
    "__v": 0
  }
]
```

### Add to cart

> POST /carts


### Checkout

> PATCH /carts/checkout/:customerId

### Delivered

> PATCH /carts/checkout/:customerId
