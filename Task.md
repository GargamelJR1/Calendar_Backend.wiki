# Tasks


### Add task
POST request to localhost:8080/task/add <br>
example <br>
`{`
  `"name": "Sample Task",`
  `"description": "This is a sample task without subtasks",`
  `"createdAt": "2024-06-21T10:00:00",`
  `"deadline": "2024-07-01T17:00:00",`
  `"completedAt": null,`
  `"completed": false,`
  `"priority": "High",`
  `"tags": [`
    `"t1",`
    `"t2"`
  `],`
  `"masterTask": 123,`
  `"userEmail": "janusz.alfa@example.com"`
`}`