# Backend CRM - Arquitectura Hexagonal Pura (3 Capas) en NestJS

Este proyecto representa la arquitectura del backend para el sistema de **Recepción y Gestión de Leads CRM**, construido sobre **Node.js** con **NestJS** y estructurado de forma estricta en las **3 capas concéntricas puras** de la **Arquitectura Hexagonal (Puertos y Adaptadores)**:

---

## 🏛️ Las 3 Capas de la Arquitectura Hexagonal en NestJS

```
src/
├── domain/                      <-- CAPA 1: DOMINIO (Reglas de negocio puras)
│   ├── leads/                   <-- Entidades (Lead), Value Objects (LeadStatus) y Puertos (LeadRepositoryPort)
│   ├── agents/                  <-- Entidades y Puertos del módulo de Agentes
│   └── interactions/            <-- Entidades y Puertos de Interacciones
│
├── application/                 <-- CAPA 2: APLICACIÓN (Casos de uso y Orquestación)
│   ├── leads/                   <-- Casos de Uso (ReceiveLead, AssignLead), DTOs y Puertos Out (NotificationPort)
│   ├── agents/                  <-- Casos de Uso de Agentes
│   └── interactions/            <-- Casos de Uso de Interacciones
│
└── infrastructure/              <-- CAPA 3: INFRAESTRUCTURA (Todo el soporte técnico y Framework)
    ├── controllers/             <-- Driving Adapters: Controladores HTTP REST NestJS
    ├── persistence/             <-- Driven Adapters: Entidades ORM (TypeORM/Prisma) y Repositorios Concretos
    ├── notifications/           <-- Driven Adapters: Envíos de Email/WhatsApp
    ├── guards/                  <-- Adaptadores de Seguridad y Autenticación NestJS (AuthGuard)
    ├── interceptors/            <-- Interceptores de logs y formateo de respuesta
    ├── filters/                 <-- Filtros globales de manejo de excepciones HTTP
    ├── middleware/              <-- Middleware de auditoría y loggers
    └── modules/                 <-- Módulos NestJS (AppModule, LeadsModule) que inyectan adaptadores en puertos
```

---

## 🎯 Principios SOLID Aplicados

1. **Single Responsibility (SRP)**:
   - `domain/`: Contiene únicamente reglas y definiciones de negocio.
   - `application/`: Se encarga exclusivamente de orquestar los pasos de cada caso de uso.
   - `infrastructure/`: Agrupa todo el código acoplado al entorno técnico (NestJS, ORMs, HTTP, Guards).

2. **Open/Closed (OCP)**:
   - La inclusión de nuevos adaptadores técnicos (e.g., cambiar TypeORM por Prisma o agregar Webhooks) se realiza agregando clases en `infrastructure/` sin modificar `domain/` ni `application/`.

3. **Liskov Substitution (LSP)**:
   - Los repositorios y servicios de `infrastructure/` implementan las interfaces del dominio/aplicación respetando sus contratos.

4. **Interface Segregation (ISP)**:
   - Las interfaces en `domain/*/repositories/` y `application/*/ports/` son específicas e independientes.

5. **Dependency Inversion (DIP)**:
   - La capa de Dominio y la de Aplicación dependen exclusivamente de abstracciones (interfaces de puertos). La capa de Infraestructura es la que implementa y se adapta a esas abstracciones.
