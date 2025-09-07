# Mock APIs

## 🚀 Introduction
- Mock APIs imitate real API endpoints with **fake data**.  
- Useful when real APIs are not ready but client developers need to start building apps.  
- Data structure is correct, but values are fake.  
- No business logic runs—just **pre-generated, hard-coded responses**.  

---

## ⚙️ How It Works
- Create **mock endpoints** with fake data.  
- Developers can **evaluate the output** and understand what to expect.  
- Client applications can be built **in parallel** with API development.  
- Later, mock endpoints are replaced with **real production endpoints**.  
- Improves collaboration and reduces dependencies between **API developers** and **client developers**.  

---

## 🛠 Steps to Create Mock APIs
1. **Generate mock data** → fake but structured.  
2. **Serve the mock data** through mock API endpoints.  

---

## 🔧 Popular Mock API Tools
- [**Mockaroo**](https://www.mockaroo.com) → Free fake data generator.  
- [**MockAPI**](https://mockapi.io) → Free service to create mock endpoints.  
- [**JSONPlaceholder**](https://jsonplaceholder.typicode.com) → Fake online REST API for testing.  
- [**Beeceptor**](https://beeceptor.com) → Quickly create mock endpoints.  

---

## ☕ Mock APIs in Java
- Java developers often use **mock servers** for API testing:
  - [**WireMock**](http://wiremock.org/) → Mock HTTP server for Java, simulates REST APIs.  
  - [**Mockito**](https://site.mockito.org/) → Popular Java library for mocking in unit tests (not API-specific, but great for service layer).  
  - [**Spring Boot MockMVC**](https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html#spring-mvc-test-framework) → Allows mocking and testing controllers without starting a server.  

---

## ✅ Conclusion
- Mock APIs **speed up development** by removing dependency on live APIs.  
- They **minimize waiting time** and reduce bottlenecks in team workflows.  
- Essential for **agile, parallel development** of client and server applications.  
