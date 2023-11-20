| Ressource                                                                | HTTP-Verb | Semantik            | Content-Type (Response) | Content-Type (Request) | Statuscode  |
| ------------------------------------------------------------------------ | --------- | ------------------- | ----------------------- | ---------------------- | ----------- |
| /shifts                                                                  | POST      | Create new Shift    | JSON                    | JSON                   | 400,201     |
| /shifts                                                                  | GET       | Read all Shifts     | JSON                    |                        | 200         |
| /shifts/{id}                                                             | GET       | Get Shift           | JSON                    |                        | 404,200     |
| /shift/{id}                                                              | PUT       | Update Shift        | JSON                    | JSON                   | 200,400,409 |
| /shift/{id}                                                              | DELETE    | Delete Shift        |                         |                        | 204,404     |
| /users/{userId}/worktimes                                                | POST      | Create new Worktime | JSON                    | JSON                   | 400,404,201 |
| /users/{userId}/worktimes                                                | GET       | Read all Worktimes  | JSON                    |                        | 200,404     |
| /users/{userId}/worktimes/{id}                                           | GET       | Get Worktime        | JSON                    |                        | 404,200     |
| /users/{userId}/worktimes/{id}                                           | PUT       | Update Worktime     | JSON                    | JSON                   | 200,400,404 |
| /users/{userId}/worktimes/{id}                                           | DELETE    | Delete Worktime     |                         |                        | 204,404     |
| /users/{id}/payments?from={date},limit={integer},offset={integer}        | GET       | Read Payments       | JSON                    |                        | 200,401,404 |
| /users/payments?from={date},user={user},limit={integer},offset={integer} | GET       | Read Payments       | JSON                    |                        | 200,401     | 
