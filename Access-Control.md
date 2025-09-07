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