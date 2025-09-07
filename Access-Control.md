Access control, also known as **authorization**, is a crucial part of API security. It determines which users can access specific APIs and what actions they can perform. While **authentication** verifies who a user is, authorization defines what they are allowed to do after being authenticated.

---

### **Roles and Privileges**

The foundation of a good access control system is a well-defined set of **roles** and **privileges**.

* **Privilege:** The ability to perform a specific task (e.g., view customer data, add a menu item).
* **Role:** A collection of privileges assigned to a user or group.

For the Little Lemon restaurant project, different user types have distinct roles with unique privileges:

* **Customer Role:**
    * Browse menu items
    * Add items to cart
    * Place orders
    * Add food reviews
    * Browse their own orders

* **Manager Role:**
    * Add, edit, and delete menu items
    * Browse **all** orders
    * Browse customer data and transaction data
    * Assign orders to delivery crew

* **Delivery Crew Role:**
    * Browse orders **assigned to them**
    * Update the status of an assigned order

---

### **Implementing Access Control**

There are two primary approaches to designing an access control system for an API:

#### **Approach 1: One User, One Role** 👤
You can create a single, comprehensive role that includes all necessary privileges. For example, a **General Manager** role could be created with all privileges of a manager, an accountant, and an HR representative combined. This approach is simple to manage and update. If a new privilege is needed, you can simply add it to the existing role.

#### **Approach 2: One User, Multiple Roles** 👥
This approach assigns a user multiple, task-specific roles. For example, a **General Manager** could be assigned the **Manager** role, the **Accountant** role, and the **HR** role. This is often a more flexible and granular method. If a new privilege is added to the **Accountant** role, the General Manager automatically inherits that privilege without needing a manual update. This makes it easier to assign the right privileges to the right people.

# Authentication versus Authorization

## Introduction
You need to secure your APIs because they provide third-party clients access to your backend data.  
If you don’t secure your APIs properly, anyone can tamper with the data and access sensitive information.  

But even if a client is allowed to access the data, you need to control **who can do what**.  
This is where **authentication** and **authorization** come in.  

Although they sound similar, they are not the same.  
In this reading, you will learn about the difference between authentication and authorization and how you can use them to protect your API endpoints.

---

## Authentication
**Authentication** is the process of verifying the credentials of a user.  
Logging into websites with a username and password is a typical example of authentication.  

- When the username and password match, the website recognizes the user and sets some cookies in the user’s browser.  
- When the user visits another page on that website, the browser sends those cookies within the HTTP request header.  
- The website recognizes the cookies as well as server-side session data and therefore doesn’t ask for credentials until the user logs out again.  

### Token-based authentication flow:
1. The client identifies itself with a username and password.  
2. The API server issues a **bearer token**.  
3. The client includes this bearer token with every API call.  
4. The API server verifies the token and allows (or denies) the action.  

If the credentials are not valid, the client will receive a **`401 - Unauthorized`** HTTP status code.

👉 **Analogy:**  
This is like coming to the office on the first day, submitting your papers and documents, and then receiving your employee card.  
After that, only your employee card will be sufficient to get inside. Authentication works just like that!

The two steps in the API authentication process can be represented by the following two diagrams. 
Authentication process: Getting an access token
<img width="1430" height="221" alt="image" src="https://github.com/user-attachments/assets/995f3046-e78e-45cf-8d12-eb3903accb6b" />
Authenticated API calls
<img width="1430" height="196" alt="image" src="https://github.com/user-attachments/assets/3caec2d2-7e96-40d3-b4e9-763c1df27f7c" />

---

## Authorization
Even with your employee card, you cannot access all the rooms in the office.  
Some areas are restricted and only accessible to people with the right privileges.  

**Authorization** works the same way:  
- Authentication lets you in.  
- Authorization lets you act.  

It checks, *after authentication*, if the user has the proper privileges to perform certain tasks.  

On the server side:  
- Users are typically assigned to one or more groups.  
- After verifying the token, the code checks if the user belongs to the appropriate group to perform the task.  
- If not, the client receives a **`403 - Forbidden`** HTTP status code.

API authorization
<img width="1430" height="254" alt="image" src="https://github.com/user-attachments/assets/484d7278-9c64-4dba-aaa1-26745ff72ada" />

---
## Implementing Authorization

**Privileges** are the tasks that an API user performs, and they are the building blocks of an authorization layer.  

As an API developer, you first identify the required privileges in your project.  

### Example: Bookshop privileges
- Browse the books  
- Add new books  
- Edit books  
- Delete books  
- Place orders  

There can be many other privileges like this.  
Not every user will have every privilege:  
- **Regular customers** → can browse and place orders.  
- **Managers** → can add, edit, and delete books.  

### Role-based distribution
After identifying the privileges, you **distribute them into roles**.  

For example:  
- **Customer role** → browse, place orders  
- **Manager role** → add, edit, delete books  

### Backend authorization check
- Authorization checks are performed in the backend code of each API endpoint that requires a role check.  
- The server verifies if the user belongs to the appropriate group or role.  
- Based on that, it allows or denies the action.  

### Where to create : 
- weblogic server or Django admin panel and other web servers comes with excellent support for the user group system.
- If you log into the admin panel, you will find two distinct sections – users and groups.From here, you can create groups or roles like Manager, Editor, Customer, Admin and so on and assign privileges to these groups. 
-The admin panel allows to manage groups throughout the project. You can add and remove privileges to groups as the project grows,But creating groups with privileges is not enough. After creating these groups and assigning users to them, you need to write some code in the function or class-based views that determine if authenticated users belong to those groups and then make decisions based on that
   

### Conclusion
Authentication and authorization are concepts that differ in function and how they are set up in an API architecture. 
