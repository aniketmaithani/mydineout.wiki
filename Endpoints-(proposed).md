## Proposed Endpoints 

## Authentication 
- The webapp supports basic auth. 


#### 1./api/v1/restaurant/getrestaurant?city=<city>&postalcode=<postal_code>&country=<country>
```
Type of Request : GET
Status Code : 200 OK
```
### Output : [proposed]
```
[
{
id : <id_of_the_restaurant>,
name_of_the_restaurant : <name>,
city: <city>,
postal_code: <postal_code>,
country: <country>,
is_favourite: true/false,
},
{
id : <id_of_the_restaurant>,
name_of_the_restaurant : <name>,
city: <city>,
postal_code: <postal_code>,
country: <country>,
is_favourite: true/false,
}
.
.
.
.
]
```

- This endpoint list restaurant based on user preference of City, Postal Code and Country.


#### 2./api/v1/restaurant/getrestaurantbydistance/
```
Type of Request : POST
Status Code : 201 OK
```

### POST REQUEST PARAMS : 

```
{
"lat": <latitude_of_user_location>,
"long": <longitude_of_user_location>,
"is_open": true/false
}
```


### Output : [proposed]
```
[
{
id : <id_of_the_restaurant>,
name_of_the_restaurant : <name>,
city: <city>,
postal_code: <postal_code>,
country: <country>,
distance: <distance>,
is_favourite: true/false,
is_open: true/false
},
{
id : <id_of_the_restaurant>,
name_of_the_restaurant : <name>,
city: <city>,
postal_code: <postal_code>,
country: <country>,
distance: <distance>,
is_favourite: true/false,
is_open: true/false
}
.
.
.
.
]
```

- This endpoint list restaurant based on user distance to the restaurant and whether the restaurant is currently open or not. 

#### 3./api/v1/restaurant/markfavrestaurant/:id
```
Type of Request : GET
Status Code : 200 OK
```


### Output : [proposed]
```
[
{
id : <id_of_the_restaurant>,
name_of_the_restaurant : <name>,
city: <city>,
postal_code: <postal_code>,
country: <country>,
is_favourite: **true**
}
]
```

- This endpoint allows user to mark his/her favourite restaurant

#### 4./api/v1/restaurant/blacklistrestaurant/:id
```
Type of Request : GET
Status Code : 200 OK
```


### Output : [proposed]
```
[
{
id : <id_of_the_restaurant>,
name_of_the_restaurant : <name>,
city: <city>,
postal_code: <postal_code>,
country: <country>,
blacklist: **true**
}
]
```

- This endpoint allows user to blacklist a restaurant