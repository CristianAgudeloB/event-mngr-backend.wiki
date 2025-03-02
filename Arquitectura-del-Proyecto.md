# 2. Arquitectura del Proyecto

El backend del Gestor de Eventos está diseñado con una arquitectura modular y escalable, que separa claramente las responsabilidades de cada componente. Esto facilita el mantenimiento, la escalabilidad y la reutilización del código. A continuación, se detalla la arquitectura utilizada:

## Capas y Componentes Principales

- **Rutas (Routes):**  
  Define los endpoints de la API y los asocia a los controladores correspondientes. Cada grupo de rutas se organiza por funcionalidad (por ejemplo, usuarios y eventos), lo que facilita su localización y mantenimiento.

- **Controladores (Controllers):**  
  Se encargan de recibir las solicitudes HTTP, validar la entrada y delegar la lógica de negocio a los servicios. Actúan como intermediarios entre las rutas y la capa de servicios, gestionando la comunicación con el cliente.

- **Servicios (Services):**  
  Contienen la lógica de negocio y se comunican directamente con la base de datos a través de **Prisma**. Aquí se implementan las operaciones para crear, actualizar, consultar y eliminar datos (tanto de usuarios como de eventos).

- **Middlewares:**  
  Implementan funcionalidades transversales como la autenticación, validación de peticiones (usando OpenAPI) y el manejo centralizado de errores. Estos middlewares se ejecutan antes o después de la lógica de negocio, garantizando que las solicitudes cumplan ciertos requisitos.

- **Utilidades (Utils):**  
  Incluyen funciones auxiliares como la generación y verificación de tokens JWT y el manejo de contraseñas mediante bcrypt. Estas funciones se utilizan en distintas partes del proyecto para tareas comunes.

## Integración con Prisma

La utilización de **Prisma** ofrece las siguientes ventajas:
- **Modelado de Datos:** Se define el esquema de la base de datos en el archivo `schema.prisma`.
- **Migraciones Controladas:** Permite versionar y actualizar la base de datos de forma segura mediante migraciones.
- **Consultas Tipadas:** Genera un cliente con tipado estático que ayuda a prevenir errores durante el desarrollo.

## Seguridad y Autenticación

- **JWT (JSON Web Tokens):**  
  Se implementa un sistema de autenticación basado en tokens. Estos tokens se generan al iniciar sesión o registrarse y se utilizan en las cabeceras de las solicitudes para verificar el acceso a rutas protegidas.

- **Middleware de Autenticación:**  
  Valida la presencia y validez del token en cada solicitud, permitiendo o denegando el acceso a los recursos según corresponda.

## Validación y Manejo de Errores

- **Validación con OpenAPI:**  
  Se utiliza la especificación OpenAPI (definida en `openapi.yaml`) para validar que las peticiones entrantes cumplan con el formato y los tipos esperados, garantizando la integridad de los datos antes de procesarlos.

- **Manejo Centralizado de Errores:**  
  Un middleware de error captura todas las excepciones no controladas y devuelve respuestas estructuradas al cliente, mejorando la consistencia y la trazabilidad de los errores.

## Ventajas de la Arquitectura

- **Modularidad:**  
  La separación en rutas, controladores, servicios y middlewares permite una clara división de responsabilidades y facilita la escalabilidad del proyecto.

- **Reutilización:**  
  Los servicios y middlewares pueden ser reutilizados en múltiples puntos de la aplicación, reduciendo la duplicación de código.

- **Testabilidad:**  
  La arquitectura permite aislar cada capa, lo que facilita la implementación de pruebas unitarias e integrales para asegurar la calidad del software.

- **Escalabilidad:**  
  La estructura modular posibilita la incorporación de nuevas funcionalidades sin afectar negativamente la estabilidad o el rendimiento del sistema.

## Diagrama de Arquitectura

A modo de ejemplo, la arquitectura del proyecto se puede visualizar de la siguiente forma:

```
         [Cliente / Frontend]
                 │
                 ▼
        [API RESTful (Express)]
                 │
    ┌────────────┼─────────────┐
    │            │             │
[Routes]    [Controllers]   [Middlewares]
                 │
                 ▼
             [Services]
                 │
                 ▼
         [Prisma Client]
                 │
                 ▼
         [Base de Datos]
```

Cada solicitud pasa por un flujo bien definido: desde la ruta que la recibe, pasando por los controladores y servicios, hasta llegar a la base de datos. Este flujo garantiza la separación de responsabilidades y la facilidad para mantener y ampliar la aplicación.
