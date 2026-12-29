# Hola, soy Erik Reyes 👋

**Desarrollador Full Stack** en Santa Cruz, Bolivia (UTC-4). Desde 2023 construyo aplicaciones internas de negocio con **Symfony, .NET, Vue.js, React y PostgreSQL**: módulos de ERP, flujos de aprobación, control de acceso por roles, inicio de sesión con Microsoft e integraciones con APIs externas.

Abierto a trabajo remoto · [LinkedIn](https://www.linkedin.com/in/luis-erik-reyes-soleto-456856169)

## Proyectos

### Entre Todos: reparto justo de las tareas de la casa
Cada tarea tiene un peso, cada miembro una meta según su capacidad, y al cerrar el periodo se asignan las penitencias automáticamente.

- API en **NestJS** con un worker de colas (**BullMQ + Redis**) y **PostgreSQL** con row-level security, para que cada familia solo vea sus datos.
- Sesiones con refresh tokens rotativos, login con Google y límite de intentos.
- PWA en **React** con tipos generados desde el contrato OpenAPI de la API.
- Tests de punta a punta contra PostgreSQL y Redis reales en la CI, y decisiones de arquitectura documentadas (ADR).

[Ver la app](https://entre-todos-snowy.vercel.app) · [API](https://github.com/Yerireyes/entre-todos-api) · [Web](https://github.com/Yerireyes/entre-todos-web)

### Invoice Extractor: datos de facturas con IA
Subes fotos o PDF de facturas, un modelo de visión extrae los datos, los revisas junto a la imagen original y los exportas a Excel o PDF.

- API en **Python + FastAPI** que valida que los totales cuadren y permite cambiar de proveedor de IA (Gemini u Ollama).
- Las facturas no se almacenan.
- Interfaz en **React + TypeScript**.

[Ver la app](https://invoice-extractor-web-eight.vercel.app) · [API](https://github.com/Yerireyes/invoice-extractor-api) · [Web](https://github.com/Yerireyes/invoice-extractor-web)

### Caos: web de un negocio de regalos
Página en producción, con dominio propio, para un emprendimiento de regalos hechos a mano en Santa Cruz. Los pedidos llegan por WhatsApp. Está hecha con JavaScript, CSS y GSAP, sin framework, y respeta la preferencia de movimiento reducido. El código es privado.

[caoscrea.com](https://caoscrea.com)

### Blackjack Guide: probabilidades exactas por mano
Motor de cálculo en **Rust** compilado a **WebAssembly**, que corre en el navegador y muestra el valor esperado de cada jugada. Incluye una API en Axum + PostgreSQL y una interfaz en React.

[Ver la app](https://blackjack-egau.onrender.com) (puede tardar unos segundos en arrancar) · [Motor y API](https://github.com/Yerireyes/blackjack-backend) · [Web](https://github.com/Yerireyes/blackjack-frontend)

**También hice dos juegos:** [Paranoia](https://paranoia-zeta.vercel.app), para fiestas con un solo móvil, y [Deriva](https://yerireyes.github.io/deriva/), en JavaScript puro.

## Con qué trabajo

| | En el trabajo | En proyectos propios |
|---|---|---|
| **Backend** | PHP, Symfony, API Platform, C#, .NET 8 | Node.js, NestJS, Python, FastAPI, Rust |
| **Frontend** | Vue 3, Pinia, React | React, TypeScript, TanStack, Tailwind CSS |
| **Datos** | PostgreSQL, SQL Server, MariaDB | PostgreSQL, Redis |
| **Herramientas** | Docker, GitLab CI/CD, Linux | Docker, GitHub Actions, Vercel, Railway |

Uso Claude Code a diario como apoyo en el desarrollo.

---

**In English:** Full Stack Developer from Bolivia, building internal business applications with Symfony, .NET, Vue.js, React and PostgreSQL since 2023. Native Spanish, intermediate English (B1). Open to remote work.
