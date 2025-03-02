
# 4. Uso de la API

Esta sección documenta los endpoints del backend del Gestor de Eventos, proporcionando ejemplos de uso y explicaciones detalladas sobre autenticación y autorización. La documentación se basa en el OpenAPI Specification (OAS) y se puede visualizar de forma interactiva mediante herramientas como Swagger UI.

---

## Información General

La API sigue el estándar **OpenAPI 3.0.0** y está organizada en tres grupos principales de endpoints:

- **Authentication:** Operaciones para el registro e inicio de sesión.
- **Users:** Gestión de usuarios.
- **Events:** Operaciones relacionadas con la creación, consulta, actualización y eliminación de eventos.

El servidor base por defecto es:  
`http://localhost:5000`

---

## Seguridad y Autorización

La mayoría de los endpoints están protegidos mediante **JWT (JSON Web Tokens)**. Para acceder a estos recursos, se debe incluir en cada solicitud la siguiente cabecera:

```http
Authorization: Bearer <token>
```

El token se obtiene al registrarse o iniciar sesión a través de los endpoints de autenticación. La seguridad se define en el esquema `bearerAuth` del OpenAPI, el cual utiliza el formato JWT.

---

## Endpoints

### 4.1 Authentication

#### Registrar Nuevo Usuario

- **Endpoint:** `POST /register`
- **Descripción:** Registra un nuevo usuario.
- **Request Body:**
  ```json
  {
    "name": "José Pérez",
    "email": "user@example.com",
    "password": "SecurePassword123!"
  }
  ```
- **Respuestas:**
  - **201 - Usuario registrado:**  
    Devuelve el usuario creado junto con un token JWT.
    ```json
    {
      "user": {
        "id": 1,
        "name": "José Pérez",
        "email": "user@example.com"
      },
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```
  - **400 - Error de validación:**  
    Por ejemplo, si faltan campos o el email ya existe.

#### Iniciar Sesión

- **Endpoint:** `POST /login`
- **Descripción:** Autentica a un usuario y genera un token JWT.
- **Request Body:**
  ```json
  {
    "email": "user@example.com",
    "password": "SecurePassword123!"
  }
  ```
- **Respuestas:**
  - **200 - Login exitoso:**  
    Devuelve el usuario autenticado y un token JWT.
    ```json
    {
      "user": {
        "id": 1,
        "name": "José Pérez",
        "email": "user@example.com"
      },
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```
  - **401 - Credenciales inválidas:**  
    Si el email o la contraseña son incorrectos.

---

### 4.2 Usuarios

> **Nota:** Los endpoints de usuarios requieren autenticación (token JWT).

#### Obtener Todos los Usuarios

- **Endpoint:** `GET /users`
- **Descripción:** Devuelve una lista de todos los usuarios.
- **Respuestas:**
  - **200 - Lista de usuarios:**
    ```json
    [
      {
        "id": 1,
        "name": "José Pérez",
        "email": "user@example.com"
      },
      {
        "id": 2,
        "name": "María López",
        "email": "maria@example.com"
      }
    ]
    ```
  - **401 - No autorizado**

#### Obtener Usuario por ID

- **Endpoint:** `GET /users/{id}`
- **Descripción:** Devuelve los detalles de un usuario específico.
- **Parámetros:**
  - `id` (path, integer): ID del usuario.
- **Respuestas:**
  - **200 - Detalles del usuario:**
    ```json
    {
      "id": 1,
      "name": "José Pérez",
      "email": "user@example.com"
    }
    ```
  - **404 - Usuario no encontrado**

#### Actualizar Usuario

- **Endpoint:** `PUT /users/{id}`
- **Descripción:** Actualiza la información de un usuario.
- **Parámetros:**
  - `id` (path, integer): ID del usuario.
- **Request Body:**  
  Ejemplo de actualización:
  ```json
  {
    "name": "José Martínez",
    "email": "jose.martinez@example.com"
  }
  ```
- **Respuestas:**
  - **200 - Usuario actualizado:**  
    Devuelve el usuario actualizado.
  - **400 - Error de validación**

#### Eliminar Usuario

- **Endpoint:** `DELETE /users/{id}`
- **Descripción:** Elimina un usuario.
- **Parámetros:**
  - `id` (path, integer): ID del usuario.
- **Respuestas:**
  - **204 - Usuario eliminado:**  
    Sin contenido.
  - **401 - No autorizado**

---

### 4.3 Eventos

> **Nota:** Los endpoints de eventos requieren autenticación (token JWT).

#### Crear Nuevo Evento

- **Endpoint:** `POST /events`
- **Descripción:** Crea un nuevo evento.
- **Request Body:**
  ```json
  {
    "title": "Conferencia Tech",
    "description": "Evento anual de tecnología",
    "location": "Centro de Convenciones",
    "date": "2024-12-31T20:00:00Z",
    "userId": 1
  }
  ```
