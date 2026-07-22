# CRM Recepción de Leads - Monorepo Arquitectura Hexagonal Pura (3 Capas)

Este repositorio contiene la arquitectura base para un sistema **CRM de Recepción y Gestión de Leads**, organizado en una estructura **Monorepo**:

1. **`backend/`**: Servidor Node.js desarrollado con **NestJS** (Arquitectura Hexagonal Pura en 3 Capas).
2. **`frontend/`**: Aplicación web desarrollada con **Angular** (Arquitectura Hexagonal Pura en 3 Capas).

---

## 🏛️ Las 3 Capas de la Arquitectura Hexagonal

Tanto el Frontend como el Backend están estructurados de forma simétrica utilizando **exclusivamente las 3 capas concéntricas puras**:

```
                      +------------------------------------+
                      |       3. INFRAESTRUCTURA           |
                      | REST API, Webhooks, Guards, UI     |
                      +------------------+-----------------+
                                         |
                                         v  (Usa Puertos In)
                      +------------------+-----------------+
                      |        2. APLICACIÓN               |
                      | Casos de Uso, Fachadas, DTOs       |
                      +------------------+-----------------+
                                         |
                                         v
                      +------------------+-----------------+
                      |        1. DOMINIO                  |
                      | Entidades, Modelos,              |
                      | Puertos (Interfaces)               |
                      +------------------+-----------------+
                                         ^
                                         | (Implementa Puertos Out)
                      +------------------+-----------------+
                      |       3. INFRAESTRUCTURA           |
                      | Persistencia DB, Email, Clients    |
                      +------------------------------------+
```

---

## 📁 Estructura del Monorepo

```
/
├── README.md               <-- Explicación global de arquitectura
├── .gitignore
├── backend/                <-- API REST NestJS (3 Capas Puras)
│   ├── README.md           <-- Documentación detallada del backend
│   └── src/
│       ├── domain/         <-- 1. Capa de Dominio (leads, agents, interactions)
│       ├── application/    <-- 2. Capa de Aplicación (leads, agents, interactions)
│       └── infrastructure/ <-- 3. Capa de Infraestructura (controllers, persistence, guards, interceptors, modules)
└── frontend/               <-- App Angular (3 Capas Puras)
    ├── README.md           <-- Documentación detallada del frontend
    └── src/app/
        ├── domain/         <-- 1. Capa de Dominio (leads, agents, interactions)
        ├── application/    <-- 2. Capa de Aplicación (leads, agents, interactions)
        └── infrastructure/ <-- 3. Capa de Infraestructura (adapters, guards, interceptors, services, ui)
```

Para más información detallada:
- [Documentación del Backend (NestJS)](file:///backend/README.md)
- [Documentación del Frontend (Angular)](file:///frontend/README.md)
