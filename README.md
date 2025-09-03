In CC1, I created a PR that adds a new endpoint GET /api/customers for ticket 4. It returns all customers and also the total number of customers because the Customer Service team needs to see all customers at once, not only by ID.
So I added a new route in app.ts before the GET /api/customers/:id. The route sends back { total, customers }.
In postman, if I call GET http://localhost:3000/api/customers, it returns a JSON with 2 customers and the total count. Other endpoints still work fine.
