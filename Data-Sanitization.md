# 🛡️ Data Sanitization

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
- Hackers can use `<script>` tags to inject JavaScript.  
- Hackers can use `<img>` tags to add unwanted trackers.  

**Example Attack**  

Tomato Pasta <script>alert('hello')</script>

* Without sanitization → The script executes when the menu item title is displayed.

* With sanitization → `<script>` is converted to `&lt;script&gt;` and is safe.

### ✅ Solution in Django (Python)

Use the bleach library.
Steps
1. Install bleach: `pipenv install bleach`
1. Import in serializers.py: `import bleach`
1. Sanitize field:<br>
           `def validate_title(self, value):`<br>
                `return bleach.clean(value)`<br>
Or sanitize multiple fields:<br>
          `def validate(self, data):`<br>
            `data["title"] = bleach.clean(data["title"])`<br>
            `return data`<br>
### ✅ Solution in Java (Spring Boot)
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

## 📝 Preventing SQL Injection
* SQL injection is performed by injecting SQL queries into input fields to manipulate the database.
* Best practice → Never run raw SQL unless absolutely necessary.

### ✅ Correct vs Incorrect Examples (Python)
Example | Code | Explanation
-- | -- | --
✅ Correct | python<br>cursor.execute("SELECT * FROM menu WHERE id = %s", [menu_id]) | Uses parameterized query without quotes. Secure.
❌ Incorrect (String formatting) | python<br>cursor.execute(f"SELECT * FROM menu WHERE id = {menu_id}") | Input is injected directly → vulnerable.
❌ Incorrect (Quoted placeholder) | python<br>cursor.execute("SELECT * FROM menu WHERE id = '%s'", [menu_id]) | %s inside quotes → treated as string literal, not parameter.

### ✅ Java
Technique | Java Example | Explanation
-- | -- | --
✅ PreparedStatement (Recommended) | java<br>PreparedStatement ps = conn.prepareStatement("SELECT * FROM menu WHERE id = ?");<br>ps.setInt(1, menuId);<br>ResultSet rs = ps.executeQuery(); | Uses placeholders ? and safely escapes inputs.
❌ Statement with Concatenation | java<br>Statement st = conn.createStatement();<br>ResultSet rs = st.executeQuery("SELECT * FROM menu WHERE id = " + menuId); | Vulnerable because user input is directly appended.
✅ ORM (Hibernate / JPA) | java<br>MenuItem item = entityManager.find(MenuItem.class, menuId); | Automatically parameterized queries, safe by default.

---

📌 Conclusion

* Always sanitize input data to prevent XSS and SQL Injection.

* In Django (Python): use bleach for HTML sanitization, and parameterized queries for SQL.

* In Java (Spring Boot): use Jsoup / OWASP Sanitizer for HTML sanitization, and PreparedStatement / ORM for SQL.
 ✅ Following these practices ensures that APIs are secure, robust, and resilient against common attacks.

### Additional resources

* [Overview of security in Django](https://docs.djangoproject.com/en/4.1/topics/security/)
