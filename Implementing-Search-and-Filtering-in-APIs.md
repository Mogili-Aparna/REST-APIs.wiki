### Implementing Search and Filtering in APIs

Modern websites and apps rely on search and filtering to help users find information. As an API developer, you can implement these features on the server side to improve performance and user experience.

#### **Why Implement Filtering on the Server Side?**

You have two main options for filtering data:
1.  **Do nothing:** The API returns all records, and the client application handles the filtering.
    * **Pros:** Faster API development time.
    * **Cons:** Inefficient. It can place a heavy load on the server and is not scalable for large datasets (thousands or millions of records) as it requires fetching all records from the database every time.
2.  **Filter on the server:** The API processes filtering criteria and returns only a subset of the data.
    * **Pros:** Efficient, reduces server load, and simplifies client-side development. This is the recommended approach.

#### **How to Implement Filtering in a Django API**

In a Django project, you can use query string parameters to filter API results.

**1. Filter by Category and Price:**
* **Query String:** `?category=main&price_lte=15`
* **Code Implementation (in `views.py`):**
    * Retrieve the parameters:
        ```python
        category_name = request.query_params.get('category')
        to_price = request.query_params.get('price_lte')
        ```
    * Apply the filters using an `if` block:
        ```python
        if category_name:
            items = items.filter(category__title=category_name)
        if to_price:
            items = items.filter(price__lte=to_price)
        ```
* **Note:** The double underscore `__` is used to access fields of a linked model (`category__title`) or to use conditional operators (`price__lte`).

**2. Implementing Search:**
* **Query String:** `?search=chocolate`
* **Code Implementation (in `views.py`):**
    * Retrieve the parameter:
        ```python
        search_query = request.query_params.get('search')
        ```
    * Apply the filter:
        ```python
        if search_query:
            # Filters items where the name starts with the search query (case-sensitive)
            items = items.filter(name__startswith=search_query) 
        ```

#### **Useful Field Lookups (Conditional Operators)**

Field lookups are used to specify conditions for filtering. Here are some examples:

| Field Lookup | Description | Example |
| :--- | :--- | :--- |
| `exact` | Matches an exact value. | `price__exact=10` |
| `lt` | Less than | `price__lt=10` |
| `lte` | Less than or equal to | `price__lte=10` |
| `gt` | Greater than | `price__gt=10` |
| `gte` | Greater than or equal to | `price__gte=10` |
| `startswith` | Matches if the field starts with the given value. | `name__startswith='chocolate'` |
| `istartswith` | Same as `startswith`, but case-insensitive