<div align="center">

![](https://capsule-render.vercel.app/api?section=header&type=waving&color=0:0A66C2,100:512BD4&height=140)

# Jordy Loor

![Ingeniero en Software](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=900&color=3B8EEA&center=true&vCenter=true&width=650&height=45&lines=Ingeniero+en+Software;.NET+%7C+NestJS+%7C+Vue+%7C+Laravel;Sistemas+distribuidos+y+microservicios)

Manta, Ecuador

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jordyloorv/)
[![Correo](https://img.shields.io/badge/Correo-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:loorjordy62@gmail.com)

</div>

## Perfil

Estudiante de Ingeniería en Software en la Universidad Laica Eloy Alfaro de Manabí, próximo a graduarme. Desarrollo aplicaciones web completas, desde el modelo de datos y la API hasta la interfaz, y sistemas distribuidos con comunicación asíncrona entre servicios.

## Tecnologías

<div align="center">

![C#, .NET, TypeScript, NestJS, Node.js, Vue, PHP, Laravel, Tailwind CSS, PostgreSQL, Docker y Git](https://skillicons.dev/icons?i=cs,dotnet,ts,nestjs,nodejs,vue,php,laravel,tailwind,postgres,docker,git&perline=12)

</div>

## Proyectos destacados

### CamelloApp

![NestJS, Vue, TypeScript, PostgreSQL y Docker](https://skillicons.dev/icons?i=nestjs,vue,ts,postgres,docker)

Plataforma web instalable (PWA) para contratar servicios técnicos en Manta. El cliente publica una solicitud, compara propuestas y elige al técnico.

- Control de acceso para clientes, técnicos y administradores.
- Notificaciones en tiempo real y push.
- Cierre del servicio mediante un código temporal de confirmación.
- Reportes administrativos con filtros y exportación a PDF.

```mermaid
flowchart LR
    A[Solicitud] --> B[Postulaciones]
    B --> C[Selección del técnico]
    C --> D[Registro de llegada]
    D --> E[Confirmación con código]
    E --> F[Calificación]
```

**[Ver repositorio →](https://github.com/JordyLoor31/pwa-servicios-manta)**

---

### SISPAA

![Laravel, PHP, Vue, TypeScript, Tailwind CSS y PostgreSQL](https://skillicons.dev/icons?i=laravel,php,vue,ts,tailwind,postgres)

Sistema de planificación académica y administrativa para una unidad universitaria. Proyecto en equipo.

- Gestión de matrículas, sílabos, titulación, laboratorios y vinculación.
- Roles y permisos para secretaría, coordinación, docentes y estudiantes.
- Generación de reportes y documentos en PDF y Excel.

```mermaid
flowchart LR
    A[Inicio de sesión] --> B{Rol}
    B --> C[Secretaría] --> C1[Matrículas y revisión de sílabos]
    B --> D[Coordinación] --> D1[Titulación y vinculación]
    B --> E[Docente] --> E1[Sílabos, informes y laboratorio]
    B --> F[Estudiante] --> F1[Faltas, justificaciones y documentos]
```

**[Ver repositorio →](https://github.com/JordyLoor31/sispaa)**

---

### Control de Tránsito

![C#, .NET y PostgreSQL](https://skillicons.dev/icons?i=cs,dotnet,postgres)

Sistema distribuido que registra infracciones y genera multas automáticamente, con Azure Service Bus (emulador) y .NET Aspire. Proyecto en equipo.

- Procesamiento asíncrono basado en eventos.
- Almacenamiento y reintento automático cuando la mensajería no está disponible.
- Gestión de mensajes inválidos mediante Dead Letter Queue.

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

**[Ver repositorio →](https://github.com/JordyLoor31/ControlTransito)**

---

### Microservicios de Órdenes y Facturación

![C#, .NET y PostgreSQL](https://skillicons.dev/icons?i=cs,dotnet,postgres)

Dos servicios independientes, cada uno con su base de datos, que se coordinan mediante colas de Azure Service Bus (emulador). Construidos con FastEndpoints y .NET Aspire.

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

**[Ver repositorio →](https://github.com/JordyLoor31/MicroserviciosJordyLoor)**

<div align="center">

![](https://capsule-render.vercel.app/api?section=footer&type=waving&color=0:0A66C2,100:512BD4&height=100)

</div>
