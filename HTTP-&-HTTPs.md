## HTTP  
- Hypertext Transfer Protocol, used for transferring data across the internet.

## HTTPS  
- Secured version of HTTP (uses encryption).  
- Client encrypts data → Server decrypts & processes → Server encrypts response → Browser decrypts & displays.  
- Used for sensitive data (e.g., credit card info).

---

## 📌 HTTP Methods (Verbs)

- **GET** → Retrieve a resource.  
- **POST** → Send data & create a record.  
- **PUT** → Update entire resource.  
- **PATCH** → Partially update a resource.  
- **DELETE** → Delete a resource.

---

## 📤 HTTP Requests

Contains:

- HTTP version (e.g., 1.1, 2.0).  
- URL / Path.  
- HTTP Method.  
- Headers (cookies, user agent, referrer, etc.).  
- Body (optional) → e.g., form data, JSON.

---

## 📥 HTTP Responses

Contains:

- Requested resource (response body).  
- Metadata → content length, content type, cookies, ETags, last modified time.  
- Status codes → Special numerical codes.

---

## 🔢 HTTP Status Codes

- **100–199** → Informational.  
- **200–299** → Success.  
- **300–399** → Redirection.  
- **400–499** → Client error.  
- **500–599** → Server error.

### 🔹 Common Examples:

- **200** → Success (GET → found, PUT → updated, DELETE → deleted).  
- **201** → Created.  
- **303/304** → Redirection / Not Modified.  
- **400** → Bad request.  
- **401** → Unauthorized.  
- **403** → Forbidden.  
- **404** → Not found.  
- **500** → Server error.  

👉 These fundamentals (methods, requests, responses, status codes) are key for building sustainable & manageable APIs.

---

# 📌HTTP Methods (Detailed)

In the world of REST APIs, one endpoint can perform multiple tasks. It can deliver a resource, create a new resource, update, or delete it. The endpoint remains the same while the action varies.  

When a client invokes an API, how does the API developer know which of the multiple actions should be performed? This is where **HTTP methods** come in.  

HTTP methods or request types tell the API endpoint what it should do with the resources. They define the action. The API developer makes decisions and manipulates resources appropriately based on the HTTP methods in an HTTP request.  

Here is a list of the most used HTTP methods and which action you should initiate for those calls:  

| HTTP Method | Action |
|-------------|--------|
| **GET**     | Returns the requested resource. If not found, returns a `404 Not Found`. |
| **POST**    | Creates a record. Comes with an HTTP request body containing JSON or Form URL encoded data (payload). If valid, the API creates a new resource. Although you can create multiple resources with a single POST call, it is not best practice. |
| **PUT**     | Replaces a resource. Like POST, comes with data. Usually supplies **all data** for the resource so it can be fully replaced. |
| **PATCH**   | Updates part of a resource. Unlike PUT, which replaces the complete resource, PATCH updates only specific fields. |
| **DELETE**  | Deletes a resource. |

---

### Example Calls

| HTTP Method | Sample Endpoints | Query String / Payload |
|-------------|------------------|-------------------------|
| **GET** | `/api/menu-items` <br> `/api/menu-items/1` <br> `/api/menu-items?category=appetizers` <br> `/api/menu-items?perpage=3&page=2` | A GET call doesn’t need a payload. However, GET calls can have query parameters to filter results. |
| **POST** | `/api/menu-items` <br> `/api/orders` | Example JSON payload:<br><br>```json\n{ "title": "Beef Steak", "price": 5.50, "category": "main" }\n``` |
| **PUT** | `/api/menu-items/1` <br> `/api/orders/1` | Example JSON payload (must include all data):<br><br>```json\n{ "title": "Chicken Steak", "price": 2.50, "category": "main" }\n``` |
| **PATCH** | `/api/menu-items/1` <br> `/api/orders/1` | Example JSON payload (partial update):<br><br>```json\n{ "price": 3.00 }\n``` |
| **DELETE** | `/api/menu-items` <br> `/api/menu-items/1` <br> `/api/orders` <br> `/api/orders/1` | - On a **collection endpoint** (e.g., `/api/menu-items`), deletes the entire collection.<br>- On a **single resource** (e.g., `/api/menu-items/1`), deletes only that resource. |

