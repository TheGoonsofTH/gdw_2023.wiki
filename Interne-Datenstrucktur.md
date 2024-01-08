## Festangestellte


### Create Employee 
- **POST**  /employees

**Request:** 

```json
{
  "lohn": 4000,
  "stunden": 40,
  "name": "Max Musterman",
  "job": "javascript dev"
}
```



**Response:** 

```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "lohn": 4000,
  "stunden": 40,
  "name": "Max Musterman",
  "job": "javascript dev"
}
```


### Read All Employees 
- **GET**  /employees?start_date={date}&end_date={date}

**Response:** 

```json
[
   {
      "id":"a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
      "lohn":4000,
      "stunden":40,
      "name":"Max Musterman",
      "job":"javascript dev"
   },
   {
      "id":"b9e2a4c8-315e-4d4f-a267-8cd731413582",
      "lohn":3500,
      "stunden":35,
      "name":"Maria Musterfrau",
      "job":"python dev"
   }
]
```



### Read Employee by ID 
- **GET**  /employees/{id}

**Response:** 

```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "lohn": 4000,
  "stunden": 40,
  "name": "Max Musterman",
  "job": "javascript dev"
}
```


### Update Employee by ID 
- **PUT**  /employees/{id}

**Request:** 

```json
{
  "lohn": 4500,
  "stunden": 45,
  "name": "Maxine Mustergirl",
  "job": "senior javascript dev"
}
```



**Response:** 

```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "lohn": 4500,
  "stunden": 45,
  "name": "Maxine Mustergirl",
  "job": "senior javascript dev"
}
```


### Delete Employee by ID 
- **DELETE**  /employees/{id}

**Response:** 

```json
// No content
```



## Projekt


### Create Project 
- **POST**  /projects

**Request:** 

```json
{
  "estimated_hours": 200,
  "budget": 22000.0,
  "start_date":"28.01.2023"
}
```



**Response:** 

```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "estimated_hours": 200,
  "budget": 22000.0,
  "start_date":"28.01.2023",
  "status":"created"
}
```


### Read All Projects 
- **GET**  /projects

**Response:** 

```json
[
  {
    "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
    "estimated_hours": 200,
    "budget": 22000.0
    "start_date":"28.01.2023",
    "status":"created"
  },
  {
    "id": "b9e2a4c8-315e-4d4f-a267-8cd731413582",
    "estimated_hours": 150,
    "budget": 18000.0,
    "start_date":"28.01.2023",
    "end_date":"01.06.2023
    "status":"running"
  }
]
```


### Read Project by ID 
- **GET**  /projects/{id}

**Response:** 

```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "estimated_hours": 200,
  "budget": 22000.0
  "start_date":"28.01.2023",
  "status":"created"
}
```


### Update Project by ID 
- **PUT**  /projects/{id}

**Request:** 

```json
{
  "estimated_hours": 250,
  "budget": 25000.0
  "start_date":"28.01.2023"
}
```



**Response:** 

```json
{
  "id": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "estimated_hours": 250,
  "budget": 25000.0
  "start_date":"28.01.2023"
  "status":"created"
}
```


### Delete Project by ID 
- **DELETE**  /projects/{id}

**Response:** 

```json
// No content
```



## Distribution

### Generate Distribution 
- GET  /projects/{id}/distribution/generate?goal={cheap,fast}


**Response:** 

```json
{
  "projekt": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "used_budget": 25000.0
  "estimated_end_date":"29.05.2023"
  "start_date":"28.01.2023",
  "end_date":"01.06.2023,
  "employees":[
	   {
	      "id":"a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
	      "lohn":4000,
	      "stunden":40,
	      "name":"Max Musterman",
	      "job":"javascript dev"
	   },
	   {
	      "id":"b9e2a4c8-315e-4d4f-a267-8cd731413582",
	      "lohn":3500,
	      "stunden":35,
	      "name":"Maria Musterfrau",
	      "job":"python dev"
	   }
	],
  "freelancer":[
	   {
	      "id":"a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
	      "lohn":4000,
	      "stunden":40,
	      "name":"Max Musterman",
	      "job":"javascript dev"
	   },
	   {
	      "id":"b9e2a4c8-315e-4d4f-a267-8cd731413582",
	      "lohn":3500,
	      "stunden":35,
	      "name":"Maria Musterfrau",
	      "job":"python dev"
	   }
	]
}
```


### Start with Distribution 
- POST  /projects/{id}/start


**Request:** 

```json
{
  "projekt": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "used_budget": 25000.0
  "estimated_end_date":"29.05.2023"
  "start_date":"28.01.2023",
  "end_date":"01.06.2023
  "employees":[
	   {
	      "id":"a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
	      "lohn":4000,
	      "stunden":40,
	      "name":"Max Musterman",
	      "job":"javascript dev"
	   },
	   {
	      "id":"b9e2a4c8-315e-4d4f-a267-8cd731413582",
	      "lohn":3500,
	      "stunden":35,
	      "name":"Maria Musterfrau",
	      "job":"python dev"
	   }
	],
  "freelancer":[
	   {
	      "id":"a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
	      "lohn":4000,
	      "stunden":40,
	      "name":"Max Musterman",
	      "job":"javascript dev"
	   },
	   {
	      "id":"b9e2a4c8-315e-4d4f-a267-8cd731413582",
	      "lohn":3500,
	      "stunden":35,
	      "name":"Maria Musterfrau",
	      "job":"python dev"
	   }
	]
}
```

**Response:** 

```json
{
  "projekt": "a3d8f7b0-62c3-4ec1-8317-4687d8e937be",
  "used_budget": 2000.0
  "estimated_end_date":"29.05.2023"
  "start_date":"28.01.2023",
  "end_date":"01.06.2023
}
```