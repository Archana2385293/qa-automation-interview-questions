# 5. API Testing and SQL (Questions 71-85)

**71. What is a REST API and what are the HTTP methods?**
An interface using HTTP and usually JSON. GET reads, POST creates, PUT replaces, PATCH updates part of a resource, DELETE removes.

**72. What is the difference between PUT and PATCH?**
PUT sends the full resource and replaces it. PATCH sends only the fields to change. PUT is idempotent, and PATCH usually is too if used correctly.

**73. What are the main HTTP status codes you check?**
200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity, 500 Internal Server Error, 503 Service Unavailable.

**74. What is the difference between 401 and 403?**
401 means the caller is not authenticated (missing or invalid credentials). 403 means the caller is authenticated but not allowed to do this.

**75. What do you validate in an API response?**
Status code, response body fields and types (schema validation), headers (Content-Type), response time, error messages for bad input, and side effects such as data actually saved in the database.

**76. How do you test APIs in Postman?**
Create a collection with requests, use environment variables for URLs and tokens, write tests in the Tests tab (pm.test with assertions), chain requests by saving values, and run the collection with the Collection Runner or Newman in a pipeline.

**77. How do you automate API testing in Python?**
Use the requests library inside Pytest. Wrap it in a small client class, validate with assert and jsonschema, parametrize inputs, and run in CI. I have a practice project doing this.

**78. What is authentication in APIs?**
Basic auth, API keys, bearer tokens (JWT) and OAuth 2.0. In tests I get a token in a fixture and send it in the Authorization header.

**79. What is idempotency?**
Calling an operation many times gives the same result as calling it once. GET, PUT and DELETE are idempotent, POST normally is not.

**80. What is API schema (contract) validation?**
Checking that the response structure (required fields, types, formats) matches an agreed schema, for example with JSON Schema. It catches missing fields and wrong types that a status check misses.

**81. What is the difference between SOAP and REST?**
SOAP is a protocol using XML with strict contracts (WSDL). REST is an architectural style using HTTP, usually JSON, and is lighter and more common now.

**82. What are the types of SQL joins?**
INNER JOIN returns matching rows only. LEFT JOIN returns all rows from the left table plus matches. RIGHT JOIN is the reverse. FULL JOIN returns all rows from both. I use LEFT JOIN with a NULL check to find orphan or missing records.

**83. What is the difference between WHERE and HAVING?**
WHERE filters rows before grouping. HAVING filters groups after GROUP BY, usually on aggregates such as COUNT(*) > 1.

**84. Write a query to find duplicate emails.**
SELECT email, COUNT(*) FROM customers GROUP BY email HAVING COUNT(*) > 1;

**85. How do you find the second highest salary, and how do you delete duplicates?**
Second highest: SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp); Delete duplicates by keeping the row with the smallest id: DELETE FROM t WHERE id NOT IN (SELECT MIN(id) FROM t GROUP BY email); Also know DELETE vs TRUNCATE vs DROP, primary vs foreign key, and the use of indexes.
