## Why Rate Limiting?
- Prevents the **"noisy neighbor problem"** where one client consumes excessive shared resources.  
- Protects against:
  - Traffic spikes from legitimate clients.
  - Load tests from other services.
  - Malicious DDoS attacks.  
- Ensures fair resource usage, lower latency, and reduced request failures.

## Scaling vs. Rate Limiting
- Scaling out (or autoscaling) takes time and may not react quickly enough.  
- Load balancers can throttle requests but:
  - Treat all requests equally.
  - Lack knowledge of operation costs (fast vs. slow/heavy operations).  
- Application-level rate limiting is necessary for finer control.

## Requirements
### Functional
- For each request, return **boolean** → allow or throttle.  

### Non-functional
- **Fast** (per-request check) i.e, low latency
- **Accurate** (avoid unnecessary throttling).  
- **Scalable** (works with many hosts).  
- **Ease of integration** for multiple service teams.  
- **High availability & fault tolerance** → less critical; safe default is *not to throttle* if unsure.

## Simple Single-Host Solution
- **Rules Service + DB**: Stores throttling rules (CRUD).  
- **Rules Retriever**: Polls for updates, caches rules in memory.  
- **Client Identifier**: Builds unique key (login, IP, etc.).  
- **Rate Limiter**: Applies throttling logic using cached rules.  
- **Throttling actions** if exceeded:
  - Reject with error code (`429 Too Many Requests`).  
  - Queue for later.  
  - Drop silently.  