---

# 🔢Status Codes

Sending appropriate status codes with every API response is essential. And as a developer, you should not just pick any code. Every status code has meaning, so you should choose the most appropriate one based on the situation. Here’s a list of the status code ranges and their purposes. 

## Status Code Range

| Status Code Range | Purpose |
|-------------------|---------|
| **100-199** |• This range is mainly used to pass on some information.<br>• Sometimes an API needs time to process the request and can’t instantly deliver the result.<br>• In such a case, the API developer can set it to keep returning 102 – Processing until the result is ready.<br>• This way, the client understands that the result isn’t ready and should be checked again. |
| **200-299** | • These are the success codes.<br>• For a **PUT, PATCH, or DELETE** call → return 200 – Successful if the operation was successful.<br>• For a successful **POST** call → return 201 – Created when the resource has been created successfully. |
| **300-399** |• These are the redirection codes.<br>• Suppose you changed the API endpoint from /api/items to /api/menu-items.<br>• If the client makes a call to /api/items, you can redirect to the new endpoint /api/menu-items with a 301 – Permanently moved status code so the client updates future calls.|
| **400-499** | • 4xx status codes are used in the following situation: if the client requests something that does not exist, sends an invalid payload with insufficient data, or wants to perform an action that the client is not authorized for.<br>For the above scenarios, the appropriate status codes will be:<br>Examples:<br>  - `404 – Not Found` → resource doesn’t exist<br>  - `400 – Bad Request` → invalid data<br>  - `401 – Unauthorized`<br>  - `403 – Forbidden` → unauthorized action |
| **500-599** | • These alarming status codes are usually automatically generated on the server side if something goes wrong in the code, and the API developer doesn't write code to deal with those errors.<br>Examples:<br>  - Requesting a non-existing resource without validation<br>  - Creating resource with invalid data without validation<br>• Best practice: handle edge cases to avoid 5xx errors. |

---

# 📄Response Types

These days, the most common response types involved with REST APIs are JSON, XML, plain text, and sometimes YAML. Frameworks like DRF come with built-in renderer classes that can convert the data into an appropriate format and display it correctly.

There are also third-party renderers available for this job. While making an API call, the client can specify its desired response format with the **Accept HTTP header**. And that header should be considered to deliver the result in that format using the render classes. Here’s a list of HTTP headers for different response types.  

| Response Type | Request Header |
|---------------|----------------|
| **HTML** | `Accept: text/html` |
| **JSON / JSONP** | `Accept: application/json` |
| **XML** | `Accept: application/xml` <br> `Accept: text/xml` |
| **YAML** | `Accept: application/yaml` <br> `Accept: application/x-yaml` <br> `Accept: text/yaml` |

## JSON versus XML

### Introduction
**JSON** gained popularity because it’s simple and lightweight. Creating or parsing JSON is easier than XML.  
**XML** has its own advantages: it’s more readable for complex data and supports attributes that JSON doesn’t.  

JSON is very popular among JavaScript developers because they can read and write JSON just like regular objects.  

The table below compares features of both formats.

---

### JSON vs XML Comparison

| **Aspect** | **JSON** | **XML** |
|------------|----------|----------|
| **Definition** | JSON (JavaScript Object Notation) is a lightweight, dependency-free data format. | XML (Extensible Markup Language) is a powerful, tag-based format, similar to HTML. XML can represent complex data. |
| **Data Size** | Smaller in size, requires less bandwidth. | More verbose, takes up more bandwidth. |
| **Structure** | Key-value pairs. <br><br> Example:<br>json<br>{<br>&nbsp;&nbsp;&nbsp;&nbsp;"author":&nbsp;"Jack London",<br>&nbsp;&nbsp;&nbsp;&nbsp;"title":&nbsp;"Seawolf"<br>}<br> | Tag-based, no key-value pairs.<br><br> Example:<br>xml<br>&lt;?xml version="1.0" encoding="UTF-8"?&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;root&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;author&gt;Jack London&lt;/author&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;title&gt;Seawolf&lt;/title&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;/root&gt;<br> |
| **Arrays** | Simple representation.<br><br> Example:<br>json<br>{<br>&nbsp;&nbsp;&nbsp;&nbsp;"items":&nbsp;[1,2,3,4,5]<br>}<br> | Verbose representation.<br><br> Example:<br>xml<br>&lt;?xml version="1.0" encoding="UTF-8"?&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;root&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;items&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;element&gt;1&lt;/element&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;element&gt;2&lt;/element&gt;<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;element&gt;3&lt;/element&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;element&gt;4&lt;/element&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;element&gt;5&lt;/element&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/items&gt;<br>&nbsp;&nbsp;&nbsp;&nbsp;&lt;/root&gt;<br> |
| **Performance** | Faster to generate and parse. Requires less memory and processing power. | Slower to generate and parse. Requires more memory and processing power. |
| **Comments** | Does **not** support comments. | Supports comments in the data. |

