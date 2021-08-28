# Backend Routes Table

| Http Method | Controller | Action | URL    |
| ----------- | ---------- | ------ | ------ |
| POST        | Users      | CREATE | /users |
| GET         | Users      | SHOW   | /users/:id |
| GET         | Categories | GET    | /categories |
| GET         | SubCategories| GET  | /categories/subcategories |
| GET         | SubCategories| GET  | /categories/subcategories/:id |
| POST        | SubCategories | CREATE | /categories/subcategories |
| DELETE      | SubCategories | DESTROY |	/categories/subcategories/:id |