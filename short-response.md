# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**

Authentication is verifying who you are and authorization is determining what you're allowed to do. For example, a user would encounter authentication when logging into their account in a website. They have to input their username and password to prove that it is their account. Then a user would encounter authorization when they want to change their password. They will only be authorized to change the password for their own account and they don't have permission to change someone else's password.

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

Passwords should never be stored as plaintext in a database because a malicious attacker can easily breach a database through hacks, misconfigured servers, or bugs that leak data. This means that an attacker could easily find your password if stored in plaintext it would be immediately readable. Instead, it is better to store a password hash instead of the password itself. A password hash is created with hashing which is a process that transforms a string into a fixed-length string called a hash. For a hash to be useful for a password storage, it must have two properties. First, it must go one-way, meaning it is computationally impossible to reverse which makes stolen hashes useless to attackers. Second, it must be pure, meaning the same input always produces the output which makes verification possible.

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**

When you say "HTTP is stateless", you mean that the server has no memory of the client and the request that it made after the process is done. This means that every time the user logs into a page then refreshes the page, the user will have to login again. Cookies are necessary to keep users logged in by carrying an identifier that lets the server know who you are. When the client makes a request for the first time the server will process the request then make a session cookie that contains a unique identifier and sends it back to the client with the response. The session cookie is stored in the browser and every time the client makes a request to the server, the server will read the session cookie. The server then uses that to confirm who is making the request and restores their session state.

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**

To prevent an attacker from running commands like `curl -X DELETE http://localhost:8080/api/users/1` we use session cookies to check if the user is authenticated before the controller runs. But it isn't enough to protect the `DELETE /api/users/:id` route on the server because if you are logged in, you can still delete other users since you are technically an authenticated user. To prevent this, after the user is authenticated, there is another check in the controller to check if they're authorized as well by taking the authenticated user's ID from their session and comparing it to the :id parameter in the route to see if the user owns the account.

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

SQL injection is when a malicious user can insert harmful SQL statements into your code. The code above is unsafe because it uses string interpolation to put the username variable directly into the SQL query. If a user puts `1; DROP TABLE users; --,`, postgres interprets it as two separate statements and executes both, deleting the users table. Parameterized queries fix this problem because instead of having our values directly in the statement we put a `$NUM` placeholder to separate the SQL structure from the values. This makes it so that if a malicious user inputs `1; DROP TABLE users; --` postgres would treat the entire string as a value that is compared to the username column which will not match and keep the table safe from unwanted changes.

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**

The `/api/auth/me` endpoint solves the problem of the frontend not knowing who the logged in user is after a page refresh. Since HTTP is stateless, the frontend loses memory of the current users state it had. But when the frontend calls `/api/auth/me`, the server can read the session cookie and look up the session then return that user's current data without making them login again.
