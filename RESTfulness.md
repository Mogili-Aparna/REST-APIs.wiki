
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
