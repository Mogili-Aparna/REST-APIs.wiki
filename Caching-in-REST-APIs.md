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

# 📦 Cache Invalidation Strategies

## 📊 Comparison Table

| Strategy          | How it Works | Pros ✅ | Cons ❌ | Best Use Case |
|-------------------|--------------|---------|---------|---------------|
| **TTL (Expiry)**  | Cache auto-expires after fixed time | Simple, predictable | May serve stale data before expiry | APIs with predictable data refresh (e.g., weather, news) |
| **Manual Flush**  | Dev clears cache after DB update | Always accurate | Requires extra coding | Data updated irregularly (e.g., menu items, product list) |
| **Write-through** | DB write instantly updates cache | Always fresh | Slower writes | Frequently read, occasionally written data |
| **Write-behind**  | Cache writes asynchronously to DB | Super fast writes | Risk of data loss | High write throughput apps (e.g., analytics, logs) |
| **LRU Eviction**  | Oldest/unused entries removed when full | Automatic cleanup | May remove needed data | Limited cache memory scenarios |

---

# 🏗️ Caching Layers in API Architecture

Caching can happen at multiple points in your system:

### 1. **Client-side (Browser / Mobile App)**
- Data stored in browser local storage, memory, or service workers.  
- Controlled via HTTP cache headers (`Cache-Control`, `ETag`).  
- ✅ Reduces server calls.  
- ❌ Limited control from server.  

### 2. **Reverse Proxy Layer (e.g., Nginx, Varnish, Cloudflare)**
- Acts as a **gateway** in front of your web servers.  
- Can cache **static assets (images, CSS)** and **API responses**.  
- Uses rules like **cache by URL**, **invalidate on POST/PUT/DELETE**.  
- ✅ Shields backend from heavy load.  
- Example: Cloudflare edge caching keeps data closer to users.  

### 3. **Web Server Layer (App-level Caching)**
- Server-side frameworks (Django, Spring Boot, Node.js) cache queries or rendered results.  
- Often stored in memory (Redis, Memcached).  
- ✅ Reduces DB calls dramatically.  
- ❌ Still consumes app server resources.  

### 4. **Database Layer**
- DB engines (MySQL, PostgreSQL, MongoDB) often cache queries internally.  
- ✅ Transparent, automatic.  
- ❌ Limited connections, not scalable for high traffic.  

---

# 🐇 Redis as a Cache Layer

Redis is an **in-memory key-value store** widely used for caching API results.

### 🔑 How Redis Caching Works
1. API request comes in.  
2. Server checks Redis with a **cache key** (e.g., `"menu_items_page_1"`).  
3. If found → return cached JSON.  
4. If not found → query DB, store result in Redis with TTL, return to client.  

### ⚡ Benefits
- Super fast (in-memory, ~microseconds).  
- Supports TTL, LRU eviction.  
- Works across multiple app servers (shared cache).  

### 📝 Example (Python + Django)
```python
from django.core.cache import cache
from myapp.models import Menu

def get_menu_items(request, page=1):
    cache_key = f"menu_items_page_{page}"
    items = cache.get(cache_key)
    if not items:
        items = list(Menu.objects.all()[:10])  # paginate
        cache.set(cache_key, items, timeout=300)  # TTL 5 min
    return JsonResponse({"data": items})
```
📝 Example (Java + Spring Boot with Redis)
```java
@Service
public class MenuService {
    @Cacheable(value = "menuItems", key = "#page")
    public List<MenuItem> getMenuItems(int page) {
        return repository.findPage(page);
    }

    @CacheEvict(value = "menuItems", allEntries = true)
    public void updateMenuItem(MenuItem item) {
        repository.save(item);
    }
}

// application.properties
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379
spring.cache.redis.time-to-live=300000  # 5 min
```
🖼️ Caching Flow Diagram
```mermaid
flowchart TD
    A[Client Request] --> B{Cache Hit?}
    B -- Yes --> C[Return Cached Response]
    B -- No --> D["Reverse Proxy (e.g., Nginx/Cloudflare)"]
    D -->|Cached? Yes| C
    D -->|No| E["Web Server Cache (Redis/Memcached)"]
    E -->|Hit| C
    E -->|Miss| F[Database Query]
    F --> G["DB Cache Layer (Query Cache)"]
    G --> H[Return Data]
    H --> E[Update App Cache]
    E --> D[Update Proxy Cache]
    D --> C[Send to Client]
```
🏁 Summary
* Use TTL + Manual flush for balance of performance + accuracy.

