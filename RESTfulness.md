
# REST & REST APIs Summary

## REST & REST APIs Basics
- **API (Application Programming Interface):** Gateway to backend data; allows access and modification.  
- **REST (Representational State Transfer):** Architectural style for designing APIs.  
  - Popular because it’s simple, easy to implement, and production-ready quickly.  

---

## REST API Constraints
1. **Client-Server Architecture**  
   - Server provides resources; client consumes them.  

2. **Stateless**  
   - Server does not store client state.  
   - State is maintained on the client.  
   - Each request must contain all required information.  

3. **Cacheable**  
   - Responses can be cached (browser/server).  
   - Reduces load and speeds up responses.  

4. **Layered System**  
   - API system split into layers (e.g., Firewall → Load balancer → Web server → Database).  
   - Layers can be added/removed without affecting the system.  

5. **Uniform Interface**  
   - Resources must have unique URLs.  
   - Standardized request/response formats (XML, JSON).  
   - Consistent way to modify/process resources.  

6. **Code on Demand (Optional)**  
   - Server can deliver executable code (e.g., JavaScript).  

---

## REST API Resources
- **Resources:** Core part of REST APIs, usually represented as objects.  

### Examples (Little Lemon Restaurant App)
- `.../orders` → list of order objects.  
- `.../orders/16` → specific order object.  
- `.../orders/16/customer` → customer object of that order.  
- `.../orders/16/menu-items` → menu items of that order.  
- `.../menu-items` → all available menu items.  
- `.../menu-items?category=appetizers` → filtered menu items (e.g., only appetizers).  

---

## Statelessness in Practice
- Server only returns **exactly what is asked**.  
- No memory of previous requests.  

### Example
- Requesting `/orders/16` then `/menu-items` → returns all menu items (not order-specific).  
- Must request `/orders/16/menu-items` to get specific items.  

---

## Key Takeaways
- REST APIs = simple, maintainable, and widely used.  
- Follow constraints (stateless, cacheable, layered, etc.) to make an API RESTful.  
- Resources are the building blocks, always represented via unique URLs.  
- Consistency and explicitness are critical (especially due to statelessness).  

# Best Practices for Naming REST API Endpoints

- **Importance of API endpoints**
  - Determines what data the server sends to your app.
  - Conveys purpose clearly for developers and long-term project maintenance.

- **Uniform Resource Identifier (URI)**
  - Also called endpoint or URL path.
  - First thing users notice; first impressions matter.

- **Formatting**
  - Always use **lowercase letters** and **hyphens** to separate words.
  - Avoid underscores, snake_case, camelCase, or title case for endpoint names.
  - Exception: variables like `userId` or `orderId` use **camelCase** wrapped in `{}`.

- **Examples**
  - `/orders` → all orders  
  - `/orders/{orderId}` → specific order  
  - `/orders/{orderId}/menu-items` → menu items for an order  
  - `/customers/{customerId}/orders` → orders of a specific customer

| URI                           | Status | Why                                                                 |
|-------------------------------|--------|---------------------------------------------------------------------|
| /customers                    | Good   | Plural and lowercase                                                |
| /customers/16/phone-number    | Good   | Lowercase and hyphen used to separate words                         |
| /customers/16/address/home    | Good   | Lowercase, no trailing slash, displays hierarchical relationship    |
| /users/{userId}               | Good   | Variable in camelCase, and no hyphen in the variable name           |
| /Customers                    | Bad    | Title case                                                          |
| /generalMembers               | Bad    | camelCase, no hyphens to separate words                             |
| /MenuItems<br>/GeneralMembers  | Bad    | Pascal case                                                         |
| /customers/16/tel-no          | Bad    | Abbreviation                                                        |
| /customers/16/phone_number    | Bad    | Underscores                                                         |
| /customers/16/phonenumber     | Bad    | No separation of words                                              |
| /users/{user-id}              | Bad    | Variable should be in camelCase, and hyphen between words           |


- **Hierarchical relationships**
  - Use forward slashes `/` to indicate related objects:
    - `/library/books/{bookId}/author` → author of a specific book
    - `/authors/{authorId}/books` → all books by an author
<br>

| URI                                     | Status |
|----------------------------------------|--------|
| /store/customers/{customerId}/orders    | Good   |
| /store/orders/{orderId}                 | Good   |
| /store/orders/{orderId}/menu-items      | Good   |

