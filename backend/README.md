# Backend CRM - Arquitectura Hexagonal Global por Capas en NestJS

Este proyecto representa la arquitectura del backend para el sistema de **Recepción y Gestión de Leads CRM**, construido sobre **Node.js** utilizando una **Arquitectura Hexagonal Global (Package by Layer)** organizada en tres capas concéntricas principales dentro de `src/`:

---

## 🏛️ Estructura de Capas Globals en NestJS

```
src/
├── domain/                      <-- Capa de Dominio Global (Pura, sin dependencias externas)
│   ├── leads/                   <-- Entidades, Value Objects y Puertos de Repositorios de Leads
│   ├── agents/                  <-- Entidades y Puertos de Agentes
│   └── interactions/            <-- Entidades y Puertos de Interacciones
│
├── application/                 <-- Capa de Aplicación Global (Casos de Uso)
│   ├── leads/                   <-- Casos de Uso (ReceiveLead, AssignLead), DTOs y Puertos Out
│   ├── agents/                  <-- Casos de Uso de Agentes
│   └── interactions/            <-- Casos de Uso de Interacciones
│
└── infrastructure/              <-- Capa de Infraestructura Global (Framework y Adaptadores)
    ├── controllers/             <-- Driving Adapters: Controllers REST NestJS
    ├── persistence/             <-- Driven Adapters: Entidades ORM y Repositorios Concretos
    ├── notifications/           <-- Driven Adapters: Servicios de Notificación (Email, SMS)
    └── modules/                 <-- Módulos NestJS que cablean Puertos con Adaptadores
```

---

## 🎯 Aplicación de Principios SOLID

1. **Responsabilidad Única (SRP)**:
   - **`domain/`**: Define exclusivamente las reglas y entidades del negocio.
   - **`application/`**: Implementa únicamente la orquestación de los casos de uso.
   - **`infrastructure/`**: Se enfoca en detalles técnicos (HTTP REST, bases de datos, librerías externas).

2. **Abierto/Cerrado (OCP)**:
   - Nuevos canales de comunicación o adaptadores de base de datos se agregan en `infrastructure/` sin modificar `domain/` ni `application/`.

3. **Sustitución de Liskov (LSP)**:
   - Los repositorios de persistencia en `infrastructure/persistence/repositories/` implementan las interfaces declaradas en `domain/*/repositories/`.

4. **Segregación de Interfaces (ISP)**:
   - Cada entidad/dominio tiene sus propios contratos de interfaz (e.g. `LeadRepositoryPort`, `NotificationServicePort`).

5. **Inversión de Dependencias (DIP)**:
   - Las capas superiores (`domain` y `application`) no dependen de `infrastructure`. Es `infrastructure` quien depende e implementa los puertos de las capas internas.
