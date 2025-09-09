<html><head></head><body><p>Got it 👍<br>
I’ll:</p>
<ol>
<li>
<p>Keep <strong>all your content intact</strong> (no dropping/shortening).</p>
</li>
<li>
<p>Add <strong>Java alternatives</strong> for sanitization (Spring Boot / JDBC / Hibernate style).</p>
</li>
<li>
<p>Summarize into a <strong>raw Markdown format</strong> ready to paste into your GitHub wiki.</p>
</li>
<li>
<p>Use <strong>tables</strong> where it makes sense (HTML/JS sanitization, SQL injection prevention).</p>
</li>
</ol>
<p>Here’s the full Markdown:</p>
<pre><code class="language-markdown"># 🛡️ Data Sanitization

## 📌 Introduction
Sanitization is the process of cleaning data from potential threats.  
Without proper sanitization, your API project can be exploited using common attacks like **SQL injection**.  
Additionally, client applications can suffer attacks like **cross-site scripting (XSS)** or **session hijacking** via JavaScript injection.  

👉 Data validation alone is not enough.  
While **Django** performs sanitization behind the scenes, you should implement additional sanitization for project-specific requirements.  

In this section, you will learn:  
- How to avoid **script injection**  
- How to avoid **SQL injection**  
- Alternatives in **Java (Spring / JDBC)**

---

## 📝 Sanitizing HTML and JavaScript

Unless it is intended, you should always check if the client added HTML tags in input and neutralize them by converting special HTML characters into **HTML entities**.  

Why?  
- Hackers can use `&lt;script&gt;` tags to inject JavaScript.  
- Hackers can use `&lt;img&gt;` tags to add unwanted trackers.  

**Example Attack**  
```text
Tomato Pasta &lt;script&gt;alert('hello')&lt;/script&gt;
</code></pre>
<ul>
<li>
<p>Without sanitization → The script executes when the menu item title is displayed.</p>
</li>
<li>
<p>With sanitization → <code>&lt;script&gt;</code> is converted to <code>&amp;lt;script&amp;gt;</code> and is safe.</p>
</li>
</ul>
<hr>
<h3>✅ Solution in Django (Python)</h3>
<p>Use the <strong>bleach</strong> library.</p>
<p><strong>Steps</strong></p>
<ol>
<li>
<p>Install bleach:</p>
<pre><code class="language-bash">pipenv install bleach
</code></pre>
</li>
<li>
<p>Import in <code>serializers.py</code>:</p>
<pre><code class="language-python">import bleach
</code></pre>
</li>
<li>
<p>Sanitize field:</p>
<pre><code class="language-python">def validate_title(self, value):
    return bleach.clean(value)
</code></pre>
</li>
</ol>
<p>Or sanitize multiple fields:</p>
<pre><code class="language-python">def validate(self, data):
    data["title"] = bleach.clean(data["title"])
    return data
</code></pre>
<hr>
<h3>✅ Solution in Java (Spring Boot)</h3>

Threat | Java Alternative
-- | --
Script Injection / XSS | Use OWASP Java HTML Sanitizer or Jsoup library to clean inputs. Example:
  | ```java
  | import org.jsoup.Jsoup;
  | import org.jsoup.safety.Safelist;
  |  
  | String clean = Jsoup.clean(userInput, Safelist.basic());
  | ```
Centralized Validation | In Spring Boot, use @Valid + @Pattern or custom validators to reject risky inputs.


<hr>
<h2>📌 Conclusion</h2>
<ul>
<li>
<p>Always sanitize input data to prevent <strong>XSS</strong> and <strong>SQL Injection</strong>.</p>
</li>
<li>
<p><strong>In Django (Python)</strong>: use <code>bleach</code> for HTML sanitization, and parameterized queries for SQL.</p>
</li>
<li>
<p><strong>In Java (Spring Boot)</strong>: use <strong>Jsoup / OWASP Sanitizer</strong> for HTML sanitization, and <strong>PreparedStatement / ORM</strong> for SQL.</p>
</li>
</ul>
<p>✅ Following these practices ensures your APIs are <strong>secure, robust, and resilient</strong> against common attacks.</p>
<pre><code>
---

Do you also want me to **add code snippets for a Spring Boot REST controller** that automatically applies both sanitization and SQL safety, so your wiki has a direct Python vs Java comparison?
</code></pre></body></html>