* Add Redis for fast, scalable app-level caching.

* Place a Reverse Proxy like Nginx/Varnish/Cloudflare for global performance.

* Let DB handle low-level query caching but don’t depend only on it.

# 🌍 Real-World Cache Invalidation Examples

### 🛒 Amazon (E-commerce Product Pages)
- **Scenario:** Product price or stock changes.
- **Strategy:**  
  - Product detail pages cached at multiple layers.  
  - On update, Amazon **invalidates only that product’s cache** instead of flushing all.  
  - Redis/Memcached clusters store frequently queried product details.  
- **Why:** Ensures users don’t see outdated prices while keeping high performance.  

---

### 🐦 Twitter (User Timeline)
- **Scenario:** Millions of tweets per second.
- **Strategy:**  
  - Timelines are pre-computed and cached in Redis.  
  - When a user tweets, the system **invalidates timeline caches of followers**.  
  - TTL also used to expire old tweets naturally.  
- **Why:** Reduces DB hits, provides near-instant feed refresh.  

---

### 🎥 Netflix (Video Recommendations)
- **Scenario:** Personalized recommendations update frequently.  
- **Strategy:**  
  - Recommendations cached per user session in Redis.  
  - Cache invalidated when new viewing history is recorded.  
- **Why:** Prevents stale suggestions while keeping recommendations fast.  

---

### 📸 Instagram (Media Thumbnails)
- **Scenario:** Users uploading photos/videos globally.  
- **Strategy:**  
  - Thumbnails cached at **CDN edge servers (reverse proxy)**.  
  - When an image is updated or deleted, cache invalidation request is sent to CDN.  
- **Why:** Provides fast image delivery while ensuring deleted content disappears.  

---

### 📰 News Websites
- **Scenario:** Breaking news vs archived articles.  
- **Strategy:**  
  - Breaking news → very short TTL (few minutes).  
  - Archived content → long TTL (days or weeks).  
- **Why:** Balances freshness for new articles with efficiency for static content.  

---

# 🚦 Key Takeaways
- **Selective Invalidation > Full Cache Flush** (scales better).  
- Combine **TTL + Event-driven invalidation** for best results.  
- Tailor strategy to **data type**:  
  - Fast-changing (prices, timelines) → short TTL + event invalidation.  
  - Rarely changing (archived articles) → long TTL.  

# 🔄 Cache Invalidation Flow

```mermaid
flowchart TD
    A[Client Request] --> B{Cache Hit?}
    B -- Yes --> C[Return Cached Data ✅]
    B -- No --> D[Query Database 🗄️]
    D --> E[Store Result in Cache 📝]
    E --> C

    %% Invalidation Path
    F[Data Update Event ✏️] --> G[Trigger Invalidation 🚨]
    G --> H{Which Cache?}
    H -- Redis/Memcached --> I[Delete/Update Cache Entry]
    H -- CDN/Reverse Proxy --> J[Send PURGE Request]
    I --> K[Cache Refresh on Next Request 🔄]
    J --> K
```

---

✅ This diagram shows:
- Normal flow: **Cache hit/miss → DB → store in cache → return**  
- Invalidation flow: **Update event → delete/purge cache → refresh on next request**  

# 🟥 Redis Caching Flow

```mermaid
flowchart TD
    A[Client Request] --> B{Cache Hit in Redis?}
    B -- Yes --> C[Return Value from Redis 🔥]
    B -- No --> D[Query Database 🗄️]
    D --> E[Write Result into Redis 📝]
    E --> C

    %% TTL / Expiration
    E --> F[Set TTL ⏳ on Key]

    %% Invalidation
    G[Data Update Event ✏️] --> H[Invalidate Redis Key ❌]
    H --> I[Next Request Re-populates Cache 🔄]
```

---

✅ This diagram highlights:  
- Redis stores **key-value pairs** with optional **TTL (time-to-live)**.  
- On **cache hit** → data is instantly served.  
- On **cache miss** → query DB, then store in Redis.  
- On **update** → key is invalidated so the next request refreshes cache.  

# 🌐 Reverse Proxy Caching Flow (Nginx / Varnish)

