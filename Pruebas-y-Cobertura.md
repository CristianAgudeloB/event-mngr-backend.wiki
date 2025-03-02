# 5. Pruebas y Cobertura

Esta sección explica cómo ejecutar las pruebas tanto en el backend como en el frontend, y resume los casos de prueba implementados en el backend.

## Ejecución de Pruebas en el Backend

Para ejecutar las pruebas del backend, se utiliza **Jest** junto con **Supertest**. Asegúrate de tener instaladas las dependencias de desarrollo definidas en el `package.json`.

- **Ejecutar Pruebas:**
  ```bash
  npm run test
  ```
- **Generar Reporte de Cobertura:**
  ```bash
  npm run coverage
  ```
  
> **Nota:** El script `npm run test` ejecuta los archivos de prueba ubicados en la carpeta `tests/`. El reporte de cobertura mostrará qué tan bien están cubiertas las funcionalidades implementadas.

## Resumen de Casos de Prueba (Backend)

A continuación se presenta un resumen de los casos de prueba implementados para cada grupo de operaciones en el backend.

#### Operaciones de Autenticación

| Test Case                                  | Endpoint       | Descripción                                             | Resultado Esperado                     |
|--------------------------------------------|----------------|---------------------------------------------------------|----------------------------------------|
| Crear nuevo usuario                        | POST /register | Registro exitoso de un nuevo usuario                    | 201, objeto usuario y token JWT        |
| Error al crear usuario duplicado           | POST /register | Intento de registro con email ya existente              | 400, error "El email ya existe"        |
| Autenticación exitosa                      | POST /login    | Inicio de sesión con credenciales correctas             | 200, objeto usuario y token JWT        |
| Credenciales inválidas                     | POST /login    | Inicio de sesión con contraseña incorrecta              | 401, error "Credenciales incorrectas"  |

#### Operaciones de Usuarios

| Test Case                                        | Endpoint          | Descripción                                                      | Resultado Esperado                        |
|--------------------------------------------------|-------------------|------------------------------------------------------------------|-------------------------------------------|
| Listar todos los usuarios                        | GET /users        | Recuperar la lista de usuarios (requiere token JWT)              | 200, array de usuarios                    |
| Sin autenticación debe fallar                    | GET /users        | Solicitud sin token                                               | 401, error de autorización                |
| Obtener usuario por ID                           | GET /users/{id}   | Obtener datos de un usuario existente                             | 200, objeto usuario                        |
| Error usuario no encontrado                      | GET /users/{id}   | Solicitar un usuario inexistente                                  | 404, error                                  |
| Actualizar usuario                               | PUT /users/{id}   | Actualización exitosa de la información del usuario               | 200, objeto usuario actualizado             |
| Error email duplicado al actualizar              | PUT /users/{id}   | Intento de actualizar con un email ya en uso                      | 400, error "El email ya existe"             |
| Eliminar usuario                                 | DELETE /users/{id}| Eliminación exitosa de un usuario                                   | 204, sin contenido                         |
| Error al eliminar usuario inexistente            | DELETE /users/{id}| Intento de eliminar un usuario que no existe                        | 500, error                                  |

#### Operaciones de Eventos

| Test Case                                        | Endpoint           | Descripción                                                        | Resultado Esperado                         |
|--------------------------------------------------|--------------------|--------------------------------------------------------------------|--------------------------------------------|
| Crear nuevo evento                               | POST /events       | Creación exitosa de un nuevo evento                                | 201, objeto evento con ID asignado         |
| Error al crear evento sin autenticación          | POST /events       | Intento de crear un evento sin token JWT                           | 401, error de autorización                 |
| Listar todos los eventos                         | GET /events        | Recuperar la lista de eventos (requiere token JWT)                 | 200, array de eventos                      |
| Obtener evento específico                        | GET /events/{id}   | Obtener detalles de un evento por su ID                             | 200, objeto evento                         |
| Actualizar evento                                | PUT /events/{id}   | Actualización exitosa de un evento                                  | 200, objeto evento actualizado              |
| Eliminar evento                                  | DELETE /events/{id}| Eliminación exitosa de un evento                                      | 204, sin contenido                         |
| Verificar eliminación en cascada de usuario      | DELETE /users/{id} y GET /events/{id} | Eliminar un usuario y confirmar que sus eventos se eliminen en cascada | Evento eliminado (GET devuelve null)       |

---

Regresa al [índice principal](../../wiki) para navegar por los demás capítulos de la documentación.