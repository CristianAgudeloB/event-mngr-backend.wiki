# 1. Introducción y Visión General

El **Gestor de Eventos (Backend)** es el núcleo de la aplicación, encargado de procesar la lógica de negocio y gestionar los datos relacionados con la creación, actualización y consulta de eventos. Proporciona una **API RESTful** que se integra con un cliente (frontend) para ofrecer a los usuarios una experiencia fluida al manejar sus eventos.

## ¿Qué es el Gestor de Eventos?

Se trata de un proyecto que facilita la organización y visualización de eventos. El backend está construido con **Node.js**, **Express** y **TypeScript**, y hace uso de **Prisma** como ORM para interactuar con la base de datos de manera sencilla y confiable.  

### Objetivos Principales

- **Proveer una API Sencilla y Segura**  
  Autenticación basada en JWT para proteger las rutas sensibles y asegurar el acceso adecuado a los recursos.
- **Gestionar Eventos**  
  Crear, listar, actualizar y eliminar eventos de forma centralizada, asegurando la consistencia de los datos.
- **Administrar Usuarios**  
  Registro, inicio de sesión y manejo de perfiles de usuario para asociar eventos a cuentas específicas.
- **Escalabilidad**  
  Una arquitectura que permita añadir nuevas funcionalidades sin comprometer la estabilidad del proyecto.

### Características Clave

1. **API RESTful**  
   Estructurada y lista para ser consumida por cualquier cliente (por ejemplo, la aplicación frontend del mismo proyecto).
2. **Uso de Prisma**  
   Simplifica la interacción con la base de datos, generando automáticamente el modelo y ofreciendo migraciones seguras.
3. **Autenticación JWT**  
   Garantiza la seguridad de la aplicación, protegiendo endpoints críticos.
4. **Manejo de Errores Centralizado**  
   A través de middlewares de Express, se capturan y gestionan errores de forma uniforme.
5. **Validación de Entradas**  
   Emplea la especificación **OpenAPI** para validar las solicitudes antes de que lleguen a la lógica de negocio.

### Tecnologías Principales

- **Node.js / Express**: Framework para construir la API y manejar rutas y middlewares.
- **TypeScript**: Aporta tipado estático y mayor robustez en tiempo de desarrollo.
- **Prisma**: ORM que facilita la comunicación con la base de datos y la gestión de migraciones.
- **JWT (JSON Web Tokens)**: Sistema de autenticación que permite la verificación de usuarios y protección de rutas.
- **OpenAPI**: Permite describir la API y validar los endpoints automáticamente.

### Estructura de la Wiki

1. **Introducción y Visión General** (este apartado)  
2. **Arquitectura del Proyecto**  
3. **Estructura del Código**  
4. **Uso de la API**  
5. **Base de Datos**  
6. **Pruebas y Cobertura**  

En los siguientes apartados, profundizaremos en la arquitectura utilizada, la organización del código, los endpoints disponibles y la configuración de la base de datos, así como las pruebas para garantizar la calidad del software.

---

Regresa al [índice principal](../../wiki) para navegar por los demás capítulos de la documentación.

