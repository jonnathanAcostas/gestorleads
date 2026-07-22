# Frontend CRM - Arquitectura Hexagonal en Angular

Este proyecto representa la arquitectura del frontend para el sistema de **Recepción y Gestión de Leads CRM**, desarrollado en **Angular** estructurado según **Arquitectura Hexagonal (Clean Architecture / Puertos y Adaptadores)** y **SOLID**.

---

##  Capas de la Arquitectura Hexagonal en Angular

En proyectos de interfaz de usuario en Angular, la Arquitectura Hexagonal se mapea por **Features** en la carpeta `src/app/features/`:

```
src/app/features/leads/
├── domain/                      <-- Capa de Dominio (Modelos e Interfaces de Puertos)
│   ├── models/                  <-- Interfaces/Modelos puros de datos del Lead
│   └── ports/                   <-- Puertos de Salida (LeadApiPort.interface.ts)
│
├── application/                 <-- Capa de Aplicación (Gestión de Estado y Fachadas)
│   ├── facades/                 <-- LeadFacade (Orquestador entre UI y Fuentes de Datos)
│   └── state/                   <-- Estado reactivo de Angular (RxJS / Signals)
│
└── infrastructure/              <-- Capa de Infraestructura (Angular UI & Adaptadores API)
    ├── adapters/
    │   └── api/                 <-- Driven Adapters: LeadHttpService (Implementa LeadApiPort)
    └── ui/                      <-- Driving Adapters: Componentes y Páginas de Angular
        ├── components/          <-- Componentes UI presentacionales (LeadCard)
        └── pages/               <-- Contenedores / Vistas principales (LeadBoardPage)
```

---

##  Principios SOLID en el Frontend Angular

1. **Responsabilidad Única (SRP)**:
   - **UI Components** (`infrastructure/ui/`): Únicamente se encargan de renderizar datos y emitir eventos de usuario.
   - **Facades** (`application/facades/`): Manejan la lógica de orquestación de datos y estado sin conocer el detalle de las plantillas HTML ni los clientes HTTP.
   - **HTTP Adapters** (`infrastructure/adapters/api/`): Exclusivamente responsables de las llamadas HTTP hacia la API REST.

2. **Abierto/Cerrado (OCP)**:
   - Se pueden cambiar las fuentes de datos (e.g. `LeadHttpService` por `LeadMockService` o `LeadWebSocketService`) implementando el puerto `LeadApiPort` sin alterar la UI ni las Fachadas.

3. **Sustitución de Liskov (LSP)**:
   - Cualquier adaptador que implemente `LeadApiPort` satisface el contrato esperado por la capa de aplicación.

4. **Segregación de Interfaces (ISP)**:
   - Puertos e interfaces del modelo orientados al consumo directo del frontend sin acoplarse a esquemas pesados de backend.

5. **Inversión de Dependencias (DIP)**:
   - Las Fachadas (`LeadFacade`) dependen del puerto `LeadApiPort` (Inyectado mediante `InjectionToken` en Angular), no de `HttpClient` o clases concretas de servicio HTTP.

---

##  Configuración de Inyección de Puertos en Angular

Ejemplo de cómo se inyectan los adaptadores en Angular utilizando `InjectionToken`:

```typescript
export const LEAD_API_PORT = new InjectionToken<LeadApiPort>('LEAD_API_PORT');

// En app.config.ts / feature providers:
providers: [
  {
    provide: LEAD_API_PORT,
    useClass: LeadHttpService, // Adaptador de infraestructura
  },
]
```
