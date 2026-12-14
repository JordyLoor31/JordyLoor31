<div align="center">

# Jordy Loor

**Desarrollador Full Stack | .NET · NestJS · Vue · Laravel**

Manta, Ecuador

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/jordyloorv/)
[![Correo](https://img.shields.io/badge/Correo-444444?style=flat-square&logo=gmail&logoColor=white)](mailto:loorjordy62@gmail.com)

</div>

## Perfil

Estudiante de Ingeniería en Software en la Universidad Laica Eloy Alfaro de Manabí, próximo a graduarme. Desarrollo aplicaciones web completas, desde el modelo de datos y la API hasta la interfaz, y sistemas distribuidos con comunicación asíncrona entre servicios.

## Tecnologías

| Área | Herramientas |
|---|---|
| **Backend** | C#, .NET, ASP.NET Core, NestJS, Laravel |
| **Frontend** | Vue 3, TypeScript, Tailwind CSS, Inertia.js |
| **Datos** | PostgreSQL, Entity Framework Core, TypeORM |
| **Mensajería y tiempo real** | Azure Service Bus (emulador), Socket.IO |
| **Entorno** | Docker, .NET Aspire, Git |

## Proyectos destacados

### CamelloApp

Plataforma web instalable (PWA) para contratar servicios técnicos en Manta. El cliente publica una solicitud, compara propuestas y elige al técnico.

- Control de acceso para clientes, técnicos y administradores.
- Notificaciones en tiempo real y push.
- Cierre del servicio mediante un código temporal de confirmación.
- Reportes administrativos con filtros y exportación a PDF.

**Tecnologías:** NestJS, Vue 3, TypeScript, PostgreSQL, Socket.IO, Docker

```mermaid
flowchart LR
    A[Solicitud] --> B[Postulaciones]
    B --> C[Selección del técnico]
    C --> D[Registro de llegada]
    D --> E[Confirmación con código]
    E --> F[Calificación]
```

[Ver repositorio](https://github.com/JordyLoor31/pwa-servicios-manta)

---

### SISPAA

Sistema de planificación académica y administrativa para una unidad universitaria. Proyecto en equipo.

- Gestión de matrículas, sílabos, titulación, laboratorios y vinculación.
- Roles y permisos para secretaría, coordinación, docentes y estudiantes.
- Generación de reportes y documentos en PDF y Excel.

**Tecnologías:** Laravel 12, Vue 3, TypeScript, Inertia.js, Tailwind CSS, PostgreSQL

```mermaid
flowchart LR
    A[Inicio de sesión] --> B{Rol}
    B --> C[Secretaría] --> C1[Matrículas y revisión de sílabos]
    B --> D[Coordinación] --> D1[Titulación y vinculación]
    B --> E[Docente] --> E1[Sílabos, informes y laboratorio]
    B --> F[Estudiante] --> F1[Faltas, justificaciones y documentos]
```

[Ver repositorio](https://github.com/JordyLoor31/sispaa)

---

### Control de Tránsito

Sistema distribuido que registra infracciones y genera multas automáticamente. Proyecto en equipo.

- Procesamiento asíncrono basado en eventos.
- Almacenamiento y reintento automático cuando la mensajería no está disponible.
- Gestión de mensajes inválidos mediante Dead Letter Queue.

**Tecnologías:** .NET 10, ASP.NET Core, Entity Framework Core, Azure Service Bus (emulador), .NET Aspire, PostgreSQL

```mermaid
flowchart LR
    A[Cámara] --> B[API de Ingesta]
    B --> C{Mensajería disponible}
    C -- Sí --> D[Cola de infracciones]
    C -- No --> E[Mensajes pendientes]
    E -- Reintento --> D
    D --> F{Mensaje válido}
    F -- Sí --> G[Multa registrada]
    F -- No --> H[Dead Letter Queue]
```

[Ver repositorio](https://github.com/JordyLoor31/ControlTransito)

---

### Microservicios de Órdenes y Facturación

Dos servicios independientes, cada uno con su base de datos, que se coordinan mediante colas de mensajes.

**Tecnologías:** .NET 10, FastEndpoints, Entity Framework Core, Azure Service Bus (emulador), .NET Aspire, PostgreSQL

```mermaid
sequenceDiagram
    actor Cliente
    participant O as API Órdenes
    participant F as API Facturación
    Cliente->>O: Crear producto
    O->>O: Guardar como Pendiente
    O-->>F: Producto creado
    F->>F: Procesar y guardar
    F-->>O: Producto procesado
    O->>O: Actualizar a Procesado
```

[Ver repositorio](https://github.com/JordyLoor31/MicroserviciosJordyLoor)

## Contacto

- **LinkedIn:** [linkedin.com/in/jordyloorv](https://www.linkedin.com/in/jordyloorv/)
- **Correo:** [loorjordy62@gmail.com](mailto:loorjordy62@gmail.com)
