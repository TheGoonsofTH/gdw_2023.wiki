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



## **Delete** /users/{userId}/worktimes/{worktimeId}

Response:

Response
```json
// 204 No Content
```