> Similarly, a library can have books from many authors. Each of these books has an ISBN number.<br>

| URI                            | Status |
|--------------------------------|--------|
| /library/authors/books          | Good   |
| /library/book/{bookId}/isbn     | Good   |

- **Use nouns for resources**
  - Always represent resources as nouns, never verbs.
  - Good: `books`, `orders`, `users`  
  - Bad: `getAllBooks`, `deleteUser`, `saveOrder`
  - Avoid using CRUD verbs (`create`, `read`, `update`, `delete`) in endpoint names.
  - Use HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) to perform actions.<br>

| URI                 | Expects       | Status | Why                                                         |
|---------------------|---------------|--------|------------------------------------------------------------|
| /orders             | Collection    | Good   | Uses a noun, not a verb                                    |
| /users/{userId}     | Single user   | Good   | Uses a noun and proper hierarchical relationship and naming convention |
| /order              | Collection    | Bad    | Uses singular noun; collections should be plural          |
| /getOrder           | Single resource | Bad  | Uses a verb, camelCase                                      |
| /getUser/{userId}   | Single user   | Bad    | Uses a verb, camelCase                                      |

-**Avoid special characters**

  -always avoid special characters in API endpoints. They can be confusing and technically complex for users. Consider the following bad examples.<br>

| URI                     | Status | Why                |
|-------------------------|--------|------------------|
| /users/12|23|23/address | Bad    | Special character `|` |
| /orders/16/menu^items   | Bad    | Special character `^` |

<br>

> API can accept multiple ids, then ids should be separated using a comma(even though its a special character), as demonstrated below.<br>

| URI                     | Status | Why                     |
|-------------------------|--------|------------------------|
| /users/12,23,23/address | Good   | Uses a comma for separation |


- **Avoid file extensions in endpoints**
  - Don't use `/orders/{orderId}.json` or `.xml`.
  - Use **query string parameters** instead:
    - `/orders/{orderId}?format=json`
    - `/orders/{orderId}?format=xml`
  - Similarly, to deliver a minified version or source version of a JavaScript file, you use API endpoints like /assets/Js/ jquery/3.6.0/min. Or /assets/js/moment/2.29.4/original.<br>

| URI                                     | Status | Why                        |
|----------------------------------------|--------|----------------------------|
| /sports/basketball/teams/{teamId}.json | Bad    | File extension at the end  |
| /sports/basketball/teams/{teamId}.xml  | Bad    | File extension at the end  |

<br>

> Instead, your client should be able to indicate its expected format in a query string, just like this. <br>

| URI                                             | Status | Why               |
|------------------------------------------------|--------|-----------------|
| /sports/basketball/teams/{teamId}?format=json | Good   | No file extension |
| /sports/basketball/teams/{teamId}?format=xml  | Good   | No file extension |
<br>
> Similarly, if your API is serving a static file, for example, CSS or JavaScript files, you should use endpoints like the following to deliver the minified and original source file. You can also use a query string to get the minified or original version.  Some API developers use the output format like file extension at the end of the regular API endpoints, which is also bad practice.   
<br>

| URI                                | Status | Why                                                        |
|------------------------------------|--------|------------------------------------------------------------|
| /assets/js/jquery/3.12/min          | Good   | No file extension                                         |
| /assets/js/jquery/3.12/source       | Good   | No file extension                                         |
| /assets/js/jquery/3.12/?format=min  | Good   | No file extension                                         |
| /assets/js/jquery/3.12/?format=source | Good | No file extension                                         |
| /menu-items?format=json             | Good   | Perfectly named endpoint with expected output format in a query string |
| /menu-items.json                    | Bad    | Uses the expected output format as the file extension    |

- **Filtering and search**
  - Use query parameters for filtering:
    - `/menu-items?category=appetizer`
    - `/menu-items?category=main` or `/menu-items?category=dessert`<br>

| URI                                  | Status | Why                                           |
|-------------------------------------|--------|-----------------------------------------------|
| /users/{userId}/locations            | Good   | Hierarchical                                  |
| /users/{userId}/locations?country=USA | Good  | camelCase, no separation of words            |
| /articles?per-page=10&page=2         | Good   | Proper use of query string                    |
| /users/{userId}/locations/USA        | Bad    | Doesn't use a query string to filter data    |
| /articles/page/2/items-per-page/10   | Bad    | Redundant and obscure                         |

