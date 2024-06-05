### Creating a Spring Boot Project in IntelliJ IDEA

#### 1. Start IntelliJ IDEA
  - Open IntelliJ IDEA.

#### 2. Create a New Project
  - On the Welcome screen or from the top menu bar, select `File -> New -> Project...`.

#### 3. Select Project Type
  - In the New Project wizard, select `Spring Initializr`.
  - Click `Next`.

#### 4. Project Settings
  - **Service URL**: Keep the default value `https://start.spring.io/`.
  - **Project Metadata**:
    - **Group**: `com.sfa`
    - **Artifact**: `saayam-request-service`
    - **Name**: `SaayamRequestService`
    - **Description**: `Saayam Request Service Project`
    - **Package name**: `com.sfa.saayamrequestservice`
    - **Packaging**: `Jar`
    - **Java**: `17`
  - **Project**: Select `Maven` as the project build tool.
  - Make sure to check the option `Create Git repository`.
  - Click `Next`.

    <img src="https://github.com/saayam-for-all/request/assets/143863067/2c6c6cb0-0e65-4f7e-952d-21d6617b2d95" width="500" alt="Project Settings in IntelliJ IDEA">

#### 5. Select Dependencies
  - On the dependencies selection page, add the following dependencies:
    - `Spring Boot DevTools`: Development tools for hot deployment.
    - `Spring Web`: For building web applications, including RESTful web services.
    - `Spring Data JPA`: Provides data access abstraction to work with JPA.
    - `PostgreSQL Driver`: PostgreSQL database driver for connecting to PostgreSQL.
    - `Spring Boot Actuator`: For monitoring and managing application production-ready features (optional).
    - `Lombok`: A library to simplify Java code with annotations, reducing boilerplate code (optional).

      <img src="https://github.com/saayam-for-all/request/assets/143863067/30505c91-69a4-4d7d-b37b-8ba051ea9e98" width="500" alt="Select Dependencies in IntelliJ IDEA">

  - To add dependencies, enter the dependency name in the `Search for dependencies` box and click on the displayed result to add.

#### 6. Complete Project Creation
  - Verify that all options and dependencies are correct.
  - Click `Finish`.

### Project Structure and Configuration

#### 1. Project Structure
  - Ensure that the project structure is as follows:
    ```
    saayam-request-service
    ├── src
    │   ├── main
    │   │   ├── java
    │   │   │   └── com
    │   │   │       └── sfa
    │   │   │           └── saayamrequestservice
    │   │   │               └── SaayamRequestServiceApplication.java
    │   │   ├── resources
    │   │       └── application.properties
    │   ├── test
    │       ├── java
    │           └── com
    │               └── sfa
    │                   └── saayamrequestservice
    │                       └── SaayamRequestServiceApplicationTests.java
    ├── pom.xml
    ├── README.md
    └── Dockerfile
    ```
    <img src="https://github.com/saayam-for-all/request/assets/143863067/ec4eae70-8c39-4bc9-8519-73331fa59aed" width="700" alt="Project Structure">

#### 2. Configure Database Connection
  - Open `src/main/resources/application.properties` and add the following configuration:
    ```properties
    spring.datasource.url=jdbc:postgresql://localhost:5432/saayam
    spring.datasource.username=yourUsername
    spring.datasource.password=yourPassword
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.open-in-view=false
    ```
  - **Note**: Replace `yourUsername` and `yourPassword` with your actual PostgreSQL username and password.

### 3. Build the Project and Generate JAR

#### 1. Clean and Package the Project
  - Open the terminal in IntelliJ IDEA (you can find it at the bottom or use `View -> Tool Windows -> Terminal`).
  - Run the following command to clean and package the project, which generates the JAR file:
    ```sh
    mvn clean package
    ```
  - Ensure the `target` directory in the project root contains the `saayam-request-service-0.0.1-SNAPSHOT.jar` file. You can verify this by navigating to the `target` directory and listing its contents:
    ```sh
    ls target
    ```
    You should see `saayam-request-service-0.0.1-SNAPSHOT.jar` listed among the files.

### Manually Add Docker Support

#### 1. Create Dockerfile
  - In the project root directory, create a file named `Dockerfile` with the following content:
    ```Dockerfile
    FROM openjdk:17-jdk-alpine
    WORKDIR /app
    COPY target/*.jar app.jar
    ENTRYPOINT ["java", "-jar", "app.jar"]
    ```

#### 2. Create docker-compose.yml
  - In the project root directory, create a file named `docker-compose.yml` with the following content:
    ```yaml
    version: '3.8'
    services:
      postgres:
        image: postgres:latest
        environment:
          POSTGRES_DB: saayam
          POSTGRES_USER: yourUsername
          POSTGRES_PASSWORD: yourPassword
        ports:
          - "5432:5432"
        volumes:
          - postgres-data:/var/lib/postgresql/data
      app:
        build: .
        ports:
          - "8080:8080"
        environment:
          SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/saayam
          SPRING_DATASOURCE_USERNAME: yourUsername
          SPRING_DATASOURCE_PASSWORD: yourPassword
          SPRING_JPA_HIBERNATE_DDL_AUTO: update
    volumes:
      postgres-data:
    ```

#### 3. Start Docker Compose
  - In the project root directory, run the following command to start the services:
    ```sh
    docker-compose up --build -d
    ```
  - This will download the latest PostgreSQL image, start the PostgreSQL container, and expose port 5432.

### Connect to PostgreSQL Database Using DataGrip

#### 1. Open DataGrip
  - Launch the DataGrip application.

#### 2. Add New Data Source
  - Click the `+` icon in the top left corner, select `Data Source`, then choose `PostgreSQL`.

#### 3. Configure Connection
  - **Host**: Enter `localhost`.
  - **Port**: Enter `5432`.
  - **Database**: Enter `saayam`.
  - **User**: Enter `yourUsername`.
  - **Password**: Enter `yourPassword`.

    <img src="https://github.com/saayam-for-all/request/assets/143863067/bc947ba7-511b-4817-9c75-196a1e441d73" width="500" alt="Configure PostgreSQL Connection in DataGrip">

#### 4. Test Connection
  - Click the `Test Connection` button to ensure the connection is successful.
  - If the connection is successful, click `OK` to save the connection configuration.

#### 5. Verify Connection
  - In DataGrip, expand the database tree on the left side to see the `saayam` database and its tables, views, etc.

### Next Steps
After completing the project creation and configuration, you can proceed with setting up database connections and defining basic entities and repositories.