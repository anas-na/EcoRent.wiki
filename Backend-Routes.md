# Backend Routes Table

| Http Method | Controller | Action | URL    |
| ----------- | ---------- | ------ | ------ |
| POST        | Users      | CREATE | /users |
| GET         | User       | SHOW   | /users/:id |
| GET         | Categories | GET    | /categories |
| GET         | Items      | GET  | /items |
| GET         | Item       | GET  | /items/:id |
| GET         | Review     | GET  | /items/:id/review |
| POST        | Review     | CREATE | /items/:id/review |
| POST        | Item       | CREATE | /categories/items |
| PUT         | Item       | UPDATE | /categories/items/:id |
| DELETE      | Item       | DESTROY |	/categories/items/:id |