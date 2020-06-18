## Endpoints : 
- The endpoints are `protected`
- The user needs to pass token in the headers to access internal endpoints. 
- The `content_type` for request is `application/json`
- For open endpoints there is a throttling limit of 10 request/day for anonymous user

### Authentication : 

- The system assumes that you can create user using the `admin` login. And then discreetly share the password with the corresponding user. 

## `/api/v1/auth/token/login` 

### Request Type : POST

### POST BODY PARAMS : 

```
{
"username": username,
"password": password
}
```
### Response [Code : 200 OK]

```
{
"auth_token": "somevalueofauthtoken"
}
```

## Protected Endpoints 
- These endpoints are protected via token-auth


- ### `api/v1/restaurant/getrestaurant?country=:country&pincode=:pincode&city=:city` 

### Request Type : GET

### Headers : 

```
{
  'Authorization': 'Token token_value'
}
```
### Response [Code : 200 OK]

```
[
    {
        "name_of_the_restaurant": "Hatfield and Sons",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (93.0752 44.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Morales Ltd",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (87.0752 38.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Edwards LLC",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (89.0752 40.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Rodriguez Inc",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (95.0752 46.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Nelson, Adams and James",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (81.0752 32.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Reese-King",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (85.0752 36.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Andrews LLC",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (83.0752 34.4024)",
        "is_favourite": false,
        "is_open": true
    },
    {
        "name_of_the_restaurant": "Williams-Harrison",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (77.0752 28.4024)",
        "is_favourite": false,
        "is_open": true
    }
]
```


- ### `/api/v1/restaurant/getinfomydistance?lat=:lat&long=:long` 

### Request Type : GET

### Headers : 

```
{
  'Authorization': 'Token token_value'
}
```
### Response [Code : 200 OK]

```
[
    {
        "name_of_the_restaurant": "Hatfield and Sons",
        "opening_time": "10:00:00",
        "closing_time": "23:00:00",
        "city": "Gurugram",
        "pincode": "122018",
        "location": "SRID=4326;POINT (93.0752 44.4024)",
        "is_favourite": false,
        "is_open": true
    },
]

#### Shows output from nearest to farthest.


- ### `/api/v1/restaurant/blacklistrestaurant?rid=:restaurant_id

### Request Type : GET

### Headers : 

```
{
  'Authorization': 'Token token_value'
}
```
### Response [Code : 200 OK]

```
{"Success":"Restaurant has been blacklisted"}
```


- ### `/api/v1/restaurant/favouriterestaurant?rid=:restaurant_id

### Request Type : GET

### Headers : 

```
{
  'Authorization': 'Token token_value'
}
```
### Response [Code : 200 OK]

```
{"Success":"Restaurant has been blacklisted"}
```