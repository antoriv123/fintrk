<p align="center">
  <img src=".github/assets/banner.png" alt="fintrk. Tu dinero, claro. Sube el extracto de tu banco y la IA categoriza cada movimiento." width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-2D6A4F?style=flat-square&labelColor=1A1A1A" alt="Licencia MIT"></a>
  <a href="https://github.com/antoriv123/fintrk/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/antoriv123/fintrk/ci.yml?branch=main&style=flat-square&label=CI&labelColor=1A1A1A" alt="CI"></a>
  <img src="https://img.shields.io/badge/Next.js-16-2D6A4F?style=flat-square&labelColor=1A1A1A" alt="Next.js 16">
  <img src="https://img.shields.io/badge/PostgreSQL-15+-2D6A4F?style=flat-square&labelColor=1A1A1A" alt="PostgreSQL 15+">
  <img src="https://img.shields.io/badge/TypeScript-5-2D6A4F?style=flat-square&labelColor=1A1A1A" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/self--hosted-tu%20servidor-2D6A4F?style=flat-square&labelColor=1A1A1A" alt="Self-hosted">
</p>

<p align="center">
  <a href="#cómo-funciona"><b>Cómo funciona</b></a> ·
  <a href="#instalar"><b>Instalar</b></a> ·
  <a href="#privacidad"><b>Privacidad</b></a> ·
  <a href="#stack"><b>Stack</b></a> ·
  <a href="docs/DEPLOY.md"><b>Desplegar</b></a>
</p>

<br>

**Llevar tus cuentas no debería ser un Excel que abandonas en febrero.** Fintrk lee el extracto que ya descargas de tu banco, la IA pone cada gasto en su categoría y tú ves en una pantalla cuánto entra, cuánto sale y adónde va. Lo instalas en tu servidor: tus datos se quedan en tu Postgres.

<p align="center">
  <img src=".github/assets/gallery.png" alt="Tres pantallas de fintrk: escáner de tickets con IA, gastos del mes categorizados y consejos de la semana" width="100%">
</p>

## Qué hace

| Función | Detalle |
| --- | --- |
| **Importa cualquier extracto** | PDF, CSV o Excel de más de 100 bancos, con detección automática del formato. |
| **Categoriza con IA** | Cada movimiento va a su categoría sin tocar nada. Lo que se repite se guarda como regla, y puedes crear las tuyas. |
| **Escanea tickets** | Haz foto al ticket y la IA saca comercio, importe y categoría. |
| **Te da consejos con números** | Suscripciones que no usas, días en los que gastas más, cuánto ahorras si sigues el ritmo. |
| **Varias cuentas** | Corriente, ahorro, efectivo e inversión, con transferencias entre ellas. |
| **Presupuestos y metas** | Sobres por categoría, gastos fijos detectados, metas de ahorro y patrimonio neto. |
| **Cartera de inversión** | Acciones con precios de Yahoo Finance. |
| **Funciona como app** | PWA instalable en el móvil, con la base de la app disponible sin conexión. |

## Cómo funciona

1. **Descargas el extracto** desde la web o la app de tu banco, como haces siempre.
2. **Lo subes a Fintrk.** Detecta el banco y el formato, y lee fecha, concepto e importe.
3. **La IA categoriza** cada movimiento y te enseña el mes entero en una pantalla.

Fintrk nunca se conecta a tu banco ni te pide claves. Solo lee el archivo que tú le das.

## Instalar

```bash
# 1. Instala las dependencias
bun install   # o: npm install

# 2. Configura el entorno
cp .env.example .env.local
# Rellena .env.local con los valores de la tabla de abajo.

# 3. Crea una base de datos PostgreSQL 15+ (Neon o la tuya) y carga el esquema
psql "$DATABASE_URL" < src/lib/schema.sql

# 4. Arranca
bun run dev
```

Abre [http://localhost:3000](http://localhost:3000) y registra el primer usuario.

### Variables de entorno

La lista completa está en [`.env.example`](.env.example). Lo mínimo:

| Variable | Para qué sirve |
| --- | --- |
| `DATABASE_URL` | Conexión a PostgreSQL |
| `JWT_SECRET` | Firma de las sesiones (32 bytes aleatorios o más) |
| `CRON_SECRET` | Clave que usan las tareas programadas en `/api/cron/*` |
| `OPENAI_API_KEY` | Categorización con IA y lectura de extractos |
| `NEXT_PUBLIC_OWNER_NAME` | Responsable de los datos, sale en `/privacy` y `/terms` |
| `NEXT_PUBLIC_OWNER_LOCATION` | Jurisdicción de los términos |
| `NEXT_PUBLIC_OWNER_EMAIL` | Contacto de privacidad |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | Contacto de soporte |
| `NEXT_PUBLIC_APP_URL` | Dirección pública de la app, para metadatos y enlaces de email |

## Privacidad

- **Tus datos son tuyos.** Viven en tu base de datos, en tu servidor. No hay nube de Fintrk.
- **Sin conexión al banco.** No pide usuario ni contraseña de tu banco. Tú subes el archivo.
- **Solo lo necesario.** Del extracto se guarda fecha, concepto e importe.
- **La IA ve lo justo.** Para categorizar se envían los conceptos a OpenAI con tu propia clave.

Antes de publicar un fork, lee [`docs/PUBLIC_REPO_SAFETY.md`](docs/PUBLIC_REPO_SAFETY.md): nada de extractos, capturas con datos reales ni claves en el repo.

## Stack

| Capa | Tecnología |
| --- | --- |
| Framework | Next.js 16 (App Router) + React 19 |
| Base de datos | PostgreSQL con `@neondatabase/serverless` (SQL directo, sin Prisma) |
| Acceso | bcrypt + JWT en cookies HTTP-only |
| IA | OpenAI (texto y visión) |
| Email | Resend (opcional) |
| Estilos | Tailwind 4 + Radix + shadcn |
| Tests | Vitest (unitarios) + Playwright (de punta a punta) |
| PWA | Serwist |
| Hosting | Vercel recomendado, o cualquier servidor con Node |

El esquema está en un solo archivo, [`src/lib/schema.sql`](src/lib/schema.sql) (unas 24 tablas). Por qué SQL directo y qué hace cada tabla: [`docs/SCHEMA.md`](docs/SCHEMA.md).

## Tests

```bash
bun run test          # tests unitarios con vitest
bun run test:e2e      # de punta a punta con playwright
bun run typecheck     # tsc --noEmit
bun run lint          # eslint
```

## Desplegar

La guía para Vercel + Neon está en [`docs/DEPLOY.md`](docs/DEPLOY.md).

## Contribuir

Issues y PRs bienvenidos. Antes de abrir un PR, lee [`CONTRIBUTING.md`](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md).

Si encuentras una vulnerabilidad, sigue [`SECURITY.md`](SECURITY.md) y no abras un issue público.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <img src=".github/assets/logo-light.png" alt="fintrk" width="120">
  </picture>
  <br>
  <sub>Tu dinero, claro. Hecho por <a href="https://github.com/antoriv123">Antonio Rivero</a>.</sub>
</p>