- **Trailing slashes**
  - When Sharing,Do **not** add a trailing slash at the end of endpoints.
  - Bad: `/orders/`  
  - Good: `/orders`<br>

| URI                               | Status | Why              |
|----------------------------------|--------|-----------------|
| /users/{userId}                   | Good   | No trailing slash |
| /articles/{articleId}/author      | Good   | No trailing slash |
| /users/{userId}/                  | Bad    | Trailing slash   |
| /articles/{articleId}/author/     | Bad    | Trailing slash   |


- **Summary of Best Practices**
  - Use **lowercase** URI formatting.
  - Indicate **hierarchical relationships** with `/`.
  - Use **nouns** for resources.
  - Avoid **file extensions** in endpoint names.
  - Use **query parameters** for filtering and formats.
  - Do **not** use trailing slashes.
  - Maintain a **consistent naming strategy**.

- **Key Takeaway**
  - Well-chosen API endpoint names improve clarity, predictability, and usability for developers and teams.


# API Response Format Handling: Trade-offs

## 1. Using the Accept Header
HTTP provides the `Accept` header so clients can specify the preferred response format:<br>GET /orders/42<br>Accept: application/json<br>or<br>GET /orders/42<br>Accept: application/xml<br>

**Pros:**
- Follows HTTP specification strictly.
- Cleaner URLs.
- Works well when clients can set headers (e.g., apps, Postman).

**Cons:**
- Some clients (web forms, simple curl commands, shared links) can’t easily set headers.
- Harder to test directly in a browser (browsers default to `Accept: text/html`).

---

## 2. Using Query Parameters
Specify the response format in the URL itself:<br>/orders/42?format=json<br>/orders/42?format=xml<br>

**Pros:**
- Easy to test directly in a browser.
- The URL clearly shows the requested format.
- Useful for public APIs with basic clients.

**Cons:**
- Less "pure" REST, since content negotiation is technically meant to happen via headers.
- Can become messy if overused with too many query parameters.

---

## ✅ Best Practice
- **Public APIs:** Prefer the `Accept` header (follows HTTP semantics).  
- **Internal APIs / developer-friendly APIs:** Support query parameters for convenience.Allowing query parameters can be convenient for quick testing, scripting, or internal tools.

> Note: Query parameters can be easier to test in a browser or with simple clients that cannot set headers, making them useful for internal or experimental APIs.

**Tip:** Many APIs support **both**:
- Default to the `Accept` header.
- Allow a `format` query parameter as an easy override.

# Tools for Testing and Interacting with APIs

- **Importance of tools**
  - Help developers work quickly and efficiently.
  - Make API testing and exploration easier.
  - Cross-platform support: Windows, macOS, Linux.
  - Some tools, like Insomnia, will be used throughout the course.

- **Curl**
  - Command-line tool for making HTTP requests.
  - Available on all major operating systems.
  - Sending GET requests: `curl <API_URI>`.
  - Sending POST requests: use `-X POST` and `-d` to include request body.
  - No graphical interface.

| Feature / Aspect          | Postman                                                   | Insomnia                                         |
|---------------------------|-----------------------------------------------------------|-------------------------------------------------|
| **Platform**              | Desktop app + Web version                                  | Desktop app only                                 |
| **Ease of Use**           | Powerful but can be overwhelming for beginners            | Lightweight and very user-friendly             |
| **Collaboration**         | Excellent: team workspaces, share collections             | Limited collaboration features                  |
| **API Types Supported**   | REST, GraphQL, SOAP (with plugins)                        | REST, GraphQL                                   |
| **Advanced Features**     | Testing, automation, mock servers, monitoring             | Focused on requests & responses                 |
| **Performance**           | Can feel heavy                                           | Lightweight and fast                             |
| **Best For**              | Teams, automation, industry-standard workflows            | Learning, experimenting, quick testing         |
| **Cost**                  | Free + Paid plans for advanced features                   | Free (desktop)                                  |
| **Recommendation**        | Use for collaboration and advanced workflows             | Use for quick testing, learning, and simplicity|


- **Summary**
  - Tools covered: **Curl**, **Postman**, **Insomnia**.
  - They help create, test, and interact with APIs efficiently.