<!-- draw.io diagram -->
<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;dark-mode&quot;:&quot;auto&quot;,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;Electron\&quot; agent=\&quot;Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) draw.io/28.1.2 Chrome/138.0.7204.243 Electron/37.4.0 Safari/537.36\&quot; version=\&quot;28.1.2\&quot;&gt;\n  &lt;diagram name=\&quot;Page-1\&quot; id=\&quot;cdaMnS2MtAzE-1z-Aekc\&quot;&gt;\n    &lt;mxGraphModel dx=\&quot;1018\&quot; dy=\&quot;777\&quot; grid=\&quot;1\&quot; gridSize=\&quot;10\&quot; guides=\&quot;1\&quot; tooltips=\&quot;1\&quot; connect=\&quot;1\&quot; arrows=\&quot;1\&quot; fold=\&quot;1\&quot; page=\&quot;1\&quot; pageScale=\&quot;1\&quot; pageWidth=\&quot;827\&quot; pageHeight=\&quot;1169\&quot; math=\&quot;0\&quot; shadow=\&quot;0\&quot;&gt;\n      &lt;root&gt;\n        &lt;mxCell id=\&quot;0\&quot; /&gt;\n        &lt;mxCell id=\&quot;1\&quot; parent=\&quot;0\&quot; /&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-1\&quot; value=\&quot;client A is allowed to make 500 requests for second\&quot; style=\&quot;shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;backgroundOutline=1;size=15;fillColor=light-dark(#dae8fc, #0669f4);gradientColor=#7ea6e0;strokeColor=#6c8ebf;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;710\&quot; y=\&quot;110\&quot; width=\&quot;90\&quot; height=\&quot;100\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-2\&quot; value=\&quot;Rules DB\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=none;fillColor=none;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;720\&quot; y=\&quot;80\&quot; width=\&quot;70\&quot; height=\&quot;30\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-18\&quot; value=\&quot;\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;180\&quot; y=\&quot;90\&quot; width=\&quot;350\&quot; height=\&quot;360\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-3\&quot; value=\&quot;Rules&amp;amp;nbsp;&amp;lt;div&amp;gt;Service&amp;lt;/div&amp;gt;\&quot; style=\&quot;whiteSpace=wrap;html=1;aspect=fixed;rounded=1;fillColor=light-dark(#fa6800, #ffa05c);fontColor=#000000;strokeColor=#C73500;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;560\&quot; y=\&quot;125\&quot; width=\&quot;70\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-4\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0;entryY=0.5;entryDx=0;entryDy=0;entryPerimeter=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-3\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-1\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-6\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-5\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-3\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-5\&quot; value=\&quot;Throttle&amp;lt;div&amp;gt;Rules&amp;lt;/div&amp;gt;&amp;lt;div&amp;gt;Retriever&amp;lt;/div&amp;gt;\&quot; style=\&quot;whiteSpace=wrap;html=1;aspect=fixed;rounded=1;fillColor=#1ba1e2;fontColor=#ffffff;strokeColor=#006EAF;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;420\&quot; y=\&quot;125\&quot; width=\&quot;70\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-8\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0;entryY=0.5;entryDx=0;entryDy=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-7\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-5\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-7\&quot; value=\&quot;Throttle&amp;lt;div&amp;gt;Rules&amp;lt;/div&amp;gt;&amp;lt;div&amp;gt;cache&amp;lt;/div&amp;gt;\&quot; style=\&quot;whiteSpace=wrap;html=1;aspect=fixed;rounded=1;fillColor=#1ba1e2;fontColor=#ffffff;strokeColor=#006EAF;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;300\&quot; y=\&quot;125\&quot; width=\&quot;70\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-10\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-9\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot;&gt;\n            &lt;mxPoint x=\&quot;335\&quot; y=\&quot;200\&quot; as=\&quot;targetPoint\&quot; /&gt;\n          &lt;/mxGeometry&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-13\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0;entryY=0.5;entryDx=0;entryDy=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-9\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-12\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot;&gt;\n            &lt;mxPoint x=\&quot;410\&quot; y=\&quot;275\&quot; as=\&quot;targetPoint\&quot; /&gt;\n          &lt;/mxGeometry&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-9\&quot; value=\&quot;Rate&amp;lt;br&amp;gt;Limiter\&quot; style=\&quot;whiteSpace=wrap;html=1;aspect=fixed;rounded=1;fillColor=#1ba1e2;fontColor=#ffffff;strokeColor=#006EAF;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;300\&quot; y=\&quot;240\&quot; width=\&quot;70\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-12\&quot; value=\&quot;Request&amp;lt;br&amp;gt;Processor\&quot; style=\&quot;whiteSpace=wrap;html=1;aspect=fixed;rounded=1;fillColor=light-dark(#008A00,#5AF234);fontColor=#ffffff;strokeColor=#005700;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;420\&quot; y=\&quot;240\&quot; width=\&quot;70\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-14\&quot; value=\&quot;allow\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=none;fillColor=none;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;370\&quot; y=\&quot;248\&quot; width=\&quot;50\&quot; height=\&quot;30\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-24\&quot; value=\&quot;\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-15\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-23\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-15\&quot; value=\&quot;Reject\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=none;fillColor=none;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;300\&quot; y=\&quot;358\&quot; width=\&quot;60\&quot; height=\&quot;30\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-17\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0.583;entryY=0.133;entryDx=0;entryDy=0;entryPerimeter=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-9\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-15\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-20\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0;entryY=0.5;entryDx=0;entryDy=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-19\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-9\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-21\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-19\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot;&gt;\n            &lt;mxPoint x=\&quot;130\&quot; y=\&quot;275\&quot; as=\&quot;targetPoint\&quot; /&gt;\n          &lt;/mxGeometry&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-19\&quot; value=\&quot;client&amp;lt;div&amp;gt;identifier&amp;lt;/div&amp;gt;\&quot; style=\&quot;whiteSpace=wrap;html=1;aspect=fixed;rounded=1;fillColor=#1ba1e2;fontColor=#ffffff;strokeColor=#006EAF;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;200\&quot; y=\&quot;240\&quot; width=\&quot;70\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-22\&quot; value=\&quot;Request\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=none;fillColor=none;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;65\&quot; y=\&quot;258\&quot; width=\&quot;70\&quot; height=\&quot;30\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-23\&quot; value=\&quot;503 (service unavailable) /&amp;lt;div&amp;gt;&amp;amp;nbsp;429 (too many requests&amp;lt;/div&amp;gt;\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=none;fillColor=none;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry y=\&quot;353\&quot; width=\&quot;160\&quot; height=\&quot;40\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-25\&quot; value=\&quot;queue\&quot; style=\&quot;strokeWidth=2;html=1;shape=mxgraph.flowchart.direct_data;whiteSpace=wrap;fillColor=#647687;fontColor=#ffffff;strokeColor=#314354;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;570\&quot; y=\&quot;349.5\&quot; width=\&quot;100\&quot; height=\&quot;47\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-27\&quot; style=\&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0;entryY=0.5;entryDx=0;entryDy=0;entryPerimeter=0;\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; source=\&quot;xgm-_3l2ZdepG5ejWadk-15\&quot; target=\&quot;xgm-_3l2ZdepG5ejWadk-25\&quot;&gt;\n          &lt;mxGeometry relative=\&quot;1\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-28\&quot; value=\&quot;This is a&amp;amp;nbsp;&amp;lt;div&amp;gt;request for&amp;lt;/div&amp;gt;&amp;lt;div&amp;gt;client A&amp;lt;/div&amp;gt;\&quot; style=\&quot;shape=callout;whiteSpace=wrap;html=1;perimeter=calloutPerimeter;base=10;rounded=1;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;190\&quot; y=\&quot;170\&quot; width=\&quot;80\&quot; height=\&quot;70\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-29\&quot; value=\&quot;Service Host\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=none;fillColor=none;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;185\&quot; y=\&quot;58\&quot; width=\&quot;90\&quot; height=\&quot;30\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;xgm-_3l2ZdepG5ejWadk-30\&quot; value=\&quot;Request Processing\&quot; style=\&quot;text;html=1;align=center;verticalAlign=middle;resizable=0;points=[];autosize=1;strokeColor=#6c8ebf;fillColor=light-dark(#dae8fc, #2276ec);gradientColor=#7ea6e0;\&quot; vertex=\&quot;1\&quot; parent=\&quot;1\&quot;&gt;\n          &lt;mxGeometry x=\&quot;300\&quot; y=\&quot;10\&quot; width=\&quot;130\&quot; height=\&quot;30\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n      &lt;/root&gt;\n    &lt;/mxGraphModel&gt;\n  &lt;/diagram&gt;\n&lt;/mxfile&gt;\n&quot;}"></div>
<script type="text/javascript" src="https://viewer.diagrams.net/js/viewer-static.min.js"></script>


## Algorithms
- **Fixed Window** / **Sliding Window**.  
- **Token Bucket Algorithm** (most common):
  - Bucket with max size, refill rate, current tokens, last refill timestamp.  
  - Each request consumes tokens (cost = 1 or more).  
  - Refill tokens over time.  
  - Reject if no tokens available.  

### Example:
- Bucket size = 10, refill = 10/s.  
- Request costs 6 → remaining 4.  
- After 200ms, +2 tokens refilled, then request costs 5 → remaining 1.  

## Object-Oriented Design (Single Host)
- **JobScheduler** → runs periodic rules retrieval.  
- **RulesCache** → stores rules in memory.  
- **ClientIdentifierBuilder** → creates client keys.  
- **RateLimiter (TokenBucketRateLimiter)** → checks/updates tokens.  
- **RetrieveRulesTask** → pulls rules from Rules Service.  

## Distributed Rate Limiting
- Problem: Requests may not be evenly distributed across hosts.  
- Each host must **share token usage info** to stay consistent.  
- Buckets can allow **negative tokens** to adjust across hosts.  

### Communication Strategies
1. **Full Mesh** – every host talks to every other host.  
   - Easy to implement, but not scalable (O(n²) messages).  
2. **Gossip Protocol** – random peer-to-peer info exchange (used at Yahoo).  
3. **Distributed Cache** (e.g., Redis cluster) – central authoritative state.  
4. **Leader-Based Coordination** – leader aggregates info and broadcasts results.  
   - Can use Paxos/Raft.  
   - Multiple leaders possible → more overhead but still correct.  

### Transport Protocol
- **TCP** → accurate but slower.  
- **UDP** → faster, but less reliable.  
- Choice depends on accuracy vs. performance tradeoff.

## Integration Approaches
1. **Library inside service**  
   - Fast, no IPC failures.  
   - Tight code integration.  
2. **Daemon (separate process)**  
   - Language-agnostic.  
   - Isolated memory usage.  
   - Easier adoption by service teams.  
   - Slightly slower (IPC overhead).  

## Failure Modes
- Daemon crash or network partition → fewer requests throttled (fails safe).  
- Buckets for inactive clients can be **evicted** to save memory.  
- Synchronization needed:
  - Token bucket state (thread safety).  
  - Cache operations (use concurrent maps).  

## Client Behavior on Throttling
- Retry with **exponential backoff + jitter**.  
- Queue for later processing.  

## Tradeoffs & Scaling
- Works well for clusters up to a few thousand hosts.  
- For massive clusters (tens of thousands), use **dedicated distributed cache**.  
- Tradeoff: Lower latency vs. higher accuracy & cost.  

---