```mermaid
flowchart TD
    A[Client Request 🌍] --> B{Cache Hit in Reverse Proxy?}
    B -- Yes --> C[Serve Cached Response ⚡]
    B -- No --> D[Forward to Web Server 🖥️]
    D --> E[Query Database 🗄️]
    E --> F[Generate Response ✅]
    F --> G[Send Response Back to Reverse Proxy]
    G --> H[Cache Response for Future ⏳]
    H --> C
```

---

### 🔍 How Reverse Proxy Caching Works
- Reverse proxies (like **Nginx** or **Varnish**) sit **in front of your web servers**.  
- They cache **full HTTP responses** (HTML, JSON, API responses).  
- Based on **Cache-Control headers** or custom rules, they decide how long to keep responses.  
- Next time the same request comes, the proxy **serves directly from cache** → reducing load on web + DB.  

**Example (Nginx Caching Snippet):**
```nginx
proxy_cache_path /var/cache/nginx keys_zone=my_cache:10m;
server {
    location /api/ {
        proxy_cache my_cache;
        proxy_pass http://backend;
        proxy_cache_valid 200 1m;
        add_header X-Cache-Status $upstream_cache_status;
    }
}

```
This means:

* Successful API responses (200 OK) are cached for 1 minute.

* Adds a custom header (X-Cache-Status) to check whether the response came from cache or backend.


## Choosing the Right Caching Layer

| Caching Layer          | Where It Sits                          | Best Use Cases / When to Use                                                                 | Real-Life System Examples & What’s Cached                        | Notes / Considerations                                                                 |
|------------------------|----------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Browser / Client Cache** | User’s browser or client device        | Static resources (images, CSS, JS), API GET responses that rarely change                     | **Gmail:** Cached static UI assets (CSS, JS, icons) <br> **YouTube:** Thumbnails, player scripts | Use HTTP headers like `Cache-Control`, `ETag`. Reduces server load and latency.       |
| **CDN / Reverse Proxy Cache** | Between client and server (e.g., Cloudflare, Nginx, Varnish) | Content that is read-heavy and mostly shared across users, semi-static content              | **Netflix:** Movie posters, preview images <br> **Instagram:** Public posts, profile pictures | Handles caching for multiple clients, reduces origin server hits.                     |
| **Application-Level Cache** | Within your app (e.g., in-memory, Redis, Memcached) | Frequently requested dynamic data, session info, DB query results                             | **Twitter:** Timeline tweets per user <br> **Amazon:** Product details, pricing info | Best for complex objects, computations, or DB-heavy operations. TTL management needed.|
| **Database / Query Cache** | Inside database layer or via DB proxy | Expensive queries, aggregations, or reports                                                | **MySQL/PostgreSQL:** Aggregated reports, computed metrics <br> **Reddit:** Popular posts ranking | DB-level caching reduces query load, but may need careful invalidation.               |
| **Edge / Microservice Cache** | Close to the service or microservice | Service-specific data, API results, user-specific computed responses                        | **Uber:** Surge pricing, ETA calculations <br> **Slack:** Recent messages for quick retrieval | Reduces latency for microservices and internal APIs.                                   |
| **Hybrid / Multi-Layer Caching** | Combination of above layers         | Systems with both static + dynamic content, high-read traffic                                | **Facebook:** Feed (CDN + app cache) <br> **E-commerce sites:** Cart + product info caching | Helps balance freshness vs performance; requires good invalidation strategy.          |

### What is “Read-Heavy”?
- **General guideline:** If a resource is requested **hundreds to thousands of times per second**, it is read-heavy.  
- **Example:**  
  - 10k+ hits/min for a shared API or web page → Reverse proxy/CDN caching recommended.  
  - 1–100 hits/sec for dynamic per-user data → Application-level cache is sufficient.  

### Tips for Choosing a Layer
- **Read-heavy & shared data** → Reverse proxy / CDN.  
- **Dynamic per-user data** → App-level cache or microservice cache.  
- **Expensive DB queries** → Database/query cache.  
- **Global static assets** → Browser/CDN cache.  
- **Mixed workloads** → Use multi-layer caching with TTL and invalidation strategy.  

### Additional resources

* [Memcached: Open source, high-performance, distributed memory object caching system](https://memcached.org/)

* [Redis: Open source, in-memory data store used by developers as a database, cache, streaming engine and message broker](https://redis.io/)

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/f0a9a512-fa01-4ccd-a82b-a959841de955" />
