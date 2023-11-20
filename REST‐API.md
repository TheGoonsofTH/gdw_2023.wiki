
| Ressource       | HTTP-Verb | Semantik            | Content-Type (Response) | Content-Type (Request) | Statuscode  |
| --------------- | --------- | ------------------- | ----------------------- | ---------------------- | ----------- |
| /shifts         | POST      | Create new Shift    | JSON                    | JSON                   | 400,201     |
| /shifts         | GET       | Read all Shifts     | JSON                    |                        | 200         |
| /shifts/{id}    | GET       | Get Shift           | JSON                    |                        | 404,200     |
| /shift/{id}     | PUT       | Update Shift        | JSON                    | JSON                   | 200,400,409 |
| /shift/{id}     | DELETE    | Delete Shift        |                         |                        | 204,404     |
| /worktimes      | POST      | Create new Worktime | JSON                    | JSON                   | 400,201     |
| /worktimes      | GET       | Read all Worktimes  | JSON                    |                        | 200         |
| /worktimes/{id} | GET       | Get Worktime        | JSON                    |                        | 404,200     |
| /worktimes/{id} | PUT       | Update Worktime     | JSON                    | JSON                   | 200,400     |
| /worktimes/{id} | DELETE    | Delete Worktime     |                         |                        | 204,404     |
| /payments?from={date},user={user},limit={integer},offset={integer}| GET       | Read Payments       | JSON                    |                        | 200         |
