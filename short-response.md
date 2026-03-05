# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

Express is a node framework that “wraps” `node:http` by building on top of the core Node HTTP module. It provides simpler tools for handling requests and responses. For example- If you used `node:http` to handle a `GET /api/users` request, you would have to manually create a server, check `req.url` and `req.method`, and write conditional logic to match the route before sending a response. In Express, you can define the same endpoint with a simple route like `app.get('/api/users', (req, res) => { ... })`. Express automatically handles routing, parsing the request, and providing helper methods like `res.json()` to send JSON responses. As a result, it removes a lot of the boilerplate code you would otherwise write manually with `node:http`.


## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:
In Express, **controllers** are functions that contain the logic for handling a request and sending a response. They are responsible for tasks like retrieving data, processing it, and returning the result to the client. **Middleware** are functions that run before the controller and can modify the request (`req`) or response (`res`) objects. It decides whether the request should continue. Middleware is commonly used for things like authentication, logging, or parsing request bodies. The controller executes the main task and delivers the final response once middleware has processed and prepared the request.


## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
Data can be sent through the URL to an API endpoint using either query strings or route parameters. However, **route parameters** are part of the URL path itself (for example `/api/users/:id`) and are used to identify a specific resource. **Query strings** come after a `?` in the URL (for example `/api/users?role=admin`) and are usually used for filtering, searching, or sorting data. For example, you might use a route parameter to get a specific user like `/api/users/42`. You might use a query string to filter users by role, such as `/api/users?role=admin`.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
Fetching from a relative path like `/api/quotes` sends the request to the same origin as the client application. Which means it has the same protocol, domain, and port. When using a full URL like `https://dog.ceo/api/breeds/image/random`, the request goes to a completely different server, which is considered a cross-origin request. Developers usually use relative paths for their own API because the browser automatically sends the request to the same server that served the frontend. We typically do not send a request like `http://localhost:8080/api/quotes` because using the relative path `/api/quotes` is simpler and automatically adapts if the domain or port changes. It also avoids hard-coding the server address and keeps the request within the same origin.