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
# 🗑️ Cache Invalidation

Cache invalidation is the process of **removing or updating outdated data from the cache** so that clients do not receive stale results.  
Without invalidation, users may see old data even if the underlying database has changed.

---

## 🔑 Common Cache Invalidation Strategies

1. **Time-to-Live (TTL / Expiry)**
   - Each cached item has an expiration time.
   - After expiry, the next request fetches fresh data and refreshes the cache.
   - ✅ Simple, works well for data that changes periodically.

2. **Manual Invalidation (Explicit Flush)**
   - Developer explicitly clears cache when data is updated.
   - Example: When a new order is placed, clear the `orders` cache.
   - ✅ Ensures accuracy, but requires discipline and careful coding.

3. **Write-through**
   - Every database write also updates the cache immediately.
   - ✅ Ensures cache is always fresh, but slightly slower on writes.

4. **Write-behind (Write-back)**
   - Writes go to cache first and asynchronously to DB later.
   - ✅ Very fast, but risk of data loss if cache fails before DB sync.

5. **Least Recently Used (LRU) Eviction**
   - Cache automatically removes old/unused items when memory is full.
   - ✅ Keeps cache size manageable.

---

## 🐍 Django / Python Example

```python
from django.core.cache import cache
from django.http import JsonResponse
from myapp.models import Menu

# TTL-based cache (15 min)
def get_menu_items(request):
    items = cache.get("menu_items")
    if not items:
        items = list(Menu.objects.values())
        cache.set("menu_items", items, timeout=60*15)  # TTL 15 min
    return JsonResponse({"data": items})

# Manual invalidation after update
def add_menu_item(request):
    new_item = Menu.objects.create(name="Pasta")
    cache.delete("menu_items")  # Clear old cache
    return JsonResponse({"added": new_item.name})
```
☕ Spring Boot / Java Example

```java
@Service
public class MenuService {
    
    @Cacheable(value = "menuItems")   // TTL can be configured in cache provider
    public List<MenuItem> getMenuItems() {
        return repository.findAll();
    }

    @CacheEvict(value = "menuItems", allEntries = true) 
    public void addMenuItem(MenuItem item) {
        repository.save(item);   // cache cleared when new item added
    }
}

// application.properties for TTL (Redis)
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379
spring.cache.redis.time-to-live=900000   # 15 min TTL
```

📝 Cache Invalidation Flow Diagram
```mermaid
flowchart TD
    A[Client Request] --> B{Cache Hit?}
    B -- Yes --> C[Return Cached Data]
    B -- No --> D[Fetch from DB]
    D --> E[Update Cache]
    E --> C
```
📝 Cache Expiry & Invalidation Strategies
```mermaid
flowchart TD
    A[Cache] -->|TTL Expired| B[Remove Data & Fetch Fresh]
    A -->|Manual Flush| C[Developer clears cache]
    A -->|LRU Policy| D[Remove least used entries]
    A -->|Write-through| E[Update cache + DB instantly]
    A -->|Write-behind| F[Update cache first, DB async later]
```
