# Java Spring Boot: Starter Demo

A beginner-friendly project demonstrating how to build web applications using Java Spring Boot. It covers the essentials of handling web requests and displaying dynamic content.

## 📸 System Preview
### Dynamic Web Page (Thymeleaf)

![Web Preview](assets/web-preview.jpg)

### REST API Response
![API Preview](assets/api-preview.jpg)


## 🚀 Key Workflows

- **Server-Side Rendering**: The app uses Thymeleaf to inject data into HTML templates before they reach your browser.
- **Dynamic Input**: It captures URL parameters (like `?name=YourName`) to change the page content in real-time.
- **Dual Mode**: Shows how a single application can serve both raw data (API) and visual pages (Web UI).

## 🛠 Tech Stack

- Java 17 & Spring Boot 3
- Thymeleaf: For HTML templating
- Maven: For project management
- Lombok: To keep the code clean
- 
Launch:

- Linux/Mac: `./mvnw spring-boot:run`
- Windows: `mvnw.cmd spring-boot:run`

Test it out:

- Default Greeting: http://localhost:8080/greeting
- Custom Name: http://localhost:8080/greeting?name=Xalid

## 📂 Project Structure
```
src/main
├── java/.../GreetingController.java  # Logic for handling requests
└── resources
    ├── static/                        # Style files (CSS)
    └── templates/greeting.html        # The HTML blueprint
```