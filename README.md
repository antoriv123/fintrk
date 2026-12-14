<img alt="fintrk. Tu dinero, claro." src=".github/assets/banner.png" width="100%">

**Fintrk** es una app de finanzas personales que lee el extracto que ya descargas de tu banco. La **IA** pone cada movimiento en su categoría y tú ves en una pantalla cuánto entra, cuánto sale y adónde va. Es **código abierto**: la instalas en tu servidor y tus datos se quedan en tu **PostgreSQL**.

> Llevar tus cuentas no debería ser un Excel que abandonas en febrero. Fintrk hace la parte aburrida: tú solo subes el archivo.

**[Cómo funciona](#cómo-funciona)** | **[La app](#la-app)** | **[Instalar](#instalar)** | **[Arquitectura](#arquitectura)** | **[Desplegar](docs/DEPLOY.md)**

Hecho por **[Antonio Rivero](https://github.com/antoriv123)**, builder con IA, en Rotterdam.

[![Next.js 16](https://img.shields.io/badge/Next.js-16-1A1A1A?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-1A1A1A?style=flat-square&logo=react&logoColor=white)](https://react.dev)
[![PostgreSQL 15+](https://img.shields.io/badge/PostgreSQL-15%2B-2D6A4F?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-2D6A4F?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
![OpenAI](https://img.shields.io/badge/IA-OpenAI-2D6A4F?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-instalable-2D6A4F?style=flat-square&logo=pwa&logoColor=white)
[![CI](https://img.shields.io/github/actions/workflow/status/antoriv123/fintrk/ci.yml?branch=main&style=flat-square&label=CI&labelColor=1A1A1A&color=2D6A4F)](https://github.com/antoriv123/fintrk/actions/workflows/ci.yml)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-1A1A1A?style=flat-square)](LICENSE)

## Cómo funciona

<img alt="Del extracto a tu mes, sin teclear nada: subes el extracto, la IA lo categoriza y ves tu mes en una pantalla" src=".github/assets/como-funciona.png" width="100%">

1. **Subes el extracto.** El PDF, CSV o Excel que ya descargas de tu banco. Detecta el banco y el formato solo, entre más de 100 bancos.
2. **La IA lo categoriza.** Cada movimiento va a su categoría. Lo que se repite se guarda como regla y la próxima vez no hace falta la IA. También puedes crear tus reglas.
3. **Ves tu mes.** Cuánto entra, cuánto sale y adónde va, por categorías y comparado con otros meses.

Fintrk nunca se conecta a tu banco ni te pide claves. Solo lee el archivo que tú le das.

## La app

<img alt="Cinco pantallas de fintrk: escáner de tickets, importar extracto, el mes por categorías, consejos de la semana y racha diaria" src=".github/assets/app.png" width="100%">

| Pantalla | Qué hace |
|---|---|
| **1. Tickets** | Haz foto al ticket y la IA saca comercio, importe y categoría |
| **2. Extractos** | Sube el archivo del banco, revisa los movimientos detectados y confírmalos |
| **3. Tu mes** | Gasto total y reparto por categorías |
| **4. Consejos** | Suscripciones que no usas, días en los que gastas más, cuánto ahorras si sigues el ritmo |
| **5. Racha diaria** | Un toque al día para mantener tus cuentas al día |

Además: varias cuentas con transferencias entre ellas, presupuestos por sobres, gastos fijos detectados, metas de ahorro, patrimonio neto y cartera de inversión con precios de Yahoo Finance. En el móvil se instala como app (PWA).

## Instalar

<img alt="Cuatro pasos: instalar dependencias, configurar el entorno, cargar el esquema en PostgreSQL y arrancar" src=".github/assets/instalar.png" width="100%">

Necesitas **Bun o Node**, un **PostgreSQL 15+** (Neon o el tuyo) y una **clave de OpenAI**.

```bash
bun install                                   # o: npm install
cp .env.example .env.local                    # rellena los valores de la tabla de abajo
psql "$DATABASE_URL" < src/lib/schema.sql     # crea las tablas
bun run dev                                   # abre http://localhost:3000 y registra el primer usuario
```

| Comando | Qué hace |
|---|---|
| `bun run dev` | Arranca la app en http://localhost:3000 |
| `bun run test` | Tests unitarios con Vitest |
| `bun run test:e2e` | Tests de punta a punta con Playwright |
| `bun run typecheck` | Comprueba los tipos (`tsc --noEmit`) |
| `bun run lint` | Revisa el código con ESLint |

### Configuración

La lista completa está en [`.env.example`](.env.example). Lo mínimo:

| Variable | Para qué sirve |
|---|---|
| `DATABASE_URL` | Conexión a PostgreSQL |
| `JWT_SECRET` | Firma de las sesiones (32 bytes aleatorios o más) |
| `CRON_SECRET` | Clave que usan las tareas programadas en `/api/cron/*` |
| `OPENAI_API_KEY` | Categorización con IA y lectura de extractos y tickets |
| `NEXT_PUBLIC_OWNER_NAME` | Responsable de los datos, sale en `/privacy` y `/terms` |
| `NEXT_PUBLIC_OWNER_LOCATION` | Jurisdicción de los términos |
| `NEXT_PUBLIC_OWNER_EMAIL` | Contacto de privacidad |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | Contacto de soporte |
| `NEXT_PUBLIC_APP_URL` | Dirección pública de la app, para metadatos y enlaces de email |

## Arquitectura

<img alt="Tu móvil habla con la app Next.js 16 en tu servidor, que guarda todo en tu PostgreSQL y usa OpenAI, Yahoo Finance y, si quieres, Resend" src=".github/assets/arquitectura.png" width="100%">

<details>
<summary>Lo mismo, como diagrama Mermaid</summary>

```mermaid
flowchart LR
  movil["Tu móvil<br/>PWA o navegador"]
  subgraph servidor["Tu servidor"]
    app["App Next.js 16<br/>pantallas, API y cron"]
    db[("PostgreSQL 15+<br/>src/lib/schema.sql")]
  end
  openai["OpenAI<br/>categoriza y lee extractos"]
  yahoo["Yahoo Finance<br/>precios de la cartera"]
  resend["Resend<br/>emails, opcional"]
  movil --> app
  app --> db
  app --> openai
  app --> yahoo
  app -.-> resend
```

</details>

| Pieza | Qué hace |
|---|---|
| Pantallas ([`src/app/`](src/app/)) | Next.js 16 con App Router y React 19, Tailwind 4, Radix y shadcn |
| API ([`src/app/api/`](src/app/api/)) | Importar, categorizar, cuentas, presupuestos, metas, inversiones y consejos |
| Lectores de extractos ([`src/lib/`](src/lib/)) | `csv-parser`, `excel-parser` y `pdf-parser`, con detección del banco |
| Base de datos ([`src/lib/schema.sql`](src/lib/schema.sql)) | Un solo archivo, unas 24 tablas, SQL directo sin Prisma. Por qué: [`docs/SCHEMA.md`](docs/SCHEMA.md) |
| Tareas programadas ([`src/app/api/cron/`](src/app/api/cron/)) | Recordatorio de racha, resumen semanal, reactivación y limpieza. Con Vercel Cron vía [`vercel.json`](vercel.json); en otro servidor, llama a `/api/cron/*` con `CRON_SECRET` |
| App instalable ([`src/app/sw.ts`](src/app/sw.ts)) | Service worker con Serwist |
| Acceso | bcrypt + JWT en cookies HTTP-only |

## Privacidad

- **Tus datos son tuyos.** Viven en tu base de datos, en tu servidor. No hay nube de Fintrk.
- **Sin conexión al banco.** No pide usuario ni contraseña de tu banco. Tú subes el archivo.
- **Solo lo necesario.** Del extracto se guarda fecha, concepto e importe.
- **La IA ve lo justo.** Para categorizar se envían los conceptos a OpenAI con tu propia clave.

Antes de publicar un fork, lee [`docs/PUBLIC_REPO_SAFETY.md`](docs/PUBLIC_REPO_SAFETY.md): nada de extractos, capturas con datos reales ni claves en el repo.

## Desplegar, contribuir y licencia

- **Desplegar:** la guía para Vercel + Neon está en [`docs/DEPLOY.md`](docs/DEPLOY.md).
- **Contribuir:** issues y PRs bienvenidos. Antes, lee [`CONTRIBUTING.md`](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md).
- **Seguridad:** si encuentras una vulnerabilidad, sigue [`SECURITY.md`](SECURITY.md) y no abras un issue público.
- **Licencia:** MIT. Ver [`LICENSE`](LICENSE).

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <img src=".github/assets/logo-light.png" alt="fintrk" width="120">
  </picture>
  <br>
  <sub>Tu dinero, claro.</sub>
</p>
