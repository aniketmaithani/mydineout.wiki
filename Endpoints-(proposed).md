## Proposed Endpoints 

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


### 2.
```
/api/v1/restaurant/getrestaurant?city=<city>&postalcode=<postal_code>&country=<country>
``` 
- This endpoint list restaurant based on user preference of City, Postal Code and Country.