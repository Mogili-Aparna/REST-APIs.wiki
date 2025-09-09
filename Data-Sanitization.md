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
```text
Tomato Pasta <script>alert('hello')</script>
