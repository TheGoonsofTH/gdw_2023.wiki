# Shifts
## **POST** - /shifts
Create
Request
```json
{
"start_time": "2023-01-01T09:00:00",
  "end_time": "2023-01-01T18:00:00"
}
```
Response
```json
{
"id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
"start_time": "2023-01-01T09:00:00",
 "end_time": "2023-01-01T18:00:00"
}
```
## **GET** - /shifts
Read all
Response
```json
[
  {
    "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
    "start_time": "2023-01-01T08:00:00",
    "end_time": "2023-01-01T17:00:00"
  },
  {
    "id": "b9e2a4c8-315e-4d4f-a267-8cd731413582",
    "start_time": "2023-01-02T09:30:00",
    "end_time": "2023-01-02T18:30:00"
  }
]

```
## **GET** - /shifts/{id}
Read one
Response
```json
{
"id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
"start_time": "2023-01-01T09:00:00",
"end_time": "2023-01-01T18:00:00"
}
```
## **PUT** - /shifts/{id}
Update one
Request
```json
{
"id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
"start_time": "2023-01-01T09:08:00",
"end_time": "2023-01-01T18:08:00"
}
```
Response
```json
{
"id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
"start_time": "2023-01-01T09:08:00",
"end_time": "2023-01-01T18:08:00"
}
```
## **DELETE** - /shifts/{id}
Delete one
Response
```json

// 204 No Content
```

# Worktimes

## **POST** - /users/{userId}/worktimes 
Create

Request
```json
{
  "start_time": "2023-01-01T09:00:00",
  "end_time": "2023-01-01T18:00:00"
}

```

Response
```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "start_time": "2023-01-01T09:00:00",
  "end_time": "2023-01-01T18:00:00"
}

```



## **GET** users/{userId}/worktimes
Read all
Response
```json
[
  {
    "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
    "start_time": "2023-01-01T08:00:00",
    "end_time": "2023-01-01T17:00:00"
  },
  {
    "id": "b9e2a4c8-315e-4d4f-a267-8cd731413582",
    "start_time": "2023-01-02T09:30:00",
    "end_time": "2023-01-02T18:30:00"
  }
]


```

## **GET** /users/{userId}/worktimes/{worktimeId}
Read one

Response
```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "start_time": "2023-01-01T09:00:00",
  "end_time": "2023-01-01T18:00:00"
}

```



## **PUT** /users/{userId}/worktimes/{worktimeId} 
Update one

Request
```json
{
  "start_time": "2023-01-01T09:00:00",
  "end_time": "2023-01-01T18:00:00"
}

```

Response
```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "start_time": "2023-01-01T09:00:00",
  "end_time": "2023-01-01T18:00:00"
}

```



## **DELETE** /users/{userId}/worktimes/{worktimeId}


Response
```json
// 204 No Content
```

# users + payments
## *GET* /users/payments?from={date},user={user},limit={integer},offset={integer}
Response
```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "email": "ben.pritzka@t-koeln.de",
  "role": "basic",
  "date": "<datum>",
  "total": 1337,
  "limit": 727,
  "offset": 42
  "payout": 39.99
}
```

## *Post* /users
Request
```json
{
  "email": "ben.pritzka@th-koeln.de"
}
```
Response
```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "email": "ben.pritzka@th-koeln.de",
  "role": "basic"
}
```
## *GET* /users
Response
```json
[
  {
    "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
    "email": "ben.pritzka@th-koeln.de",
    "role": "basic"
  },
  {
    "id": "b9e2a4c8-315e-4d4f-a267-8cd731413582",
    "email": "robin.schlegel@th-koeln.de",
    "role": "manager"
  }
]
```
## *GET* /users/{id}
Response
```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "email": "ben.pritzka@th-koeln.de",
  "role": "basic"
}
```

## *PUT* /users/{id}
Request
```json
{
   "email": "ben.pritzka@th-koeln.de"
}
```
## *DELETE* /users/{id}
Response
```json
// 204 No Content
```
