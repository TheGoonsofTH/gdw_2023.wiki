| Ressource                                                                | HTTP-Verb | Semantik               | Content-Type (Response) | Content-Type (Request) | Statuscode      |
| ------------------------------------------------------------------------ | --------- | ----------------------- | ----------------------- | ---------------------- | --------------- |
| /employees                                                               | POST      | Create new Employee     | JSON                    | JSON                   | 201,400,401     |
| /employees                                                               | GET       | Read all Employees      | JSON                    |                        | 200,401         |
| /employees/{id}                                                          | GET       | Read Employee by ID     | JSON                    |                        | 200,401,404     |
| /employees/{id}                                                          | PUT       | Update Employee by ID   | JSON                    | JSON                   | 200,400,401,409 |
| /employees/{id}                                                          | DELETE    | Delete Employee by ID   |                         |                        | 204,401,404     |
| /projects                                                                | POST      | Create new Project      | JSON                    | JSON                   | 201,400,404     |
| /projects                                                                | GET       | Read all Projects       | JSON                    |                        | 200,404         |
| /projects                                                                | GET       | Read Project by ID      | JSON                    |                        | 200,404         |
| /projects                                                                | PUT       | Update Project by ID    | JSON                    | JSON                   | 200,400,404     |
| /projects                                                                | DELETE    | Delete Project by ID    |                         |                        | 204,404         |
| /projects/{id}/distribution/generate?goal=(cheap,fast)                   | GET       | Generate Distribution   | JSON                    |                        | 200,401,404     |
| /projects/{id}/start                                                     | POST      | Start with Distribution | JSON                    | JSON                   | 201,400,401     |

