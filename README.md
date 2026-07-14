# Orbis Framework

> **Build once. Scale forever.**

Orbis Framework is a modular, opinionated Node.js framework designed for building scalable business applications with clean architecture, dependency injection, infrastructure abstraction and long-term maintainability.

The framework is built around the idea that business logic should never depend on infrastructure. Every infrastructure component is replaceable through adapters and providers, allowing applications to evolve without rewriting domain code.

---

# Current Status

Current version:

**v1.0.0 (Core Foundation)**

The project already includes a fully functional application kernel, dependency injection container, modular architecture, provider system, routing pipeline and HTTP abstraction.

The current focus is stabilizing the Core before introducing higher-level features such as Validation, Authentication, OpenAPI and CLI tooling.

---

# Philosophy

Orbis follows a few fundamental principles.

- Business code never depends on infrastructure.
- Infrastructure is replaceable.
- Everything is modular.
- Explicit lifecycle.
- Dependency Injection by default.
- Clear separation of responsibilities.
- Framework-agnostic business code.
- Testability comes first.

---

# Architecture Overview

```text
server.js
      │
      ▼
bootstrap()
      │
      ▼
ApplicationKernel
      │
      ▼
BootLoader
      │
      ├──────────────┐
      ▼              ▼
AdapterLoader    ModuleLoader
      │              │
      ▼              ▼
ProviderLoader   RouteLoader
      │              │
      ▼              ▼
Container      Express Router
      │              │
      └──────┬───────┘
             ▼
       Application Ready
```

---

# Request Lifecycle

```text
HTTP Request
      │
      ▼
Express
      │
      ▼
RouteLoader
      │
      ▼
RouteExecutor
      │
      ▼
ExecutionContext
      │
      ▼
ControllerDispatcher
      │
      ▼
Controller
      │
      ▼
Service
      │
      ▼
Repository
      │
      ▼
Database Provider
      │
      ▼
Database Adapter
      │
      ▼
Infrastructure
```

---

# Core Components

## Application

Central application container.

Responsible for exposing:

- configuration
- logger
- dependency injection container
- registered modules
- providers
- database
- express application
- http server

---

## ApplicationKernel

Coordinates the entire startup process.

Responsible for:

- framework bootstrap
- lifecycle coordination
- graceful shutdown

---

## BootLoader

Coordinates every framework loader.

Startup order:

```text
AdapterLoader

↓

ProviderLoader

↓

ModuleLoader

↓

Container.boot()

↓

ServerLoader

↓

RouteLoader
```

---

## Dependency Injection

The framework includes its own Dependency Injection Container.

Supported lifetimes:

- Singleton
- Scoped
- Transient
- Factory
- Instance
- Alias

Features:

- constructor injection
- circular dependency detection
- singleton boot lifecycle
- graceful shutdown lifecycle

---

## HTTP Layer

Current HTTP abstractions:

- HttpStatus
- HttpResponse
- ApiPayload
- Request
- ResponseBuilder
- ResponseResolver

The HTTP layer is completely independent from Express.

---

## Routing

The routing system is framework-driven.

Components:

- Router
- RouteDefinition
- RouteExecutor
- RouteLoader

Business modules never import Express directly.

---

## Execution Pipeline

Current execution flow:

```text
Request

↓

ExecutionContext

↓

ControllerDispatcher

↓

Controller

↓

ResponseResolver

↓

HttpResponse

↓

ExpressResponder
```

---

## Provider System

Infrastructure is managed by Providers.

Current provider:

- DatabaseProvider

Responsibilities:

- initialize()
- shutdown()
- expose infrastructure services

---

## Adapter System

Adapters isolate infrastructure implementations.

Current architecture:

```text
Business

↓

Repository

↓

Provider

↓

Adapter

↓

Infrastructure
```

Examples:

- MongoDB
- Redis
- Storage
- External APIs

can all be swapped without changing business logic.

---

# Module Structure

Example module organization:

```text
users/

├── controllers/
├── services/
├── repositories/
├── dto/
├── routes/
├── validators/
├── events/
├── providers/
├── models/
└── index.js
```

Every module is self-contained.

---

# Directory Structure

```text
src/

├── adapters/
├── core/
│   ├── adapters/
│   ├── application/
│   ├── bootstrap/
│   ├── config/
│   ├── container/
│   ├── database/
│   ├── execution/
│   ├── exceptions/
│   ├── foundation/
│   ├── http/
│   ├── loaders/
│   ├── logger/
│   ├── middlewares/
│   ├── modules/
│   ├── providers/
│   ├── routing/
│   └── server/
│
├── modules/
├── runtime/
│
├── bootstrap.js
├── app.js
└── server.js
```

---

# Current Features

## Foundation

- ✅ Value Objects
- ✅ Entity Identifier
- ✅ Collections
- ✅ Registry
- ✅ Result Pattern
- ✅ Exception System

---

## Dependency Injection

- ✅ Constructor Injection
- ✅ Singleton
- ✅ Scoped
- ✅ Transient
- ✅ Factory
- ✅ Instance
- ✅ Alias
- ✅ Circular Dependency Detection
- ✅ Lifecycle Support

---

## HTTP

- ✅ HttpStatus
- ✅ HttpResponse
- ✅ ApiPayload
- ✅ Response Builder
- ✅ Response Resolver
- ✅ Request Abstraction

---

## Routing

- ✅ Router
- ✅ RouteDefinition
- ✅ RouteExecutor
- ✅ RouteLoader

---

## Execution

- ✅ ExecutionContext
- ✅ ControllerDispatcher

---

## Providers

- ✅ Provider Registry
- ✅ Provider Manager
- ✅ Database Provider

---

## Adapters

- ✅ Adapter Registry
- ✅ Adapter Factory
- ✅ Express Adapter
- ✅ Database Adapter

---

## Modules

- ✅ Module Registry
- ✅ Health Module

---

# Coding Guidelines

## Never

```javascript
process.env.PORT

mongoose.connect(...)

res.json(...)
```

---

## Always

```javascript
application.config.app.port

application.getDatabase()

return HttpResponse.ok(...)
```

Controllers never contain business logic.

Repositories never send HTTP responses.

Infrastructure never leaks into business modules.

---

# Roadmap

## Core

- [x] Foundation
- [x] Dependency Injection
- [x] Provider System
- [x] Routing
- [x] HTTP Abstraction
- [x] Execution Pipeline
- [x] Adapter System
- [x] Module System

---

## Next Milestone

- [ ] Middleware Pipeline
- [ ] Validation Pipeline
- [ ] DTO Binding
- [ ] Zod Integration
- [ ] Authentication
- [ ] Authorization
- [ ] Guards
- [ ] Pipes
- [ ] Interceptors

---

## Future

- [ ] OpenAPI Generator
- [ ] CLI
- [ ] Scheduler
- [ ] Event Bus
- [ ] Queue System
- [ ] Cache
- [ ] Storage
- [ ] Mail
- [ ] Notifications
- [ ] ORM Helpers
- [ ] Testing Utilities

---

# Why Orbis?

Unlike traditional MVC frameworks, Orbis separates the business layer from infrastructure through explicit adapters and providers.

This architecture allows applications to evolve while keeping the domain stable and independent from implementation details.

The goal is to build business software that remains maintainable for years rather than months.

---

# License

MIT License

---

# Orbis Framework

**Modular. Opinionated. Scalable.**
