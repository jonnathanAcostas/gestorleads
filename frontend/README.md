# Frontend CRM - Arquitectura Hexagonal Pura (3 Capas) en Angular

Este proyecto representa la arquitectura del frontend para el sistema de **Recepción y Gestión de Leads CRM**, desarrollado en **Angular** y estructurado de forma estricta en las **3 capas concéntricas puras** de la **Arquitectura Hexagonal (Puertos y Adaptadores)**:

---

## 🏛️ Las 3 Capas de la Arquitectura Hexagonal en Angular

```
src/app/
├── domain/                      <-- CAPA 1: DOMINIO (Modelos e Interfaces de Puertos)
│   ├── leads/                   <-- Interfaces/Tipos de Lead y Puerto LeadApiPort
│   ├── agents/                  <-- Modelos e Interfaces de Agentes
│   └── interactions/            <-- Modelos e Interfaces de Interacciones
│
├── application/                 <-- CAPA 2: APLICACIÓN (Orquestación, Fachadas y Estado)
│   ├── leads/                   <-- LeadFacade y LeadState (Signals / RxJS)
│   ├── agents/                  <-- AgentFacade
│   └── interactions/            <-- InteractionFacade
│
└── infrastructure/              <-- CAPA 3: INFRAESTRUCTURA (Framework Angular, Adapters y UI)
    ├── adapters/
    │   └── api/                 <-- Driven Adapters: LeadHttpService (Implementa LeadApiPort)
    ├── guards/                  <-- Adaptadores de Seguridad y Navegación (AuthGuard)
    ├── interceptors/            <-- Adaptadores de Red HTTP (ApiInterceptor / Token JWT)
    ├── services/                <-- Adaptadores de Infraestructura de cliente (AuthService)
    └── ui/                      <-- Driving Adapters: Interfaz Visual de Usuario
        ├── components/          <-- Componentes UI (LeadCard, Button)
        ├── pages/               <-- Vistas y Pantallas Principales (LeadBoardPage, Dashboard)
        ├── pipes/               <-- Formateadores de interfaz (StatusBadgePipe)
        └── directives/          <-- Directivas estructurales/atributos (ClickOutsideDirective)
```

---

## 🎯 Principios SOLID Aplicados en el Frontend

1. **Single Responsibility (SRP)**:
   - `domain/`: Define únicamente contratos de datos e interfaces de puertos.
   - `application/`: Gestiona el estado reactivo mediante Fachadas sin acoplarse a HTML/CSS.
   - `infrastructure/`: Se encarga de la interacción HTTP, rutas y componentes de renderizado de Angular.

2. **Open/Closed (OCP)**:
   - Se puede sustituir la implementación del cliente HTTP (`LeadHttpService`) por mocks o WebSockets en `infrastructure/adapters/api/` sin alterar `application/` ni `ui/`.

3. **Liskov Substitution (LSP)**:
   - Los servicios en `infrastructure/adapters/api/` respetan la firma del puerto definido en `domain/*/ports/`.

4. **Interface Segregation (ISP)**:
   - Los puertos de comunicación son granulares y específicos para cada subdominio.

5. **Dependency Inversion (DIP)**:
   - La capa de aplicación consume el puerto `domain/*/ports/` (Inyectado mediante `InjectionToken` en Angular), evitando el acoplamiento directo a `HttpClient`.
