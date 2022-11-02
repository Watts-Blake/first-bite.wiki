## Users
---
### /users
- get all users
  - return obj: {userId(int): userObj, userId(int): userObj, etc...}
- post new user
  - return obj: {userId(int): userObj}

### /users/:id
- get one user
  - returnObj: {userId(int): userObj}
- put one user
  - returnObj: {userId(int): userObj}
- delete one user
  - returnObj: {'userId': userId(int)}

## Dates
---
### /dates
- get all dates
  - returnObj: {dateId(int): dateObj, dateId(int): dateObj, etc...}
- post new date 
  - returnObj: {dateId(int): dateObj}

### /dates/:id 
- get one date 
  - returnObj: {dateId(int): dateObj}
- put one date
  - returnObj: {dateId(int): dateObj}
- delete one date
  - returnObj: {'dateId': dateId(int)}
