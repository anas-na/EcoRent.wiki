# Backend Routes Table

| Http Method | Controller | Action | URL    |
| ----------- | ---------- | ------ | ------ |
| POST        | Users      | CREATE | /users |
| GET         | Users      | SHOW   | /user/:id |
| GET         | Categories | GET    | /categories |
| GET         | Items      | GET  | /categories/items |
| GET         | Items      | GET  | /categories/item/:id |
| POST        | Items      | CREATE | /categories/items |
| PUT         | Items      | UPDATE | /categories/items/:id |
| DELETE      | Items      | DESTROY |	/categories/items/:id |