---

## Summary
- **Use JSON** when speed, simplicity, and lightweight data exchange are required.  
- **Use XML** when you need attributes, metadata, or highly structured/complex data representation.  


# Why Using the Right HTTP Method for CRUD Matters

Knowing and using the right **HTTP method** for each **CRUD (Create, Read, Update, Delete)** operation matters because it makes your API clear, predictable, and reliable.

---

## 1. Clarity & Intent
Each HTTP method communicates the *intention* of the request:

- `POST` → create something new  
- `GET` → retrieve data  
- `PUT` / `PATCH` → update existing data  
- `DELETE` → remove something  

When methods align with CRUD, anyone consuming the API instantly knows what an endpoint does without guessing.

---

## 2. Predictability & Standards
Predictable endpoints reduce the learning curve for developers.  

Example:

* GET /users → list users
* GET /users/42 → fetch user #42
* POST /users → create a user
* PUT /users/42 → update user #42
* DELETE /users/42 → delete user #42


Following this pattern makes APIs intuitive and consistent.

---

## 3. Correct Use of HTTP Semantics
HTTP methods have built-in semantics:

- `GET` → safe and idempotent (can be cached, retried without side effects)  
- `POST` → not idempotent (multiple calls create multiple resources)  
- `PUT` → idempotent (multiple identical requests don’t create duplicates)  
- `DELETE` → idempotent (deleting the same resource twice won’t break things)  

Using the right method ensures these guarantees hold.

---

## 4. Better Integration with Tools & Middleware
API gateways, proxies, caching systems, browsers, and security tools understand HTTP methods:

- `GET` responses can be cached  
- `POST` requests typically bypass caches  

Misusing methods (e.g., `GET` for deletion) can break optimizations or cause security issues.

---

## 5. Improved Developer Experience
* Good method usage makes APIs self-documenting. 
* Developers spend less time reading docs and more time building because the behavior is obvious from the method + endpoint structure.

---

**In short:**  
Using the right HTTP method aligns your API with web standards, making it clear, predictable, reliable, and easier to use or integrate with.

---

*Tip:* Avoid patterns like `GET /deleteUser?id=42`; instead, use `DELETE /users/42` for clarity and consistency.

# Understanding Idempotent in APIs

---

## Definition
An **operation is idempotent** if performing it **multiple times has the same effect as doing it once**.  

- Repeating the request does not change the server state beyond the first call.

---

## Examples in HTTP

| Method   | Idempotent? | Why |
|----------|------------|-----|
| `GET`    | ✅ Yes     | Fetching data repeatedly doesn’t change anything. |
| `PUT`    | ✅ Yes     | Updating a resource with the same data multiple times leaves it unchanged after the first update. |
| `DELETE` | ✅ Yes     | Deleting a resource once or multiple times has the same effect: it’s gone. |
| `POST`   | ❌ No      | Creating a resource multiple times creates multiple new entries. |

---

## Why it matters
- **Reliability:** Clients can retry idempotent requests safely (e.g., after a network error).  
- **Predictability:** The server state won’t “break” after repeated calls.  
- **Caching & optimization:** Some systems use idempotency to cache safely or prevent duplicates.

---

💡 **Quick way to remember:**  
> “If I click it 5 times and the result is the same as clicking once, it’s idempotent.”

