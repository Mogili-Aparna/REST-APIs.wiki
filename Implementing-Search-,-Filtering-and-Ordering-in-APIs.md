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


### Sorting and Ordering API Results

Sorting, or ordering, is an essential feature for APIs that allows clients to control the sequence of results. This can be implemented efficiently in Django using its built-in `order_by()` method.

---

### **How to Implement Ordering**

**1. Single-Field Ordering**
You can sort API results by a single field, like price, using a query string.

* **URL Example:** `.../api/menu-items?ordering=price`
* **Code Implementation:**
    * First, get the `ordering` parameter from the request query string.
        ```python
        ordering = request.query_params.get('ordering')
        ```
    * Then, apply the `order_by()` method if the parameter exists.
        ```python
        if ordering:
            items = items.order_by(ordering)
        ```
* **Ascending vs. Descending:**
    * To sort in **ascending** order, use the field name directly (e.g., `ordering=price`).
    * To sort in **descending** order, simply prefix the field name with a minus sign (e.g., `ordering=-price`). No code change is needed on the server side.

---

### **2. Multi-Field Ordering**

You can also sort results by multiple fields. This is useful when you need a secondary sorting criterion for items that have the same value in the primary sorting field.

* **URL Example:** `.../api/menu-items?ordering=price,-inventory`
    * This sorts by `price` in ascending order, then by `inventory` in descending order.
* **Code Implementation:**
    * Get the `ordering` query string parameter.
    * Split the string by the comma to get a list of fields.
        ```python
        ordering = request.query_params.get('ordering')
        if ordering:
            ordering_fields = ordering.split(',')
            items = items.order_by(*ordering_fields)
        ```
* **Note:** The `*` before `ordering_fields` is used to unpack the list, passing each field as a separate argument to the `order_by()` method.

---

### **Alternative: `django-filters`**

While Django's native methods work well for function-based views, the `django-filters` package is a more powerful and popular solution, especially for **class-based views**. It provides a more robust way to handle complex filtering, searching, and ordering needs.