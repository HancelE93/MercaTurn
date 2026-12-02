<div align="center">

# 🔧 MekaTurn — Sistema Inteligente de Gestión de Turnos para Taller Mecánico

**Plataforma full-stack en tiempo real para la gestión de colas automotrices, diagnósticos técnicos y control operativo por roles.**

[![Live Demo](https://img.shields.io/badge/🚀_Demo_en_Vivo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://merca-turn.vercel.app/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TanStack Router](https://img.shields.io/badge/TanStack_Start_%26_Router-FF4154?style=for-the-badge&logo=reactrouter&logoColor=white)](https://tanstack.com/router)
[![Express](https://img.shields.io/badge/Express.js-4.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma_ORM-5.x-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-Tiempo_Real-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

---

## 📌 Resumen del Proyecto

**MekaTurn** resuelve la gestión operativa de un taller mecánico mediante una experiencia **mobile-first** sin fricción para el cliente (no requiere registro previo) y paneles especializados en tiempo real para **Técnicos Mecánicos** y **Superadministración**.

El sistema combina una API REST documentada con **OpenAPI/Swagger**, persistencia relacional en **PostgreSQL** mediante **Prisma ORM**, sincronización instantánea vía **WebSockets (Socket.IO)** y validaciones estrictas de negocio y seguridad con **JWT + RBAC** y **Zod**.

---

## ✨ Características Principales

### 🚗 Portal del Cliente (Público & Responsive)
- **Solicitud de turno en segundos:** Registro por cédula ecuatoriana o pasaporte, validación de placa y celular, y selección opcional de mecánico preferido.
- **Seguimiento en vivo:** Consulta de estado por **Número de Turno + Placa** con línea de progreso paso a paso, diagnósticos técnicos y centro de avisos.
- **Calificación post-servicio:** Valoración de 1 a 5 estrellas y comentarios una vez finalizado el turno.

### 🛠️ Portal del Mecánico (`/mecanico/*`)
- **Cola general por orden de llegada:** Toma atómica de turnos protegida contra condiciones de carrera (dos mecánicos no pueden tomar el mismo turno simultáneamente).
- **Flujo de estados controlado:** `AGENDADO` → `EN_ESPERA` / `LLAMADO` → `EN_ATENCION` → `DIAGNOSTICO` → `LISTO` → `FINALIZADO` (incluye `NO_ASISTIO` y `REAGENDADO`).
- **Múltiples diagnósticos por turno:** Registro acumulativo de hallazgos, trabajo realizado, observaciones y recomendaciones sin sobrescribir informes previos.

### 🛡️ Panel de Superadministración (`/admin/*`)
- **Dashboard global en tiempo real:** KPIs de turnos del día, en cola, en bahía, finalizados y satisfacción promedio.
- **Auditoría y trazabilidad:** Historial completo de transiciones (`HistorialTurno`), reseñas por mecánico y registro histórico de diagnósticos.

---

## 🏗️ Arquitectura del Sistema

```mermaid
flowchart LR
    Client["📱 Frontend (React 19 + TanStack Start)\nTailwind CSS • Zod • Socket.IO Client"]
    API["⚙️ Backend (Node.js + Express)\nJWT + RBAC • Rate Limit • Helmet • Swagger"]
    WS["⚡ Socket.IO Server\nEventos turno:* en tiempo real"]
    DB["🗄️ PostgreSQL\nPrisma ORM • Transacciones Atómicas"]

    Client <-->|"REST /api/v1 (JSON + JWT)"| API
    Client <-->|"WebSockets"| WS
    API <-->|"Prisma Client"| DB
    API --> WS
```

### Decisiones Técnicas Destacadas
- **Concurrencia segura en turnos:** La numeración diaria usa una tabla de secuencia atómica (`TurnoSecuenciaDiaria`) dentro de `prisma.$transaction`, evitando duplicados por `count() + 1`. La toma de turnos usa `updateMany` condicional (`mecanicoId: null`) para impedir doble asignación simultánea.
- **Seguridad por capas:** `helmet`, CORS configurable (incluyendo acceso en red local para pruebas móviles), `express-rate-limit`, hash de contraseñas con `bcryptjs`, autenticación JWT y middleware `requireRole` (`MECANICO`, `SUPERADMIN`).
- **Validación compartida y estricta:** Esquemas `Zod` en el backend (`validateBody`, `validateParams`, `validateQuery`) y validadores de cédula ecuatoriana, pasaporte, celular y placa en frontend y backend.

---

## 🧰 Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, TanStack Start & Router, TanStack Query, Tailwind CSS v4, Radix UI / shadcn/ui, Lucide Icons, Socket.IO Client, Vitest |
| **Backend** | Node.js, Express, TypeScript, Prisma ORM, PostgreSQL, Socket.IO, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, Zod, Helmet, Swagger UI |
| **Testing & Calidad** | Vitest, Supertest, Testing Library, ESLint, Prettier |

---

## 📁 Estructura del Repositorio

```text
.
├── src/                        # Frontend (React + TanStack Start)
│   ├── auth/                   # AuthContext, ProtectedRoute y servicio JWT
│   ├── components/             # UI (shadcn/ui), layouts y componentes de turnos
│   ├── hooks/                  # useTurnos, useTurnoUpdates
│   ├── routes/                 # Rutas públicas, /mecanico/* y /admin/*
│   ├── services/               # api.ts (cliente REST), turnoStore.ts (Socket.IO + estado)
│   ├── utils/                  # Validadores ecuatorianos, formateadores y estados
│   └── test/                   # Pruebas unitarias con Vitest
└── backend/                    # API REST + WebSockets
    ├── prisma/                 # schema.prisma, migraciones y seed.ts
    ├── src/
    │   ├── config/             # env.ts (Zod), prisma.ts y swagger.ts
    │   ├── controllers/        # Controladores HTTP
    │   ├── middlewares/        # Auth JWT, RBAC, rate limit, validación y errores
    │   ├── routes/             # Endpoints /api/v1/*
    │   ├── services/           # Lógica de negocio y transacciones Prisma
    │   ├── validators/         # Esquemas Zod de entrada
    │   └── websocket/          # Servidor Socket.IO y emisores de eventos
    └── tests/                  # Pruebas unitarias y de integración (Supertest)
```

---

## 🚀 Instalación y Ejecución Local

### Requisitos Previos
- **Node.js** 20+
- **PostgreSQL** 15+ (local o mediante `backend/docker-compose.yml`)

### 1. Configurar y levantar el Backend
```bash
cd backend
npm install
cp .env.example .env
```
Edita `backend/.env` con tu conexión a PostgreSQL (`DATABASE_URL`). *(Si tu contraseña contiene `@`, codifícalo como `%40`).*

```bash
npx prisma generate
npx prisma db push
npm run prisma:seed
npm run dev
```
- API disponible en: `http://localhost:3000/api/v1`
- Documentación Swagger: `http://localhost:3000/api/docs`

### 2. Configurar y levantar el Frontend
En otra terminal, desde la raíz del proyecto:
```bash
npm install
npm run dev
```
- App disponible en: `http://localhost:5173`

### 📱 Probar en tu Celular (Misma Red Wi-Fi)
El proyecto está configurado para pruebas móviles en red local (`vite dev --host`, detección dinámica de host para API/Socket.IO y CORS habilitado para IPs privadas):
1. Obtén la IP local de tu PC (`ipconfig` en Windows, ej. `192.168.1.25`).
2. Abre en el navegador de tu celular: `http://192.168.1.25:5173`.
3. Asegúrate de permitir los puertos `5173` y `3000` en el Firewall de Windows si es necesario.

---

## 🧪 Pruebas Automatizadas

**Backend** (validadores + flujo completo de API contra PostgreSQL con Supertest):
```bash
cd backend
npm test
```

**Frontend**:
```bash
npm test
```

---

## 🔑 Credenciales de Prueba (`prisma:seed`)

> Solo para entorno de desarrollo y demostración.

| Rol | Cédula / Usuario | Contraseña |
| :--- | :--- | :--- |
| **Superadmin** | `1100000000` | `admin123` |
| **Mecánico 1 (Juan Pérez)** | `1100000001` | `123456` |
| **Mecánico 2 (Carlos Mendoza)** | `1100000002` | `123456` |
| **Mecánico 3 (Roberto Gómez)** | `1100000003` | `123456` |
