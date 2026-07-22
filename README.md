# CRM Recepción de Leads - Monorepo Arquitectura Hexagonal

Este repositorio contiene la arquitectura base para un sistema **CRM de Recepción y Gestión de Leads**, dividido en dos aplicaciones principales dentro de una estructura **Monorepo**:

1. **`backend/`**: Servidor Node.js desarrollado con **NestJS**.
2. **`frontend/`**: Aplicación web desarrollada con **Angular**.

---

## Arquitectura Hexagonal (Puertos y Adaptadores)

El proyecto sigue de forma estricta los principios de la **Arquitectura Hexagonal**, organizando el software en capas concéntricas con aislamiento de la lógica de negocio central:

```
                      +----------------------------------+
                      |     Infraestructura (Driving)    |
                      |  REST API, Webhooks, Vistas UI   |
                      +----------------+-----------------+
                                       |
                                       v  (Usa Puertos In)
                      +----------------+-----------------+
                      |        Capa de Aplicación        |
                      |  Casos de Uso, DTOs, Puertos In  |
                      +----------------+-----------------+
                                       |
                                       v
                      +----------------+-----------------+
                      |        Capa de Dominio           |
                      |  Entidades, Value Objects,       |
                      |  Servicios de Dominio            |
                      +----------------+-----------------+
                                       ^
                                       | (Implementa Puertos Out)
                      +----------------+-----------------+
                      |    Infraestructura (Driven)      |
                      | PostgreSQL/ORM, Email/WhatsApp |
                      +----------------------------------+
```

### Principios Fundamentales:
1. **Aislamiento del Dominio**: La capa de dominio (`domain`) es totalmente agnóstica de frameworks, bases de datos o librerías externas.
2. **Inversión de Dependencias (DIP)**: Las capas internas (Dominio y Aplicación) definen **Puertos (Interfaces)**. La capa externa (Infraestructura) proporciona **Adaptadores** que implementan dichos puertos.
3. **Casos de Uso Claros**: Cada interacción de negocio (e.g. `ReceiveLeadUseCase`, `AssignLeadUseCase`) se encapsula en una clase de caso de uso orientada al principio de responsabilidad única.

---

##  Principios SOLID Aplicados

- **Single Responsibility Principle (SRP)**:
  - Cada caso de uso realiza únicamente una acción de negocio.
  - Los adaptadores solo se encargan del canal técnico correspondiente (HTTP, BD, Email).
- **Open/Closed Principle (OCP)**:
  - Es posible agregar un nuevo canal de recepción de leads (e.g., Meta Ads Webhook, Landing Page Form) creando un nuevo **Driving Adapter** sin modificar el dominio ni los casos de uso.
- **Liskov Substitution Principle (LSP)**:
  - Cualquier repositorio de persistencia (e.g., `TypeOrmLeadRepository`, `MongoLeadRepository`) puede sustituir a otro siempre que respete el puerto `LeadRepositoryPort`.
- **Interface Segregation Principle (ISP)**:
  - Los puertos e interfaces son pequeños y orientados a necesidades específicas (e.g., `NotificationServicePort`, `LeadRepositoryPort`).
- **Dependency Inversion Principle (DIP)**:
  - La aplicación y el dominio dependen exclusivamente de abstracciones (interfaces de puertos), nunca de implementaciones concretas de infraestructura.

---

##  Estructura del Monorepo

```
/
├── README.md               <-- Explicación global de arquitectura
├── .gitignore
├── backend/                <-- API REST NestJS (Hexagonal Backend)
│   ├── README.md           <-- Documentación detallada del backend
│   └── src/
│       ├── core/           <-- Elementos comunes del dominio (Events, Kernel)
│       └── modules/        <-- Módulos del dominio CRM
│           ├── leads/      <-- Recepción, Asignación y Pipeline de Leads
│           ├── agents/     <-- Gestión de Agentes CRM
│           └── interactions/<-- Historial de interacciones con leads
└── frontend/               <-- App Angular (Hexagonal Frontend)
    ├── README.md           <-- Documentación detallada del frontend
    └── src/app/
        ├── core/           <-- Interceptores, Guards, Servicios Globales
        ├── shared/         <-- UI Kit reusable, Pipes, Directivas
        └── features/
            └── leads/      <-- Módulo Hexagonal de Leads en Angular
```

Para más información sobre la arquitectura específica de cada aplicación, consulte:
- [Documentación del Backend (NestJS)](file:///backend/README.md)
- [Documentación del Frontend (Angular)](file:///frontend/README.md)
