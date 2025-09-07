### REST API Best Practices

Here are the essential best practices for creating a robust and reliable REST API.

* **Keep It Simple, Stupid (KISS):** An API should perform a single, specific job well. Avoid creating an API that performs multiple tasks, like updating and selecting an item simultaneously. Instead, use separate, focused API calls for each action.

**Example (Little Lemon project):**  
- Manager needs to update the item of the day.  
- **Wrong approach**: API determines the previous item of the day, removes it, randomly picks a new one, and updates it.  
  - Too many responsibilities.  
  - Random choice may not be the most popular item.  
- **Better approach**: Create only one API which updates the menu item.  

### Updating item of the day
1. Manager updates the current item of the day → send a `PATCH` or `PUT` request:  

```http
PATCH /menu-items/16
Content-Type: application/json

{
  "status": "Off"
}

2. Manager selects a new item of the day → send another API request:

PATCH /menu-items/21
Content-Type: application/json

{
  "status": "On"
}
Result: Item 21 is the new item of the day.
This way, endpoints are simple and focused.

* **Filtering, Ordering, and Pagination:** When dealing with large datasets, always provide a way for clients to filter results, sort them (ascending or descending), and retrieve them in smaller, manageable chunks (pagination). This prevents clients from having to process a huge amount of data at once and improves performance.

* **Versioning:** Use versioning to prevent breaking client applications when you make changes to your API. It's recommended to support only two versions of a resource at any given time to avoid complexity and maintenance issues.

* **Caching:** Implement caching to reduce the load on your database and minimize the number of API calls. By setting appropriate HTTP headers, you can allow clients to serve cached results, updating them only when the data has changed.

* **Rate Limiting and Monitoring:**
    * **Rate Limiting:** Protect your API from abuse by limiting the number of calls a user can make within a specific time period (e.g., per minute or per hour).
    * **Monitoring:** Regularly monitor your API's performance by tracking **latency**, **status codes** (especially 4xx and 5xx errors), and **network bandwidth**. This helps you identify and resolve potential problems early.