# 3. Estructura del Código

Esta documentación describe en detalle la estructura, funcionamiento y organización del backend del Gestor de Eventos. Se explican los componentes clave del sistema, cómo se integran entre sí y se incluyen comentarios en el código para facilitar su entendimiento y mantenimiento.

---

## Índice

- [Arquitectura del Proyecto](#1-arquitectura-del-proyecto)
- [Estructura del Código](#2-estructura-del-código)
   - [1. Prisma: Esquema de la Base de Datos](#1-prisma-esquema-de-la-base-de-datos)
   - [2. Controladores (Controllers)](#2-controladores-controllers)
       - [auth.controller.ts](#authcontrollerts)
       - [event.controller.ts](#eventcontrollerts)
       - [user.controller.ts](#usercontrollerts)
   - [3. Servicios (Services)](#3-servicios-services)
       - [event.service.ts](#eventservicets)
       - [user.service.ts](#userservicets)
   - [4. Utilidades (Utils)](#4-utilidades-utils)
       - [utils/auth.ts](#utilsauthts)
   - [5. Middlewares](#5-middlewares)
       - [auth.ts](#authts-autenticacion)
       - [errorHandler.ts](#errorhandlerts-manejo-de-errores)
   - [6. Rutas (Routes)](#6-rutas-routes)
       - [event.routes.ts](#eventroutests)
       - [user.routes.ts](#userroutests)
   - [7. Archivo de Configuración de la Aplicación](#7-appts)

---

## Arquitectura del Proyecto

El backend del Gestor de Eventos se ha diseñado siguiendo una arquitectura modular y escalable, separando claramente las responsabilidades de cada componente para facilitar la mantenibilidad y la evolución del sistema. A continuación, se describen las principales capas y componentes:

### Capas y Componentes Principales

- **Rutas (Routes):**  
  Define los endpoints de la API y los asocia a los controladores correspondientes, permitiendo una comunicación RESTful.

- **Controladores (Controllers):**  
  Se encargan de recibir las solicitudes HTTP, delegar la lógica de negocio a los servicios y gestionar las respuestas enviadas al cliente.

- **Servicios (Services):**  
  Contienen la lógica de negocio central y se comunican con la base de datos a través de Prisma, garantizando un manejo correcto y seguro de los datos.

- **Utilidades (Utils):**  
  Incluyen funciones auxiliares para tareas comunes, como la autenticación, manejo y comparación de contraseñas.

- **Middlewares:**  
  Proveen funcionalidades transversales (por ejemplo, autenticación, validación y manejo de errores) que se aplican en todas o en algunas rutas de la aplicación.

### Integración con Prisma

- **Modelado de Datos:**  
  El esquema de la base de datos se define en el archivo `schema.prisma`.

- **Migraciones:**  
  Prisma permite gestionar versiones de la base de datos de forma segura y reproducible.

- **Consultas Tipadas:**  
  Se genera un cliente que facilita la interacción con la base de datos utilizando tipado estático, reduciendo errores en tiempo de compilación.

### Seguridad y Validación

- **JWT (JSON Web Tokens):**  
  Se utiliza para la autenticación y la protección de rutas, asegurando que solo usuarios autenticados puedan acceder a ciertos recursos.

- **Validación OpenAPI:**  
  Asegura que las solicitudes y respuestas cumplan con los esquemas definidos en el archivo `openapi.yaml`, facilitando la integración y documentación de la API.

---

## Estructura del Código

Esta sección documenta cada uno de los componentes del backend del Gestor de Eventos, mostrando ejemplos de código con comentarios que explican su funcionamiento.

---

### 1. Prisma: Esquema de la Base de Datos

```prisma
generator client {
  provider = "prisma-client-js" // Genera un cliente tipado para interactuar con la DB
}

datasource db {
  provider = "sqlite"           // Utiliza SQLite como motor de base de datos
  url      = env("DATABASE_URL") // La URL de conexión se define en una variable de entorno
}

model User {
  id       Int    @id @default(autoincrement())
  name     String
  email    String @unique
  password String
  events   Event[] // Relación 1:N con el modelo Event
}

model Event {
  id          Int      @id @default(autoincrement())
  title       String
  description String
  location    String
  date        DateTime
  userId      Int
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

#### Explicación:
- **Generator Client:**  
  Utiliza `prisma-client-js` para generar un cliente tipado que simplifica la interacción con la base de datos.
- **Datasource:**  
  Configura la conexión a la base de datos SQLite usando la variable de entorno `DATABASE_URL`.
- **Modelos:**
  - **User:**  
    Define un usuario con campos obligatorios (`id`, `name`, `email` único y `password`). Cada usuario puede estar relacionado con múltiples eventos.
  - **Event:**  
    Define un evento con los campos `id`, `title`, `description`, `location`, `date` y `userId`. Cada evento está relacionado con un usuario y, al eliminarse un usuario, se eliminan en cascada sus eventos.

---

### 2. Controladores (Controllers)

#### auth.controller.ts

```ts
import { Request, Response } from 'express';
import { UserService } from '../services/user.service';
import { generateToken } from '../utils/auth';

// Instancia del servicio de usuarios para acceder a su lógica de negocio
const userService = new UserService();

/**
 * Registra un nuevo usuario y genera un token JWT.
 * @param req - Solicitud HTTP con los datos del usuario en el cuerpo.
 * @param res - Respuesta HTTP con el usuario creado y token.
 */
export const register = async (req: Request, res: Response): Promise<void> => {
  try {
    // Crea un nuevo usuario utilizando la lógica definida en el servicio
    const user = await userService.createUser(req.body);
    // Genera un token JWT para el usuario creado
    const token = generateToken(user.id);
    res.status(201).json({ user, token });
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(400).json({ error: errorMessage });
  }
};

/**
 * Realiza el login de un usuario, verificando las credenciales y generando un token JWT.
 * @param req - Solicitud HTTP con email y password en el cuerpo.
 * @param res - Respuesta HTTP con el usuario autenticado y token.
 */
export const login = async (req: Request, res: Response): Promise<void> => {
  try {
    const { email, password } = req.body;
    // Verifica las credenciales del usuario mediante el servicio
    const user = await userService.login(email, password);
    // Genera un token JWT para el usuario autenticado
    const token = generateToken(user.id);
    res.json({ user, token });
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(401).json({ error: errorMessage });
  }
};
```

**Explicación:**
- **register:**  
  Utiliza `UserService.createUser` para crear un usuario, genera un token JWT y responde con un status 201.
- **login:**  
  Verifica las credenciales del usuario y, en caso de éxito, genera un token JWT. Si la autenticación falla, responde con status 401.

---

#### event.controller.ts

```ts
import { Request, Response, RequestHandler } from 'express';
import { EventService } from '../services/event.service';

// Instancia del servicio de eventos para gestionar la lógica de negocio
const eventService = new EventService();

/**
 * Crea un nuevo evento utilizando los datos enviados en la solicitud.
 * @param req - Solicitud HTTP con los datos del evento.
 * @param res - Respuesta HTTP con el evento creado.
 */
export const createEvent = async (req: Request, res: Response): Promise<void> => {
  try {
    const event = await eventService.createEvent(req.body);
    res.status(201).json(event);
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(400).json({ error: errorMessage });
  }
};

/**
 * Recupera y devuelve todos los eventos almacenados en la base de datos.
 * @param req - Solicitud HTTP.
 * @param res - Respuesta HTTP con la lista de eventos.
 */
export const getEvents = async (req: Request, res: Response): Promise<void> => {
  try {
    const events = await eventService.getEvents();
    res.json(events);
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(500).json({ error: errorMessage });
  }
};

/**
 * Obtiene los detalles de un evento específico basado en su ID.
 * @param req - Solicitud HTTP con el parámetro id.
 * @param res - Respuesta HTTP con el evento o error 404 si no se encuentra.
 */
export const getEvent: RequestHandler = async (req, res, next): Promise<void> => {
  try {
    const eventId = parseInt(req.params.id, 10);
    const event = await eventService.getEventById(eventId);
    if (!event) {
      res.status(404).json({ error: 'Evento no encontrado' });
      return;
    }
    res.json(event);
  } catch (error: unknown) {
    next(error);
  }
};

/**
 * Actualiza un evento existente con los nuevos datos proporcionados.
 * @param req - Solicitud HTTP con el id del evento y datos de actualización.
 * @param res - Respuesta HTTP con el evento actualizado.
 */
export const updateEvent = async (req: Request, res: Response): Promise<void> => {
  try {
    const eventId = parseInt(req.params.id, 10);
    const event = await eventService.updateEvent(eventId, req.body);
    res.json(event);
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(400).json({ error: errorMessage });
  }
};

/**
 * Elimina un evento específico identificado por su ID.
 * @param req - Solicitud HTTP con el id del evento.
 * @param res - Respuesta HTTP con status 204 al eliminar exitosamente.
 */
export const deleteEvent = async (req: Request, res: Response): Promise<void> => {
  try {
    const eventId = parseInt(req.params.id, 10);
    await eventService.deleteEvent(eventId);
    res.status(204).send();
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(500).json({ error: errorMessage });
  }
};
```

**Explicación:**
- **createEvent:**  
  Crea un evento nuevo con los datos proporcionados.
- **getEvents:**  
  Devuelve la lista de todos los eventos.
- **getEvent:**  
  Busca y retorna un evento específico o responde con error 404 si no existe.
- **updateEvent:**  
  Actualiza la información de un evento existente.
- **deleteEvent:**  
  Elimina el evento especificado y responde con status 204.

---

#### user.controller.ts

```ts
import { Request, Response, RequestHandler } from 'express';
import { UserService } from '../services/user.service';

// Instancia del servicio de usuarios para gestionar la lógica de negocio
const userService = new UserService();

/**
 * Recupera y devuelve la lista completa de usuarios.
 * @param req - Solicitud HTTP.
 * @param res - Respuesta HTTP con la lista de usuarios.
 */
export const getUsers = async (req: Request, res: Response): Promise<void> => {
  try {
    const users = await userService.getUsers();
    res.json(users);
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(500).json({ error: errorMessage });
  }
};

/**
 * Obtiene los detalles de un usuario específico basado en su ID.
 * @param req - Solicitud HTTP con el parámetro id.
 * @param res - Respuesta HTTP con el usuario o error 404 si no se encuentra.
 */
export const getUser: RequestHandler = async (req, res, next): Promise<void> => {
  try {
    const userId = parseInt(req.params.id, 10);
    const user = await userService.getUserById(userId);
    if (!user) {
      res.status(404).json({ error: 'El usuario no existe' });
      return;
    }
    res.json(user);
  } catch (error: unknown) {
    next(error);
  }
};

/**
 * Actualiza la información de un usuario.
 * @param req - Solicitud HTTP con el id del usuario y datos de actualización.
 * @param res - Respuesta HTTP con el usuario actualizado.
 */
export const updateUser = async (req: Request, res: Response): Promise<void> => {
  try {
    const userId = parseInt(req.params.id, 10);
    const user = await userService.updateUser(userId, req.body);
    res.json(user);
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(400).json({ error: errorMessage });
  }
};

/**
 * Elimina un usuario específico identificado por su ID.
 * @param req - Solicitud HTTP con el id del usuario.
 * @param res - Respuesta HTTP con status 204 al eliminar exitosamente.
 */
export const deleteUser = async (req: Request, res: Response): Promise<void> => {
  try {
    const userId = parseInt(req.params.id, 10);
    await userService.deleteUser(userId);
    res.status(204).send();
  } catch (error: unknown) {
    const errorMessage = error instanceof Error ? error.message : 'Error desconocido';
    res.status(500).json({ error: errorMessage });
  }
};
```

**Explicación:**
- **getUsers:**  
  Recupera y retorna todos los usuarios registrados.
- **getUser:**  
  Retorna la información de un usuario específico o un error 404 si no existe.
- **updateUser:**  
  Actualiza los datos del usuario, verificando la unicidad del email en caso de modificación.
- **deleteUser:**  
  Elimina el usuario indicado y responde con status 204.

---

### 3. Servicios (Services)

#### event.service.ts

```ts
import { PrismaClient, Event } from '@prisma/client';

/**
 * Clase encargada de gestionar la lógica de negocio relacionada con eventos.
 */
export class EventService {
  private prisma = new PrismaClient();

  /**
   * Crea un nuevo evento.
   * @param eventData - Datos del evento (exceptuando el ID, que se genera automáticamente).
   * @returns El evento creado.
   */
  async createEvent(eventData: Omit<Event, 'id'>): Promise<Event> {
    // Validar que los campos obligatorios estén presentes
    if (!eventData.title || !eventData.date || !eventData.userId) {
      throw new Error('Faltan campos requeridos: title, date o userId');
    }

    // Creación del evento en la base de datos
    return this.prisma.event.create({
      data: eventData,
    });
  }

  /**
   * Recupera la lista completa de eventos.
   * @returns Un arreglo de eventos.
   */
  async getEvents(): Promise<Event[]> {
    return this.prisma.event.findMany();
  }

  /**
   * Busca un evento específico por su ID.
   * @param id - ID del evento.
   * @returns El evento encontrado o null si no existe.
   */
  async getEventById(id: number): Promise<Event | null> {
    return this.prisma.event.findUnique({
      where: { id },
    });
  }

  /**
   * Actualiza los datos de un evento existente.
   * @param id - ID del evento a actualizar.
   * @param eventData - Datos parciales para la actualización.
   * @returns El evento actualizado.
   */
  async updateEvent(id: number, eventData: Partial<Event>): Promise<Event> {
    return this.prisma.event.update({
      where: { id },
      data: eventData,
    });
  }

  /**
   * Elimina un evento a partir de su ID.
   * @param id - ID del evento a eliminar.
   */
  async deleteEvent(id: number): Promise<void> {
    await this.prisma.event.delete({
      where: { id },
    });
  }
}
```

**Explicación:**
- **createEvent:**  
  Valida la existencia de los campos requeridos y crea el evento en la base de datos.
- **getEvents:**  
  Recupera todos los eventos registrados.
- **getEventById:**  
  Busca y retorna un evento específico o null si no se encuentra.
- **updateEvent:**  
  Actualiza un evento con los datos proporcionados.
- **deleteEvent:**  
  Elimina el evento identificado por su ID.

---

#### user.service.ts

```ts
import { PrismaClient, User } from '@prisma/client';
import { hashPassword, comparePassword } from '../utils/auth';

/**
 * Clase encargada de gestionar la lógica de negocio relacionada con usuarios.
 */
export class UserService {
  private prisma = new PrismaClient();

  /**
   * Crea un nuevo usuario.
   * @param userData - Datos del usuario (exceptuando el ID, que se genera automáticamente).
   * @returns El usuario creado.
   */
  async createUser(userData: Omit<User, 'id'>): Promise<User> {
    // Validar que se reciban todos los campos requeridos
    if (!userData.name || !userData.email || !userData.password) {
      throw new Error('Se requieren todos los campos: name, email y password');
    }

    // Verificar si ya existe un usuario con el mismo email
    const existingUser = await this.prisma.user.findUnique({
      where: { email: userData.email },
    });

    if (existingUser) {
      throw new Error('El email ya existe');
    }

    // Hashear la contraseña antes de almacenarla
    const hashedPassword = await hashPassword(userData.password);

    return this.prisma.user.create({
      data: {
        ...userData,
        password: hashedPassword,
      },
    });
  }

  /**
   * Autentica a un usuario comparando las credenciales proporcionadas.
   * @param email - Email del usuario.
   * @param password - Contraseña en texto plano.
   * @returns El usuario autenticado.
   */
  async login(email: string, password: string): Promise<User> {
    const user = await this.prisma.user.findUnique({
      where: { email },
    });

    if (!user) {
      throw new Error('El usuario no existe');
    }

    // Comparar la contraseña ingresada con la almacenada (hasheada)
    const isValidPassword = await comparePassword(password, user.password);
    if (!isValidPassword) {
      throw new Error('Credenciales incorrectas');
    }

    return user;
  }

  /**
   * Recupera la lista de todos los usuarios.
   * @returns Un arreglo de usuarios.
   */
  async getUsers(): Promise<User[]> {
    return this.prisma.user.findMany();
  }

  /**
   * Busca un usuario específico por su ID.
   * @param id - ID del usuario.
   * @returns El usuario encontrado o null si no existe.
   */
  async getUserById(id: number): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { id },
    });
  }

  /**
   * Actualiza la información de un usuario.
   * @param id - ID del usuario a actualizar.
   * @param userData - Datos parciales para la actualización.
   * @returns El usuario actualizado.
   */
  async updateUser(id: number, userData: Partial<User>): Promise<User> {
    // Si se actualiza el email, verificar que no esté en uso por otro usuario
    if (userData.email) {
      const existingUser = await this.prisma.user.findUnique({
        where: { email: userData.email },
      });

      if (existingUser && existingUser.id !== id) {
        throw new Error('El email ya existe');
      }
    }

    return this.prisma.user.update({
      where: { id },
      data: userData,
    });
  }

  /**
   * Elimina un usuario a partir de su ID.
   * @param id - ID del usuario a eliminar.
   */
  async deleteUser(id: number): Promise<void> {
    await this.prisma.user.delete({
      where: { id },
    });
  }
}
```

**Explicación:**
- **createUser:**  
  Verifica que se proporcionen todos los datos requeridos, comprueba la unicidad del email, hashea la contraseña y crea el usuario.
- **login:**  
  Verifica que el usuario exista y que la contraseña proporcionada coincida con la almacenada.
- **getUsers / getUserById:**  
  Recupera la lista completa de usuarios o la información de un usuario en específico.
- **updateUser:**  
  Actualiza los datos del usuario, asegurando que el email no se duplique.
- **deleteUser:**  
  Elimina el usuario indicado por su ID.

---

### 4. Utilidades (Utils)

#### auth.ts

```ts
import jwt from 'jsonwebtoken';
import bcrypt from 'bcryptjs';

// Clave secreta para firmar el JWT (se recomienda configurarla mediante variables de entorno)
const SECRET_KEY = process.env.JWT_SECRET || 'your-secret-key';
// Tiempo de expiración del token
const EXPIRES_IN = '1h';

/**
 * Hashea una contraseña utilizando bcrypt.
 * @param password - Contraseña en texto plano.
 * @returns La contraseña hasheada.
 */
export const hashPassword = async (password: string): Promise<string> => {
  const salt = await bcrypt.genSalt(10);
  return bcrypt.hash(password, salt);
};

/**
 * Compara una contraseña en texto plano con su versión hasheada.
 * @param password - Contraseña en texto plano.
 * @param hashedPassword - Contraseña previamente hasheada.
 * @returns True si coinciden, false en caso contrario.
 */
export const comparePassword = (password: string, hashedPassword: string): Promise<boolean> => {
  return bcrypt.compare(password, hashedPassword);
};

interface DecodedToken {
  id: number;
}

/**
 * Genera un token JWT para un usuario.
 * @param userId - ID del usuario.
 * @returns El token JWT generado.
 */
export const generateToken = (userId: number): string => {
  return jwt.sign({ id: userId }, SECRET_KEY, { expiresIn: EXPIRES_IN });
};

/**
 * Verifica y decodifica un token JWT.
 * @param token - Token JWT a verificar.
 * @returns La información decodificada contenida en el token.
 */
export const verifyToken = (token: string): DecodedToken => {
  return jwt.verify(token, SECRET_KEY) as DecodedToken;
};
```

**Explicación:**
- **hashPassword:**  
  Genera un salt y utiliza bcrypt para hashear la contraseña.
- **comparePassword:**  
  Compara la contraseña en texto plano con la versión hasheada almacenada.
- **generateToken:**  
  Crea un token JWT que incluye el ID del usuario, firmado con la clave secreta.
- **verifyToken:**  
  Verifica y decodifica el token, retornando la información contenida en él.

---

### 5. Middlewares

#### auth.ts (Autenticación)

```ts
import { Request, Response, NextFunction } from 'express';
import { verifyToken } from '../utils/auth';

/**
 * Middleware para autenticar solicitudes mediante JWT.
 * Extrae el token del header 'Authorization', lo verifica y añade la información del usuario a la solicitud.
 */
export const authenticate = (
  req: Request,
  res: Response,
  next: NextFunction
): void => {
  // Obtiene el header de autenticación (ejemplo: "Bearer <token>")
  const authHeader = req.header('Authorization') || '';
  // Extrae el token eliminando el prefijo "Bearer "
  const token = authHeader.startsWith('Bearer ') ? authHeader.substring(7) : '';

  if (!token) {
    res.status(401).json({ error: 'Access denied. No token provided.' });
    return;
  }

  try {
    // Verifica y decodifica el token
    const decoded = verifyToken(token);
    // Se agrega la información decodificada al objeto de la solicitud (req.user)
    (req as any).user = decoded;
    next();
  } catch (error: unknown) {
    res.status(400).json({ error: 'Invalid token.' });
  }
};
```

**Explicación:**
- Extrae el token JWT de la cabecera `Authorization`.
- Verifica que el token sea válido y, en caso afirmativo, añade la información decodificada a `req.user`.
- Responde con un error si el token no se proporciona o es inválido.

---

#### errorHandler.ts (Manejo de Errores)

```ts
import { Request, Response, NextFunction, ErrorRequestHandler } from 'express';

/**
 * Middleware centralizado para el manejo de errores.
 * Captura errores no gestionados, los registra y envía una respuesta formateada al cliente.
 */
export const errorHandler: ErrorRequestHandler = (
  err: Error & { status?: number },
  req: Request,
  res: Response,
  next: NextFunction
): void => {
  // Registro del error en consola para facilitar el debugging
  console.error(err.stack);

  // Define el código de estado, usando 500 como predeterminado en caso de error interno
  const statusCode = err.status || 500;
  res.status(statusCode).json({
    error: statusCode === 500 ? 'Internal Server Error' : err.name,
    message: err.message,
  });
};
```

**Explicación:**
- Centraliza el manejo de errores en un solo middleware.
- Registra el error y envía una respuesta JSON con el código y el mensaje del error.

---

### 6. Rutas (Routes)

#### event.routes.ts

```ts
import { Router } from 'express';
import { createEvent, getEvents, getEvent, updateEvent, deleteEvent } from '../controllers/event.controller';

const router = Router();

// Rutas para la gestión de eventos
router.post('/events', createEvent);
router.get('/events', getEvents);
router.get('/events/:id', getEvent);
router.put('/events/:id', updateEvent);
router.delete('/events/:id', deleteEvent);

export default router;
```

**Explicación:**
- Define los endpoints necesarios para crear, listar, consultar, actualizar y eliminar eventos.

---

#### user.routes.ts

```ts
import { Router } from 'express';
import { register, login } from '../controllers/auth.controller';
import { deleteUser, getUser, getUsers, updateUser } from '../controllers/user.controller';

const router = Router();

// Rutas para la autenticación (registro y login)
router.post('/register', register);
router.post('/login', login);

// Rutas para la gestión de usuarios
router.get('/users', getUsers);
router.get('/users/:id', getUser);
router.put('/users/:id', updateUser);
router.delete('/users/:id', deleteUser);

export default router;
```

**Explicación:**
- Define los endpoints para registrar, autenticar y gestionar usuarios (consulta, actualización y eliminación).

---

### 7. Archivo de Configuración de la Aplicación (app.ts)

```ts
import express from 'express';
import cors from 'cors';
import eventRoutes from './routes/event.routes';
import { Request, Response, NextFunction } from 'express';
import { PrismaClient } from '@prisma/client';
import { errorHandler } from './middleware/errorHandler';
import userRoutes from './routes/user.routes';
import { middleware as openApiValidator } from 'express-openapi-validator';
import path from 'path';

// Instancia de Prisma para la conexión a la base de datos
const prisma = new PrismaClient();
export const app = express();

// Configuración de middlewares globales
app.use(cors());
app.use(express.json());

// Configuración del validador OpenAPI para asegurar el cumplimiento del esquema definido
app.use(
  openApiValidator({
    apiSpec: path.join(__dirname, 'openapi.yaml'),
    validateRequests: true,
    validateResponses: false,
    validateApiSpec: true
  })
);

// Middleware para capturar y formatear errores de validación de OpenAPI
app.use((err: any, req: Request, res: Response, next: NextFunction) => {
  res.status(err.status || 500).json({
    error: {
      message: err.message,
      errors: err.errors
    }
  });
});

// Middleware global para el manejo de errores no gestionados
app.use(errorHandler);

// Registro de rutas para eventos y usuarios
app.use('/', eventRoutes);
app.use('/', userRoutes);

const PORT = process.env.PORT || 3000;

// Inicialización del servidor en el puerto definido
const server = app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

// Manejo del cierre del servidor y desconexión de Prisma al recibir la señal SIGTERM
process.on('SIGTERM', () => {
  server.close(async () => {
    await prisma.$disconnect();
    console.log('Server closed');
  });
});
```

**Explicación:**
- **Configuración de Express:**  
  Se inicializa la aplicación, se habilita CORS y se configura el parser de JSON.
- **OpenAPI Validator:**  
  Se utiliza para validar que las solicitudes cumplan el esquema definido en `openapi.yaml`.
- **Manejo de Errores:**  
  Se agregan middlewares para capturar errores de validación y errores globales mediante `errorHandler`.
- **Rutas:**  
  Se definen y registran las rutas para eventos y usuarios.
- **Inicialización del Servidor:**  
  Se inicia el servidor en el puerto especificado y se asegura la desconexión de Prisma al recibir la señal de terminación.