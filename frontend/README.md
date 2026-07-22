# Frontend CRM - Arquitectura Hexagonal Global por Capas en Angular

Este proyecto representa la arquitectura del frontend para el sistema de **Recepción y Gestión de Leads CRM**, desarrollado en **Angular** y organizado mediante una **Arquitectura Hexagonal Global (Package by Layer)** y los principios **SOLID**.

---

## 🏛️ Estructura de Capas Globals en Angular

Las capas de la arquitectura hexagonal residen en el nivel principal dentro de `src/app/`:

```
src/app/
├── core/                        <-- Guards, Interceptores HTTP y Servicios globales
├── domain/                      <-- Capa de Dominio Global (Modelos e Interfaces de Puertos)
│   ├── leads/                   <-- Modelos de Lead y Puerto LeadApiPort
│   ├── agents/                  <-- Modelos de Agente
│   └── interactions/            <-- Modelos de Interacciones
│
├── application/                 <-- Capa de Aplicación Global (Gestión de Estado y Fachadas)
│   ├── leads/                   <-- LeadFacade y LeadState (Signals/RxJS)
│   ├── agents/                  <-- AgentFacade
│   └── interactions/            <-- InteractionFacade
│
├── infrastructure/              <-- Capa de Infraestructura Global (Angular UI & Adaptadores API)
│   ├── adapters/
│   │   └── api/                 <-- Driven Adapters: LeadHttpService (Implementa LeadApiPort)
│   └── ui/                      <-- Driving Adapters: UI Angular (Componentes y Páginas)
│       ├── components/          <-- Componentes UI presentacionales (LeadCard, Button)
│       └── pages/               <-- Páginas y Vistas principales (LeadBoard, Dashboard)
│
└── shared/                      <-- Pipes, Directivas y Helpers reutilizables
```

---

## 🎯 Aplicación de Principios SOLID en el Frontend

1. **Single Responsibility (SRP)**:
   - **`domain/`**: Define interfaces puras y tipos de datos del negocio.
   - **`application/`**: Mantiene y expone el estado reactivo mediante Fachadas.
   - **`infrastructure/ui/`**: Renderiza vistas y captura interacciones del usuario.
   - **`infrastructure/adapters/`**: Realiza únicamente peticiones HTTP a las APIs.

2. **Open/Closed (OCP)**:
   - Es posible intercambiar la fuente de datos (HTTP, Mocks, WebSockets) creando adaptadores en `infrastructure/adapters/api/` sin modificar las fachadas ni la UI.

3. **Liskov Substitution (LSP)**:
   - Los servicios en `infrastructure/adapters/api/` implementan las interfaces del puerto correspondiente en `domain/*/ports/`.

4. **Interface Segregation (ISP)**:
   - Interfaces segregadas por dominio para evitar acoplamientos innecesarios en la UI.

5. **Dependency Inversion (DIP)**:
   - La capa de aplicación (`application/`) depende de los puertos de dominio (`domain/*/ports/`), inyectados dinámicamente mediante `InjectionToken` en Angular.