- **Respuestas:**
  - **201 - Evento creado:**  
    Devuelve el evento creado, incluyendo su ID.
    ```json
    {
      "id": 1,
      "title": "Conferencia Tech",
      "description": "Evento anual de tecnología",
      "location": "Centro de Convenciones",
      "date": "2024-12-31T20:00:00Z",
      "userId": 1
    }
    ```
  - **400 - Error de validación**

#### Obtener Todos los Eventos

- **Endpoint:** `GET /events`
- **Descripción:** Devuelve una lista de todos los eventos.
- **Respuestas:**
  - **200 - Lista de eventos:**
    ```json
    [
      {
        "id": 1,
        "title": "Conferencia Tech",
        "description": "Evento anual de tecnología",
        "location": "Centro de Convenciones",
        "date": "2024-12-31T20:00:00Z",
        "userId": 1
      },
      {
        "id": 2,
        "title": "Meetup Developer",
        "description": "Encuentro para desarrolladores",
        "location": "Oficina Central",
        "date": "2024-11-15T18:00:00Z",
        "userId": 2
      }
    ]
    ```

#### Obtener Evento por ID

- **Endpoint:** `GET /events/{id}`
- **Descripción:** Devuelve los detalles de un evento específico.
- **Parámetros:**
  - `id` (path, integer): ID del evento.
- **Respuestas:**
  - **200 - Detalles del evento:**
    ```json
    {
      "id": 1,
      "title": "Conferencia Tech",
      "description": "Evento anual de tecnología",
      "location": "Centro de Convenciones",
      "date": "2024-12-31T20:00:00Z",
      "userId": 1
    }
    ```
  - **404 - Evento no encontrado**

#### Actualizar Evento

- **Endpoint:** `PUT /events/{id}`
- **Descripción:** Actualiza la información de un evento.
- **Parámetros:**
  - `id` (path, integer): ID del evento.
- **Request Body:**  
  Ejemplo de actualización:
  ```json
  {
    "title": "Conferencia Tech 2024",
    "description": "Evento anual actualizado",
    "location": "Nuevo Centro de Convenciones",
    "date": "2024-12-31T21:00:00Z"
  }
  ```
- **Respuestas:**
  - **200 - Evento actualizado:**  
    Devuelve el evento actualizado.
  - **400 - Error de validación**

#### Eliminar Evento

- **Endpoint:** `DELETE /events/{id}`
- **Descripción:** Elimina un evento.
- **Parámetros:**
  - `id` (path, integer): ID del evento.
- **Respuestas:**
  - **204 - Evento eliminado:**  
    Sin contenido.
  - **401 - No autorizado**

---

## Ejemplo de Uso de Autenticación

Para acceder a los endpoints protegidos, el cliente debe incluir un token JWT en la cabecera de la solicitud. Por ejemplo:

```http
GET /users HTTP/1.1
Host: localhost:5000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

El token se obtiene al llamar a los endpoints de **/register** o **/login**. Una vez autenticado, el token se debe incluir en cada solicitud a los endpoints que requieren autorización.

---

## Componentes Reutilizables del Esquema OpenAPI

El archivo OpenAPI define varios **schemas** y **security schemes** reutilizables:

### Schemas

- **UserRegister:**  
  Esquema requerido para el registro de un usuario.  
  **Ejemplo:**
  ```json
  {
    "name": "José Pérez",
    "email": "user@example.com",
    "password": "SecurePassword123!"
  }
  ```

- **UserLogin:**  
  Esquema para iniciar sesión.  
  **Ejemplo:**
  ```json
  {
    "email": "user@example.com",
    "password": "SecurePassword123!"
  }
  ```

- **AuthResponse:**  
  Respuesta que incluye el objeto usuario y el token JWT.
  
- **UserResponse:**  
  Información básica del usuario (id, name, email).

- **UserUpdate:**  
  Esquema para actualizar la información del usuario.

- **Event:**  
  Esquema para crear un evento.  
  **Ejemplo:**
  ```json
  {
    "title": "Conferencia Tech",
    "description": "Evento anual de tecnología",
    "location": "Centro de Convenciones",
    "date": "2024-12-31T20:00:00Z",
    "userId": 1
  }
  ```

- **EventResponse:**  
  Esquema que incluye los detalles del evento creado, incluyendo el `id`.

- **EventUpdate:**  
  Esquema para actualizar la información del evento.

- **Error:**  
  Estructura de respuesta en caso de error, que incluye un mensaje y detalles opcionales.

### Security Schemes

- **bearerAuth:**  
  Define el método de autenticación basado en JWT.  
  Los clientes deben enviar el token en la cabecera `Authorization` utilizando el esquema Bearer.

---

Con esta documentación, los desarrolladores pueden entender y utilizar la API del Gestor de Eventos, conocer los detalles de cada endpoint, cómo se estructura el esquema de datos y cómo manejar la autenticación para proteger los recursos.

---

Regresa al [índice principal](../../wiki) para navegar por los demás capítulos de la documentación.
