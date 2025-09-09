# 📄 Pagination in REST APIs

## 🔎 Why Pagination?
- Without pagination, APIs may return **thousands of records** in one response.  
- This wastes **bandwidth**, increases **server load**, and slows down clients.  
- Example: A client requesting the `/orders` endpoint with 1000 orders, when they only need 10.  
- ✅ Pagination solves this by returning results in **smaller chunks**.  
- Always set a **maximum limit per page** to prevent abuse (e.g., rejecting requests over 50 with a `400 Bad Request`).  

## 🔄 Pagination Flow
```mermaid
flowchart LR
    A[Client Request with page & size params] --> B{Backend Service}
    B --> C["Validate inputs (sanitize)"]
    C --> D["Fetch limited rows from DB (SQL safe)"]
    D --> E["Format response: items + metadata"]
    E --> F[Send JSON response back to client]

```

---

## 🐍 Pagination in Django REST Framework

Example: `GET /menu-items?per_page=2&page=4`

Steps:
1. Import paginator:  
   ```python
   from django.core.paginator import Paginator, EmptyPage ```
1. Use it in your view:<br>
`def menu_items(request):`<br>
    `per_page = int(request.GET.get("per_page", 2))`<br>
    `page = int(request.GET.get("page", 1))`<br>
<br>
    `paginator = Paginator(MenuItem.objects.all(), per_page)`<br>
<br>
    `try:`<br>
        `items = paginator.page(page)`<br>
    `except EmptyPage:`<br>
        `items = []`<br>
<br>
    `serializer = MenuItemSerializer(items, many=True)`<br>
    `return JsonResponse(serializer.data, safe=False)`<br>

1. If a page doesn’t exist → return an empty array.
1. If per_page exceeds the allowed max (e.g., 10) → return 400 Bad Request.

## ☕ Pagination in Spring Boot (Java)

* Spring Data JPA provides built-in pagination support.

* Example: GET /menu-items?page=0&size=5

1. Add PagingAndSortingRepository or JpaRepository:
`public interface MenuItemRepository extends JpaRepository<MenuItem, Long> {}`
1. Use Pageable in your controller:<br>
`@RestController`<br>
`@RequestMapping("/menu-items")`<br>
`public class MenuItemController {`<br>
<br>
    `@Autowired`<br>
    `private MenuItemRepository repository;`<br>
<br>
    `@GetMapping`<br>
    `public Page<MenuItem> getMenuItems(`<br>
        `@RequestParam(defaultValue = "0") int page,`<br>
        `@RequestParam(defaultValue = "5") int size`<br>
    `) {`<br>
        `if (size > 10) {`<br>
            `throw new ResponseStatusException(`<br>
                `HttpStatus.BAD_REQUEST, "Max page size is 10"`<br>
            `);`<br>
        `}`<br>
        `Pageable pageable = PageRequest.of(page, size);`<br>
        `return repository.findAll(pageable);`<br>
    `}`<br>
`}`<br>
1. Responses include pagination metadata:
`{`<br>
  `"content": [...],`<br>
  `"totalPages": 20,`<br>
  `"totalElements": 200,`<br>
  `"size": 5,`<br>
  `"number": 0`<br>
`}`<br>

📌 Comparison
<html><head></head><body>
Feature | Django (DRF) | Spring Boot (Java)
-- | -- | --
Pagination library | django.core.paginator | Pageable via Spring Data JPA
Query params | ?per_page=2&page=4 | ?page=0&size=5
Default values | per_page=2, page=1 | page=0, size=5
Max page size limit | Custom check + 400 Bad Request | Custom validation + 400 Bad Request
Empty pages | Return empty array [] | Returns empty content: []

</body></html>




