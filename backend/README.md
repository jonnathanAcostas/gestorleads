# Backend CRM - Arquitectura Hexagonal en NestJS

Este proyecto representa la arquitectura del backend para el sistema de **Recepción y Gestión de Leads CRM**, construido sobre **Node.js** utilizando la estructura modular de **NestJS** adaptada a los estándares de **Arquitectura Hexagonal (Puertos y Adaptadores)**.

---

##  Capas de la Arquitectura Hexagonal en NestJS

Cada módulo de negocio dentro de `src/modules/` (ejemplo: `leads`) se divide rigurosamente en tres capas principales:

```
src/modules/leads/
├── domain/                  <-- Capa de Dominio (Pura, sin NestJS ni ORMs)
│   ├── models/              <-- Entidades de Dominio y Value Objects (Lead, LeadStatus)
│   ├── repositories/        <-- Puertos de Salida (LeadRepository.interface.ts)
│   ├── services/            <-- Lógica de negocio pura entre entidades (Deduplicación/Asignación)
│   └── exceptions/          <-- Excepciones de negocio (LeadNotFoundException)
│
├── application/             <-- Capa de Aplicación (Casos de Uso de Recepción/Gestión)
│   ├── use-cases/           <-- Casos de uso (ReceiveLeadUseCase, AssignLeadUseCase)
│   ├── dtos/                <-- DTOs de entrada/salida (ReceiveLeadDto, LeadResponseDto)
│   └── ports/               <-- Puertos In (Casos de uso) y Puertos Out (NotificationPort)
│
└── infrastructure/          <-- Capa de Infraestructura (Dependencias externas y NestJS)
    ├── adapters/
    │   ├── controllers/     <-- Driving Adapters: Rest Controllers de NestJS
    │   ├── persistence/     <-- Driven Adapters: TypeORM / Prisma Repositories & Entities
    │   └── notifications/   <-- Driven Adapters: Email, SMS, Webhook adaptors
    └── leads.module.ts      <-- Módulo NestJS que inyecta dependencias asociando Puertos y Adaptadores
```

---

##  Principios SOLID en el Backend

1. **Responsabilidad Única (SRP)**:
   - Los **Casos de Uso** en `application/use-cases/` coordinan una única operación de negocio.
   - Las **Entidades de Dominio** encapsulan reglas de validación de datos del Lead.
   - Los **Controladores** en `infrastructure/adapters/controllers/` solo mapean peticiones HTTP a llamadas de casos de uso.

2. **Abierto/Cerrado (OCP)**:
   - La recepción de leads puede provenir de HTTP REST, Webhooks de Meta, RabbitMQ o GraphQL creando un nuevo **Driving Adapter** en `infrastructure/adapters/` sin modificar la capa de negocio (`domain` o `application`).

3. **Sustitución de Liskov (LSP)**:
   - Las implementaciones de repositorios (`LeadTypeOrmRepository`, `LeadMongoRepository`) heredan/implementan el puerto `LeadRepositoryInterface` de forma intercambiable.

4. **Segregación de Interfaces (ISP)**:
   - Interfaces pequeñas y enfocadas: `LeadRepositoryInterface` no mezcla métodos de notificación o auditoría.

5. **Inversión de Dependencias (DIP)**:
   - Mediante la inyección de dependencias de NestJS (utilizando `custom providers` tokens o símbolos), los Casos de Uso dependen exclusivamente de las interfaces declaradas en `domain/repositories/` y `application/ports/`.

---

##  Guía de Inyección de Dependencias en NestJS (Puertos y Adaptadores)

En NestJS, la inversión de dependencias hexagonal se configura en el `leads.module.ts`:

```typescript
@Module({
  controllers: [LeadController],
  providers: [
    ReceiveLeadUseCase,
    AssignLeadUseCase,
    {
      provide: 'LEAD_REPOSITORY_PORT',
      useClass: LeadTypeOrmRepository, // Adaptador de infraestructura
    },
    {
      provide: 'NOTIFICATION_SERVICE_PORT',
      useClass: EmailNotificationAdapter, // Adaptador de infraestructura
    },
  ],
})
export class LeadsModule {}
```
