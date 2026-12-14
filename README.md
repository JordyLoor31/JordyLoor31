# Hola, soy Jordy Loor 👋

Estudiante de Ingeniería en Software en la **Universidad Laica Eloy Alfaro de Manabí**, próximo a graduarme.
📍 Manta, Ecuador

Desarrollo aplicaciones web full stack y sistemas distribuidos basados en eventos.

## 🛠️ Tecnologías

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## 🚀 Proyectos

### [CamelloApp: PWA de servicios en Manta](https://github.com/JordyLoor31/pwa-servicios-manta)

Plataforma para contratar servicios técnicos locales: el cliente publica lo que necesita, compara propuestas y elige al técnico.

**Stack:** NestJS · Vue 3 · TypeScript · PostgreSQL · Socket.IO · Docker

```mermaid
flowchart LR
    A[Cliente publica solicitud] --> B[Técnicos se postulan]
    B --> C[Cliente acepta una propuesta]
    C --> D[Técnico registra su llegada]
    D --> E[Cliente recibe un código]
    E --> F[Técnico confirma con el código]
    F --> G[Cliente califica el servicio]
```

<details>
<summary><b>Ver funcionalidades</b></summary>

- Roles de cliente, técnico y administrador
- Notificaciones en tiempo real y push
- Cierre del servicio con un código de 4 dígitos que vence en 10 minutos
- Reportes de inasistencia revisados por un administrador
- Reportes administrativos con filtros y exportación a PDF

</details>

### [SISPAA: planificación académica y administrativa](https://github.com/JordyLoor31/sispaa)

Sistema web para gestionar matrículas, sílabos, titulación, laboratorios y reportes de una unidad académica. Proyecto en equipo.

**Stack:** Laravel 12 · Vue 3 · TypeScript · Inertia.js · Tailwind CSS · PostgreSQL

```mermaid
flowchart LR
    L[Inicio de sesión] --> R{Rol}
    R --> S[Secretaría] --> S1[Matrículas y revisión de sílabos]
    R --> C[Coordinador] --> C1[Titulación y vinculación]
    R --> D[Docente] --> D1[Sílabos, informes y laboratorio]
    R --> E[Estudiante] --> E1[Faltas, justificaciones y documentos]
```

### [Control de Tránsito](https://github.com/JordyLoor31/ControlTransito)

Sistema distribuido que recibe infracciones y genera las multas automáticamente, sin perder datos si falla la mensajería. Proyecto en equipo.

**Stack:** .NET 10 · ASP.NET Core · EF Core · Azure Service Bus (emulador) · .NET Aspire · PostgreSQL

```mermaid
flowchart LR
    A[Cámara] --> B[API de Ingesta]
    B --> C{Service Bus disponible?}
    C -- Sí --> D[Cola de infracciones]
    C -- No --> E[Mensajes pendientes]
    E -- Reintento --> D
    D --> F{Mensaje válido?}
    F -- Sí --> G[API de Multas]
    F -- No --> H[Dead Letter Queue]
    P[Portal ciudadano] -- Consulta por placa --> G
```

### [Microservicios de Órdenes y Facturación](https://github.com/JordyLoor31/MicroserviciosJordyLoor)

Dos servicios con bases de datos independientes que se comunican de forma asíncrona mediante colas.

**Stack:** .NET 10 · FastEndpoints · EF Core · Azure Service Bus (emulador) · .NET Aspire · PostgreSQL

```mermaid
sequenceDiagram
    actor Cliente
    participant O as API Órdenes
    participant F as API Facturación
    Cliente->>O: Crear producto
    O->>O: Guardar como Pendiente
    O-->>F: Cola productos-ordenes
    F->>F: Procesar y guardar
    F-->>O: Cola productos-procesados
    O->>O: Actualizar a Procesado
```

## 📫 Contacto

[GitHub](https://github.com/JordyLoor31)
