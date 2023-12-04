| Ressource                                                                | HTTP-Verb | Semantik            | Content-Type (Response) | Content-Type (Request) | Statuscode      |
| ------------------------------------------------------------------------ | --------- | ------------------- | ----------------------- | ---------------------- | --------------- |
| /shifts                                                                  | POST      | Create new Shift    | JSON                    | JSON                   | 201,400,401     |
| /shifts                                                                  | GET       | Read all Shifts     | JSON                    |                        | 200,401         |
| /shifts/{id}                                                             | GET       | Get Shift           | JSON                    |                        | 200,401,404     |
| /shifts/{id}                                                              | PUT       | Update Shift        | JSON                    | JSON                   | 200,400,401,409 |
| /shifts/{id}                                                              | DELETE    | Delete Shift        |                         |                        | 204,401,404     |
| /users/{userId}/worktimes                                                | POST      | Create new Worktime | JSON                    | JSON                   | 201,400,404     |
| /users/{userId}/worktimes                                                | GET       | Read all Worktimes  | JSON                    |                        | 200,404         |
| /users/{userId}/worktimes/{id}                                           | GET       | Get Worktime        | JSON                    |                        | 200,404         |
| /users/{userId}/worktimes/{id}                                           | PUT       | Update Worktime     | JSON                    | JSON                   | 200,400,404     |
| /users/{userId}/worktimes/{id}                                           | DELETE    | Delete Worktime     |                         |                        | 204,404         |
| /users/payments?from={date},user={user},limit={integer},offset={integer} | GET       | Read Payments       | JSON                    |                        | 200,401,404     |
| /users                                                                   | POST      | Create user         | JSON                    | JSON                   | 201,400,401     |
| /users                                                                   | GET       | Read all users      | JSON                    |                        | 200,401         |
| /users/{id}                                                              | GET       | Get user            | JSON                    |                        | 200,401,404     |
| /users/{id}                                                              | PUT       | Update user         |                         | JSON                   | 204,401         |
| /users/{id}                                                              | DELETE    | Delete user         |                         |                        | 204,401         |
| /users                                                                   | DELETE    | Delete all users    |                         |                        | 204,401         | 
