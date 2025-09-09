# ⚡ Caching in REST APIs

When traffic spikes (e.g., food blog feature → thousands of requests), caching helps your app survive by serving **saved results** instead of generating new ones every time.  

✅ Benefits:  
- Reduces **server load**  
- Saves **bandwidth**  
- Improves **response times**  

---

## 🏗️ Where Caching Happens

Caching can occur in **multiple layers** of a REST API’s architecture:  

1. **Database Layer**  
   - Query caching → store SQL queries & results in memory.  
   - Saves processing power but still requires a DB connection.  

2. **Web Server Layer**  
   - Server-side scripts cache results in:  
     - Files  
     - Redis / Memcached  
   - Prevents hitting the DB for every request.  
   - Example: Data updated **once per day**, but cached result serves **1.4M requests/day**.  

3. **Reverse Proxy Layer**  
   - Distributes requests across multiple web servers.  
   - Uses **caching headers** to serve responses directly.  
   - Protects web servers from overload.  

4. **Client Layer**  
   - Browsers/apps cache responses based on headers.  
   - Saves round-trips to the server.  
   - Limited control (depends on client behavior).  

---

## 🔄 Caching Flow

```mermaid
flowchart TD
    A[Client Request] --> B[Firewall]
    B --> C[Reverse Proxy]
    C --> D[Web Server]
    D --> E[Database Server]

    E --> D
    D --> C
    C --> A

    subgraph Layers
        E -->|Query Cache| E
        D -->|Script Cache / Redis / Memcached| D
        C -->|"Proxy Cache (headers)"| C
        A -->|Browser Cache| A
    end
```
---

🚀 Key Takeaways

* Caching is multi-layered: DB → Web Server → Reverse Proxy → Client.

* Always implement caching server-side (don’t rely only on client).

* Use cache invalidation (flush old cache when data changes).

* Adds resilience against traffic spikes.

## 🐍 Example: Caching in Django with Redis

```python
# settings.py
CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "redis://127.0.0.1:6379/1",
        "OPTIONS": {"CLIENT_CLASS": "django_redis.client.DefaultClient"},
    }
}

# views.py
from django.views.decorators.cache import cache_page
from django.utils.decorators import method_decorator
from django.http import JsonResponse

@method_decorator(cache_page(60 * 15), name="dispatch")  # cache for 15 min
def get_menu_items(request):
    items = list(Menu.objects.values())
    return JsonResponse({"data": items})
```

☕ Example: Caching in Spring Boot
```java
// Application.java
@SpringBootApplication
@EnableCaching
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// Service class
@Service
public class MenuService {

    @Cacheable("menuItems") // cache results under key "menuItems"
    public List<MenuItem> getMenuItems() {
        simulateSlowService();
        return repository.findAll();
    }

    private void simulateSlowService() {
        try { Thread.sleep(3000L); } catch (InterruptedException e) { e.printStackTrace(); }
    }
}

// application.properties
spring.cache.type=simple
# Or for Redis
# spring.cache.type=redis
# spring.redis.host=localhost
# spring.redis.port=6379
```
