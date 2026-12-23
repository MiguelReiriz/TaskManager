# Task Manager API

API REST para la gestión de tareas de usuarios, desarrollada con **Java 17 y Spring Boot 4**. Incluye registro y login con autenticación JWT, CRUD de usuarios y tareas y manejo global de errores.

## Tecnologías

- Java 17
- Spring Boot 4 (Spring Web MVC, Spring Data JPA, Spring Security, Validation)
- JWT (jjwt 0.11.5)
- PostgreSQL
- Hibernate
- Lombok
- Maven

## Arquitectura

Arquitectura en capas:

- **Controller**: expone los endpoints REST.
- **Service**: lógica de negocio.
- **Repository**: acceso a datos con Spring Data JPA.
- **Entity**: modelo de base de datos (`User`, `Task`).
- **DTO**: objetos de entrada y salida de la API.
- **Security**: `SecurityConfig`, `JwtFilter` y `JwtService`.
- **Exception**: manejo global de errores (`GlobalExceptionHandler`).

## Funcionalidades

- Registro de usuarios y login con contraseña cifrada (BCrypt) y token JWT.
- CRUD completo de usuarios y tareas.
- Asociación de tareas a usuarios.
- API REST estructurada con manejo global de errores.

## Endpoints

### Autenticación (públicos)

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/register` | Registra un usuario y devuelve un token JWT |
| POST | `/auth/login` | Inicia sesión y devuelve un token JWT |

Body de ejemplo:

```json
{
  "username": "miguel",
  "password": "mi_password"
}
```

### Usuarios (requieren `Authorization: Bearer <token>`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/users` | Lista todos los usuarios |
| GET | `/api/users/{userId}` | Obtiene un usuario |
| POST | `/api/users` | Crea un usuario |
| PUT | `/api/users/{userId}` | Actualiza un usuario |
| DELETE | `/api/users/{userId}` | Elimina un usuario |

### Tareas (requieren `Authorization: Bearer <token>`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/users/{userId}/tasks` | Lista las tareas de un usuario |
| GET | `/api/users/{userId}/tasks/{taskId}` | Obtiene una tarea |
| POST | `/api/users/{userId}/tasks` | Crea una tarea |
| PUT | `/api/users/{userId}/tasks/{taskId}` | Actualiza una tarea |
| DELETE | `/api/users/{userId}/tasks/{taskId}` | Elimina una tarea |

Body de ejemplo (`status` es un texto libre):

```json
{
  "name": "Estudiar Spring",
  "description": "Repasar JWT y JPA",
  "status": "pendiente"
}
```

## Cómo ejecutar el proyecto

### Requisitos

- Java 17
- PostgreSQL en `localhost:5432`
- Maven (o el wrapper `mvnw` incluido)

### Pasos

1. Clona el repositorio:

   ```bash
   git clone https://github.com/MiguelReiriz/TaskManager.git
   cd TaskManager
   ```

2. Crea la base de datos:

   ```sql
   CREATE DATABASE taskdb;
   ```

3. Define las variables de entorno con tus credenciales de PostgreSQL:

   ```bash
   # Linux / macOS
   export DB_USERNAME=postgres
   export DB_PASSWORD=tu_password
   ```

   ```powershell
   # Windows (PowerShell)
   $env:DB_USERNAME="postgres"
   $env:DB_PASSWORD="tu_password"
   ```

4. Arranca la aplicación:

   ```bash
   ./mvnw spring-boot:run
   ```

   La API queda disponible en `http://localhost:8080`.

## Estructura del proyecto

```text
src/main/java/com/miguel/taskmanager
├── config        # Configuración de seguridad
├── controller    # Endpoints REST
├── dto           # Objetos de transferencia de datos
├── entity        # Entidades JPA
├── exception     # Manejo global de errores
├── filter        # Filtro JWT
├── repository    # Repositorios Spring Data
└── service       # Lógica de negocio
```
