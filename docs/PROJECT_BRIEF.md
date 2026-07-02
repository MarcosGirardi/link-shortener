# Project Brief — Link Shortener con Estadísticas

> Documento de cierre de la fase de planificación.
> Referencia rápida para consultar durante todo el desarrollo.

---

## Índice

1. [Descripción del proyecto](#1-descripción-del-proyecto)
2. [Stack tecnológico](#2-stack-tecnológico)
3. [Entorno de desarrollo](#3-entorno-de-desarrollo)
4. [Repositorio Git](#4-repositorio-git)
5. [Convenciones de trabajo](#5-convenciones-de-trabajo)
6. [Cronograma de sprints](#6-cronograma-de-sprints)
7. [Dinámica de trabajo](#7-dinámica-de-trabajo)
8. [Decisiones registradas](#8-decisiones-registradas)

---

## 1. Descripción del proyecto

**Nombre:** Link Shortener con Estadísticas
**Tipo:** Aplicación web full-stack
**Contexto:** Proyecto 1 de 7 en un plan de aprendizaje progresivo de desarrollo web moderno.

### Funcionalidades principales

- Registro e inicio de sesión de usuarios
- Creación y gestión de links cortos con código único
- Expiración configurable de links
- Redirección con tracking de clics
- Registro de clics: timestamp, IP, dispositivo, sistema operativo, país
- Dashboard de estadísticas por link: clics por día, por dispositivo, por país
- Perfil de usuario con estadísticas globales

---

## 2. Stack tecnológico

| Capa | Tecnología | Justificación |
|---|---|---|
| Frontend | React + Vite | Librería UI más demandada del mercado; Vite como build tool moderno y rápido |
| Estilos | Tailwind CSS | Utility-first CSS; estándar en proyectos React modernos |
| Backend | Node.js + Express | Backend más usado junto con Python; minimalista y explícito |
| Base de datos | PostgreSQL | Conocida por el desarrollador; robusta y profesional |
| ORM | Prisma | ORM moderno con schema declarativo y migraciones automáticas |
| Autenticación | JWT + bcrypt | Estándar para APIs REST; implementación manual para aprender los fundamentos |
| Testing | Vitest + Supertest | Vitest para frontend/unitario; Supertest para endpoints HTTP |
| Linting | ESLint + Prettier | Calidad y formato de código consistente |
| Geolocalización | ip-api.com | API gratuita para derivar país desde IP, sin necesidad de cuenta |

---

## 3. Entorno de desarrollo

### Arquitectura Docker

```
Mac (host)
│
└── Docker Desktop
    ├── Contenedor: Debian (desarrollo)
    │   ├── Node.js + npm
    │   └── Código fuente (volumen montado)
    │
    └── Contenedor: PostgreSQL
        └── Base de datos del proyecto
```

### IDEs

| Herramienta | Uso |
|---|---|
| WebStorm | Desarrollo de código — conectado al contenedor Debian via Remote Development |
| DataGrip | Cliente visual para PostgreSQL — conectado al puerto expuesto del contenedor |

### Herramientas adicionales

| Herramienta | Uso |
|---|---|
| Postman o Bruno | Testing manual de endpoints de la API durante el desarrollo |

---

## 4. Repositorio Git

**URL:** https://github.com/MarcosGirardi/link-shortener

### Estructura de carpetas

```
link-shortener/
├── backend/          # Node.js + Express + Prisma
├── frontend/         # React + Vite + Tailwind
├── docker/           # docker-compose.yml y Dockerfiles
├── docs/             # Documentación del proyecto
│   ├── decisions.md      # Registro de decisiones de arquitectura
│   ├── api.md            # Diseño de la API
│   └── data-model.md     # Modelo de datos
├── .gitignore
├── .editorconfig
└── README.md
```

### Estrategia de branching

```
main          → código estable y probado; solo recibe merges desde develop en hitos importantes
 └── develop  → rama de integración; trabajo diario; siempre funcional
      ├── feature/nombre-de-la-feature
      ├── fix/nombre-del-bug
      └── chore/tarea-de-mantenimiento
```

**Reglas:**
- Nunca commitear directamente en `main`
- Las ramas `feature/`, `fix/` y `chore/` nacen desde `develop` y se mergean de vuelta a `develop`
- Vida corta: una feature o fix, un merge

### Convenciones de commits

**Formato:** `tipo(scope): descripción en infinitivo`

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `chore` | Mantenimiento, configuración, dependencias |
| `docs` | Cambios en documentación |
| `test` | Tests nuevos o modificados |
| `refactor` | Cambios de código sin nueva funcionalidad ni fix |
| `style` | Formato, espacios, punto y coma (sin cambio de lógica) |

**Ejemplos:**
```
feat(auth): agregar endpoint de registro de usuario
fix(links): corregir validación de código duplicado
chore(docker): configurar contenedor de desarrollo Debian
docs(api): documentar endpoints de autenticación
test(links): agregar tests para creación de link
```

**Reglas:**
- Descripción en español, en infinitivo, sin punto final
- Descripción breve y clara; si necesitás más de una línea, el commit es demasiado grande

---

## 5. Convenciones de trabajo

### Ciclo de sprint

- **Inicio:** sábado
- **Cierre:** viernes
- **Carga estimada:** ~4 horas por sprint (puede variar)
- Los sprints son unidades de trabajo, no fechas de calendario fijas
- Un sprint puede extenderse si la disponibilidad lo requiere

### Comunicación y seguimiento

- Se puede consultar al PM en cualquier momento: inicio, mitad o cierre del sprint
- Un chat por sprint para mantener el historial ordenado
- Al inicio de cada chat nuevo, incluir una línea de contexto:
  > *"Estamos en el Sprint N del Link Shortener. La semana pasada completé [X]. Esta semana los objetivos son [Y]."*
- Al cierre de cada sprint: reporte de avance + URL del repo para revisión de código

### Gestión de desvíos

- Si no se puede cumplir con los objetivos de un sprint, avisar **antes** del cierre
- Se evalúa en conjunto qué se completó y se ajusta el plan
- El aviso proactivo es parte del proceso; no hay penalización

---

## 6. Cronograma de sprints

**Total:** 17 sprints | **Horas estimadas:** ~68 horas

| Sprint | Nombre | Hito |
|---|---|---|
| 0 | Setup del entorno de desarrollo | ✅ Entorno listo |
| 1 | Análisis, diseño y familiarización con el stack | ✅ Diseño definido |
| 2 | Estructura del proyecto e inicialización | 🏗️ Inicio oficial |
| 3 | Autenticación — Backend | |
| 4 | Autenticación — Frontend | |
| 5 | Gestión de links — Backend | |
| 6 | Gestión de links — Frontend | |
| 7 | Redirección y tracking de clics | |
| 8 | Integración y MVP | 🏁 MVP funcional |
| 9 | Analytics — Backend | |
| 10 | Analytics — Frontend | |
| 11 | Perfil de usuario | |
| 12 | Pulido de UI/UX | |
| 13 | Testing y calidad de código | 🧪 Código de calidad |
| 14 | Documentación | |
| 15 | Deploy | 🚀 En producción |
| 16 | Cierre y retrospectiva | 🏆 Proyecto cerrado |

### Detalle por sprint

#### Sprint 0 — Setup del entorno
- Instalar y configurar Docker Desktop en Mac
- Crear `docker-compose.yml` con contenedor Debian + PostgreSQL
- Configurar WebStorm Remote Development apuntando al contenedor
- Conectar DataGrip al contenedor de PostgreSQL
- **Criterio de éxito:** Terminal del contenedor accesible desde WebStorm + DataGrip conectado

#### Sprint 1 — Análisis, diseño y familiarización
- **Parte A:** Definir reglas de negocio, modelo de datos, diseño de API y wireframes básicos
- **Parte B:** Introducción práctica a Node.js, Express, React + Vite y Prisma
- **Criterio de éxito:** Documento de diseño acordado + servidor Express y app React corriendo en el contenedor

#### Sprint 2 — Estructura e inicialización
- Crear repositorio con estructura de carpetas
- Inicializar backend (Node.js + Express + Prisma + ESLint + Prettier)
- Inicializar frontend (React + Vite + Tailwind + ESLint + Prettier)
- Implementar schema de Prisma y ejecutar primera migración
- **Criterio de éxito:** `prisma migrate dev` sin errores; tablas visibles en DataGrip

#### Sprint 3 — Autenticación (Backend)
- `POST /auth/register` con validaciones y bcrypt
- `POST /auth/login` devolviendo JWT
- Middleware de autenticación para rutas protegidas
- Tests con Supertest
- **Criterio de éxito:** Registro y login funcionando desde Postman/Bruno

#### Sprint 4 — Autenticación (Frontend)
- Pantallas de registro y login en React
- Manejo de JWT: almacenamiento y envío en headers
- Redirección según estado de autenticación
- **Criterio de éxito:** Flujo completo de auth funcionando desde el navegador

#### Sprint 5 — Gestión de links (Backend)
- Algoritmo de generación de código corto único
- CRUD completo: `POST`, `GET`, `DELETE`, `PATCH /links`
- Tests para cada endpoint
- **Criterio de éxito:** CRUD de links funcionando desde Postman/Bruno con usuario autenticado

#### Sprint 6 — Gestión de links (Frontend)
- Dashboard con lista de links
- Formulario de creación
- Acciones: copiar, editar, eliminar
- **Criterio de éxito:** Gestión completa de links desde la interfaz

#### Sprint 7 — Redirección y tracking
- Endpoint público `GET /:code` con redirección
- Validación de expiración
- Registro de clic: timestamp, IP, user-agent, dispositivo, país (ip-api.com)
- **Criterio de éxito:** Redirección funcional con clic registrado en la DB

#### Sprint 8 — Integración y MVP
- Integración completa de todo lo desarrollado
- Corrección de bugs
- Validación del flujo de punta a punta
- **Criterio de éxito:** Flujo completo sin errores: registro → login → crear link → redirigir → registrar clic

#### Sprint 9 — Analytics (Backend)
- `GET /links/:id/stats` con métricas agregadas
- Clics por día, dispositivo, país; filtros por fecha
- Tests para endpoints de estadísticas
- **Criterio de éxito:** API devuelve estadísticas correctas

#### Sprint 10 — Analytics (Frontend)
- Página de detalle por link con estadísticas
- Gráfico de clics por día (Recharts)
- Distribución por dispositivo y país
- **Criterio de éxito:** Dashboard de estadísticas funcional

#### Sprint 11 — Perfil de usuario
- Cambio de nombre y contraseña
- Estadísticas globales del usuario
- Eliminación de cuenta
- **Criterio de éxito:** Gestión completa de cuenta desde la interfaz

#### Sprint 12 — Pulido de UI/UX
- Estados de carga, vacíos y error en toda la app
- Responsive design (mobile)
- Feedback visual en acciones
- **Criterio de éxito:** UI coherente, responsiva y con buen feedback

#### Sprint 13 — Testing y calidad
- Completar cobertura de tests del backend
- Tests de componentes React con Vitest
- Refactoring y revisión de seguridad
- **Criterio de éxito:** Tests pasando, código limpio, sin vulnerabilidades obvias

#### Sprint 14 — Documentación
- README completo con instrucciones de setup
- Documentación de la API con Swagger/OpenAPI
- Registro de decisiones de arquitectura
- **Criterio de éxito:** Alguien sin contexto puede levantar el proyecto solo

#### Sprint 15 — Deploy
- Elegir plataforma (Railway, Render o similar)
- Deploy de backend, base de datos y frontend
- Verificación en producción
- **Criterio de éxito:** Aplicación accesible desde una URL pública

#### Sprint 16 — Cierre y retrospectiva
- Revisión final completa
- Retrospectiva: aprendizajes, qué salió bien, qué mejorar
- Documentar lecciones aprendidas
- Preparación para el Proyecto 2
- **Criterio de éxito:** Proyecto terminado, deployado y documentado

---

## 7. Dinámica de trabajo

Este proyecto es gestionado con un PM (Project Manager) que acompaña cada etapa del desarrollo. La interacción ocurre a través de Claude (claude.ai), dentro del proyecto "Link Shortener".

### Estructura de chats

```
📁 Proyecto Link Shortener (Claude)
│
├── 💬 Planificación general  → Etapas 1–4, decisiones, stack, cronograma
├── 💬 Sprint 0               → Setup del entorno
├── 💬 Sprint 1               → Análisis, diseño y familiarización
└── 💬 Sprint N...            → Un chat por sprint
```

### Rol del PM

- Recordar objetivos y entregables al inicio de cada sprint
- Revisar código y dar feedback al cierre
- Generar informe semanal de seguimiento
- Detectar riesgos, deudas técnicas y desvíos
- Adaptar el plan cuando sea necesario

---

## 8. Decisiones registradas

| # | Decisión | Justificación | Fecha |
|---|---|---|---|
| 001 | Monorepo con carpetas `backend/` y `frontend/` | Proyecto de escala pequeña con un solo desarrollador; simplifica la gestión | Jun 2026 |
| 002 | No usar Next.js en este proyecto | Evitar capas de complejidad (SSR, routing de servidor) mientras se aprenden los fundamentos; se incorporará en un proyecto futuro | Jun 2026 |
| 003 | Implementar JWT manualmente sin librerías de abstracción | Aprender los fundamentos de la autenticación por dentro | Jun 2026 |
| 004 | Tracking de clics con lógica propia + ip-api.com | El tracking propio es parte del aprendizaje; ip-api.com es gratuito y no requiere cuenta | Jun 2026 |
| 005 | Docker para todo el entorno de desarrollo | Mantener la instalación de macOS limpia; todo el desarrollo ocurre dentro de contenedores | Jun 2026 |
| 006 | WebStorm via Remote Development | IDE específica de JetBrains para el stack JS/TS; Remote Development permite trabajar dentro del contenedor Debian | Jun 2026 |
| 007 | Un chat por sprint en Claude | Mantener el historial ordenado; separar planificación de desarrollo | Jun 2026 |
| 008 | Sprints como unidades de trabajo (~4 horas) | El desarrollador trabaja solo con disponibilidad variable; los sprints se extienden si es necesario | Jun 2026 |
| 009 | Commits en español | Comodidad del desarrollador; las convenciones de tipo (feat, fix, etc.) permanecen en inglés por ser estándar de la industria | Jun 2026 |

---

*Documento generado al cierre de la fase de planificación — Junio 2026*
*Próximo paso: Sprint 0 — Setup del entorno de desarrollo*
