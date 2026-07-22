# CRM Recepción de Leads - Monorepo Arquitectura Hexagonal

Este repositorio contiene la arquitectura base para un sistema **CRM de Recepción y Gestión de Leads**, organizado en una estructura **Monorepo**:

1. **`backend/`**: Servidor Node.js desarrollado con **NestJS** (Arquitectura Hexagonal Global por Capas).
2. **`frontend/`**: Aplicación web desarrollada con **Angular** (Arquitectura Hexagonal Global por Capas).

---

## 🏛️ Arquitectura Hexagonal (Puertos y Adaptadores)

El proyecto sigue la **Arquitectura Hexagonal**, organizando el software en capas concéntricas:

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

---

## 📁 Estructura del Monorepo

```
/
├── README.md               <-- Explicación global de arquitectura
├── .gitignore
├── backend/                <-- API REST NestJS (Hexagonal Global por Capas)
│   ├── README.md           <-- Documentación del backend
│   └── src/
│       ├── domain/         <-- Entidades y Puertos (leads, agents, interactions)
│       ├── application/    <-- Casos de Uso y DTOs (leads, agents, interactions)
│       └── infrastructure/ <-- Controladores REST, Persistencia y Notificaciones
└── frontend/               <-- App Angular (Hexagonal Global por Capas)
    ├── README.md           <-- Documentación del frontend
    └── src/app/
        ├── core/           <-- Guards, Interceptores, Servicios Globales
        ├── domain/         <-- Modelos e Interfaces de Puertos del Frontend
        ├── application/    <-- Fachadas y Estado Reactivo (Signals / RxJS)
        ├── infrastructure/ <-- Adaptadores HTTP API y UI (Componentes y Páginas)
        └── shared/         <-- Pipes, Directivas y Helpers reutilizables
```

Para más información detallada:
- [Documentación del Backend (NestJS)](file:///backend/README.md)
- [Documentación del Frontend (Angular)](file:///frontend/README.md)
