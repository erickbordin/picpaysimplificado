# PicPay Simplificado (Simplified PicPay Challenge)

This project is a solution for the well-known "PicPay Backend Challenge". It consists of a simplified payment platform where users can deposit money and make transfers to other users and shopkeepers (merchants).

## 🚀 Learning Journey

**I am currently learning Java and the Spring Ecosystem.** I built this project to practice and solidify my knowledge in backend development, specifically focusing on:
* RESTful API design.
* Object-Oriented Programming (OOP).
* Data manipulation with Spring Data JPA.
* Business logic implementation and validation.

Constructive feedback is highly appreciated as I continue to improve my skills!

## 🛠️ Technologies Used

This project was built using the following stack:

* **Java 21**: The latest LTS version of Java.
* **Spring Boot**: For rapid application development and dependency injection.
* **Spring Data JPA**: For ORM and database interactions.
* **H2 Database**: In-memory database for easy testing and development.
* **Spring Validation**: For validating request data (DTOs).
* **Lombok**: To reduce boilerplate code (Getters, Setters, Constructors).
* **Maven**: For dependency management and build automation.

## ⚙️ How to Run

Since this project uses the H2 in-memory database, you don't need to install any external database software.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR-USERNAME/picpaysimplificado.git](https://github.com/YOUR-USERNAME/picpaysimplificado.git)
    cd picpaysimplificado
    ```

2.  **Run the application:**
    * **On Linux/macOS:**
        ```bash
        ./mvnw spring-boot:run
        ```
    * **On Windows:**
        ```cmd
        mvnw.cmd spring-boot:run
        ```

3.  **Access the API:**
    The application will start on port `8080`. You can test the endpoints using Postman or Insomnia.

## 📝 Features (Challenge Requirements)

* **Users**:
    * Common Users: Can send money and receive money.
    * Shopkeepers (Merchants): Can only receive money.
* **Transactions**:
    * Validate if the payer has enough balance.
    * Validate if the payer is authorized to transfer (Common User vs Shopkeeper).
    * (Optional/Mocked) External authorization service consultation.
* **Error Handling**:
    * Transactional consistency (atomicity).

## 📂 Project Structure

The project follows a standard Spring Boot layered architecture:
* `controller`: REST endpoints.
* `service`: Business logic.
* `repository`: Database access interfaces.
* `domain/model`: Entity classes representing the database tables.
* `dtos`: Data Transfer Objects for API inputs/outputs.

---
*Developed by Érick Bordin as a study project.*
