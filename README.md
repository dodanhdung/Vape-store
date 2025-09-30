# Vape Backend Project

This is the backend project for a vape e-commerce website, built with Java and Spring Boot. The project provides RESTful APIs for managing products, users, and authentication.

## ✨ Features

* **User Authentication:** Uses Spring Security and JSON Web Tokens (JWT) to secure the APIs.
* **Product Management:** API to retrieve product information (pagination and sorting are implemented).
* **Layered Architecture:** The code is clearly organized following the Controller - Service - Repository pattern.
* **Database:** Integrated with MySQL and can be quickly initialized using Docker.

## 🚀 Tech Stack

* **Language:** [Java 11](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html)
* **Framework:** [Spring Boot 2.5.4](https://spring.io/projects/spring-boot)
* **Security:** Spring Security, JWT (JSON Web Token)
* **Database:** Spring Data JPA / Hibernate, [MySQL](https://www.mysql.com/)
* **Build Tool:** [Maven](https://maven.apache.org/)
* **Deployment:** [Docker](https://www.docker.com/)

## 🛠️ Setup and Run Instructions

### Prerequisites

* JDK 11
* Maven
* Docker and Docker Compose

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone <YOUR_REPO_URL>
    cd BanVapeBack-f2e0a2ab6a90458861995bfda9a402fbac9d40b7
    ```

2.  **Initialize the MySQL database using Docker:**
    Open a terminal in the project's root directory and run the following command:
    ```bash
    docker-compose up -d
    ```
    This command will create a Docker container for the MySQL database with the pre-configured settings from the `docker-compose.yml` file.

3.  **Configure the application:**
    Open the `src/main/resources/application.properties` file to review and modify the configuration if needed.
    ```properties
    # Server port configuration
    server.port=8088

    # Database connection configuration
    spring.datasource.url=jdbc:mysql://localhost:33066/vape_v1
    spring.datasource.username=vape
    spring.datasource.password=12345678

    # JWT configuration
    jwt.secret=vape_v1
    ```

4.  **Run the application:**
    Use the provided Maven Wrapper to build and run the project:
    ```bash
    # For macOS/Linux
    ./mvnw spring-boot:run

    # For Windows
    ./mvnw.cmd spring-boot:run
    ```
    The application will start at `http://localhost:8088`.

## 📡 API Endpoints

Here are some of the main defined API endpoints:

### Authentication

* `POST /authenticate`
    * **Description:** Log in to obtain a JWT token.
    * **Request Body:**
        ```json
        {
            "username": "user@example.com",
            "password": "your_password"
        }
        ```
    * **Response:**
        ```json
        {
            "status": 200,
            "message": "SUCCESS",
            "data": {
                "token": "your_jwt_token"
            }
        }
        ```

### Products

* `GET /product/getAll`
    * **Description:** Get a list of all products, with support for pagination and sorting.
    * **Request Body:**
        ```json
        {
            "page_number": 1,
            "page_size": 10,
            "sort_field": "name",
            "sort_order": "asc"
        }
        ```
    * **Authentication Required:** No.

---

**Note:** To access protected APIs, you need to include the received token in the request Header as follows:
`Authorization: Vape <your_jwt_token>`