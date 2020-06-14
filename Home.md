Welcome to the `mydineout` wiki!

The main objective of the wiki is to lay down essentials of the project so that you can get started in no time. 

## Problem Statement 

Members of [Fueled](https://fueled.com) are faced with too many restaurant choices. Make a web service (REST API) that help us decide where to dine.

### Acceptance Criteria
- The web service must support 
* - A list of recommendations filterable by : 
   * - Geographic Location (City, Postal Code, Country etc.)
   * - Distance
   * - Currently Open
- User has the option to mark favourite restaurant and also blacklist a restaurant. 
- Once a restaurant has been blacklisted it is not shown in the search results. 


## Assumptions
- Assume members of Fueled are all honest, capable users: Ignore login, authentication,
authorisation. Each person can remember their own userId and won’t abuse the system. (GIVEN)

- Data persistence
○ DO NOT ​build​ a robust datastore—use an ORM and mock data of at least
■ 3 different “users”
■ 10 different restaurants
○ Do this as cheaply/simply as possible (not intending to test database expertise)
[GIVEN] 


