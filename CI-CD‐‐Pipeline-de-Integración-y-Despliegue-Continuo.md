# CI/CD — Pipeline de Integración y Despliegue Continuo

## Índice

1. [Visión general](#visión-general)
2. [Arquitectura del pipeline](#arquitectura-del-pipeline)
3. [Workflow 1: CI — Validación y Calidad](#workflow-1-ci--validación-y-calidad)
4. [Workflow 2: CD — Build and Push Medusa Image](#workflow-2-cd--build-and-push-medusa-image)
5. [Workflow 3: Deploy Docs to GitHub Pages](#workflow-3-deploy-docs-to-github-pages)
6. [Cómo se complementan los tres workflows](#cómo-se-complementan-los-tres-workflows)
7. [Despliegue local con la imagen publicada](#despliegue-local-con-la-imagen-publicada)
8. [Cómo verificar que el pipeline corrió bien](#cómo-verificar-que-el-pipeline-corrió-bien)

---

## Visión general

Este proyecto (**medusa-epis-dtc**) implementa un pipeline de **CI/CD (Integración Continua / Despliegue Continuo)** sobre **GitHub Actions**, compuesto por **tres workflows**:

| Workflow | Archivo | Propósito |
|---|---|---|
| **CI** | `.github/workflows/ci.yml` | Validar que el código (backend Medusa + storefront Next.js) compila, tipa correctamente y que la infraestructura Docker es válida. |
| **CD** | `.github/workflows/cd.yml` | Conectarse por SSH al Droplet de producción y desplegar el código validado, reconstruyendo los contenedores Docker en el propio servidor. |
| **Pages** | `.github/workflows/deploy-docs.yml` | Publicar la carpeta `docs/` como sitio estático en GitHub Pages, sirviendo como documentación pública del proyecto. |

A diferencia de una primera versión del pipeline donde los tres workflows corrían en paralelo sin relación entre sí, **el CD ahora depende explícitamente del resultado del CI**: solo se ejecuta si el workflow de validación terminó exitosamente. Esto sigue la práctica recomendada por la documentación oficial de GitHub Actions, que desaconseja publicar artefactos (en este caso, una imagen Docker) sin haber validado primero que el código pasa sus controles de calidad.

El workflow de **Pages** sigue siendo independiente, ya que solo publica documentación estática y no depende del estado del código de la aplicación.

```
push a main
   └─ CI corre primero
        ├─ ✅ Si pasa → dispara automáticamente el CD → build + push de la imagen a GHCR
        └─ ❌ Si falla → el CD nunca se ejecuta, no se publica ninguna imagen

push a main (en paralelo, sin relación con el CI)
   └─ Pages → publica docs/ en GitHub Pages
```

---

## Arquitectura del pipeline

El proyecto es un **monorepo pnpm** gestionado con **Turborepo**, con dos aplicaciones principales:

- `apps/backend` — Backend headless de e-commerce construido sobre **Medusa v2** (Node.js + TypeScript).
- `apps/storefront` — Storefront (tienda visible al cliente) construido con **Next.js 15**.

Ambas aplicaciones comparten dependencias gestionadas por **pnpm workspaces**, y se empaquetan en una única imagen Docker basada en `node:20-alpine`, definida en el `Dockerfile` raíz del proyecto.

El pipeline de CI/CD existe para garantizar que:

1. Ningún cambio que rompa el build o el tipado llegue a `main` sin ser detectado.
2. **Solo se publique una imagen Docker nueva si el código que la origina pasó todas las validaciones de calidad** — evitando que una imagen rota llegue a GHCR.
3. La documentación del proyecto se mantenga publicada y accesible sin pasos manuales.

---

## Workflow 1: CI — Validación y Calidad

**Archivo:** `.github/workflows/ci.yml`
**Nombre del workflow:** `DevOps Pipeline UNSA - Hito 2`
**Nombre del job:** `Validacion-y-Calidad`

> El nombre exacto del workflow (`DevOps Pipeline UNSA - Hito 2`) es importante: el Workflow CD lo referencia textualmente para saber a cuál escuchar. Si se renombra este workflow, también debe actualizarse la referencia en `cd.yaml`.

### Disparadores (`on`)

```yaml
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
```

Corre en:
- Cada `push` a `main` o `develop`.
- Cada `pull request` dirigido hacia `main`.

Esto significa que, incluso antes de mergear una rama de feature a `main`, el equipo (Baca, Chipana, Palma, Mejia, Sullca) puede ver si el Pull Request rompe algo, directamente en la interfaz de GitHub.

### Servicios levantados (`services`)

El job levanta dos **contenedores de servicio** efímeros, disponibles solo durante la ejecución del workflow:

```yaml
services:
  postgres:
    image: postgres:15-alpine
    env:
      POSTGRES_DB: medusa
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - 5432:5432
    options: >-
      --health-cmd "pg_isready -U postgres"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5

  redis:
    image: redis:7-alpine
    ports:
      - 6379:6379
    options: >-
      --health-cmd "redis-cli ping"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

- **PostgreSQL 15** — necesario porque Medusa requiere una base de datos real para ejecutar migraciones (`medusa db:migrate`), no basta con mockearla.
- **Redis 7** — Medusa lo usa como event bus / cache en producción; se incluye para que el entorno de CI se parezca lo más posible al de ejecución real.
- Ambos servicios incluyen **healthchecks** (`--health-cmd`) para que GitHub Actions espere a que estén realmente listos antes de avanzar a los pasos siguientes, evitando errores de conexión por arranque en frío.

### Variables de entorno (`env`)

```yaml
env:
  FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true
  NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY: pk_test_val_123
  NEXT_PUBLIC_MEDUSA_BACKEND_URL: http://localhost:9000
  DATABASE_URL: postgres://postgres:postgres@localhost:5432/medusa
  REDIS_URL: redis://localhost:6379
  MEDUSA_ADMIN_ONBOARDING_TYPE: default
  NEXT_DISABLE_ESLINT: 1
  JWT_SECRET: test_jwt_secret
  COOKIE_SECRET: test_cookie_secret
```

Estas variables **no son secretas** (son valores de prueba, sin riesgo si se exponen) y configuran el entorno para que el backend y el storefront puedan compilar y conectarse a los servicios efímeros (`postgres`/`redis`) levantados arriba.

> ⚠️ **Importante:** estas credenciales (`postgres/postgres`, `test_jwt_secret`, etc.) son válidas únicamente dentro del entorno aislado de CI. **Nunca** deben usarse en un entorno de producción real.

### Pasos (`steps`)

| Paso | Acción | Qué valida |
|---|---|---|
| **Checkout Código** | `actions/checkout@v4` | Descarga el código del commit/PR actual al runner. |
| **Instalar pnpm** | `pnpm/action-setup@v3` (v10) | Prepara el gestor de paquetes usado por el monorepo. |
| **Configurar Node.js 22** | `actions/setup-node@v4`, con cache de pnpm | Prepara el runtime de Node, con cache de dependencias para acelerar runs futuros. |
| **Instalar Dependencias** | `pnpm install --frozen-lockfile` | Instala exactamente las versiones fijadas en `pnpm-lock.yaml` — si el lockfile está desincronizado del `package.json`, este paso falla, detectando el problema temprano. |
| **Lint Backend (Type Check)** | `pnpm exec tsc --noEmit` en `apps/backend` | Verifica que el código TypeScript del backend no tenga errores de tipos, sin generar archivos compilados. |
| **Compilar Backend (Medusa v2)** | `pnpm build` en `apps/backend` | Ejecuta el build real de Medusa (`medusa build`), confirmando que el backend compila de extremo a extremo. |
| **Ejecutar Migraciones (Backend)** | `pnpm medusa db:migrate` en `apps/backend` | Aplica el esquema de base de datos contra el Postgres efímero del job, validando que las migraciones son correctas y aplicables. |
| **Validar Frontend (Storefront - Type Check)** | `pnpm exec tsc --noEmit` en `apps/storefront` | Igual que el backend, pero para el código Next.js del storefront. |
| **Verificar Infraestructura Docker** | `docker build -t medusa-epis-test .` | Construye la imagen Docker completa del proyecto como prueba — si el `Dockerfile` está roto, este paso lo revela. |

### Qué pasa si un paso falla

GitHub Actions ejecuta los pasos **secuencialmente**; si cualquiera falla, el job se marca en rojo (❌) y los pasos siguientes no se ejecutan. Esto aparece visualmente en:

- La pestaña **Actions** del repositorio.
- El checks de cada **Pull Request**, bloqueando visualmente (aunque no automáticamente, salvo que se configure *branch protection*) la confianza para mergear código roto.
- **Adicionalmente, ahora un CI fallido detiene también la cadena de despliegue**: como el Workflow CD depende de que este workflow concluya con éxito, un fallo aquí impide que se publique una imagen nueva en GHCR.

### Nota sobre pruebas unitarias

En el estado actual del proyecto (Hito 2), las carpetas `apps/backend/src/modules` y `apps/backend/src/workflows` —destinadas a lógica de dominio propia— están vacías, heredadas del starter oficial de Medusa. Por esta razón, el pipeline **no incluye pruebas unitarias ni de integración** todavía: forzar tests sobre código placeholder no aportaría valor real de calidad. La validación de "backend" se logra en este hito mediante **type-checking estricto**, **build real** y **migraciones contra una base de datos real**, que sí detectan errores estructurales genuinos. Está prevista la incorporación de pruebas unitarias (`pnpm test:unit`, ya configurado vía Jest en `jest.config.js`) en cuanto se implemente lógica de negocio propia (cálculo de precios, validación de SKUs, reglas de inventario, etc.).

---

## Workflow 2: CD — Deploy a Droplet

**Archivo:** `.github/workflows/cd.yml`
**Nombre del job:** `deploy`

### Propósito

Este es el workflow que materializa el **despliegue continuo real**: se conecta por SSH al servidor de producción (un Droplet de DigitalOcean) y actualiza la aplicación en vivo, automatizando lo que antes se hacía manualmente:

```bash
ssh root@<ip-del-droplet>
cd ~/medusa-epis-dtc
git pull origin main
docker compose up -d --build
```

A diferencia de un enfoque basado en registry (build + push de imagen a un Container Registry), este pipeline usa un **despliegue directo por SSH**: el servidor mantiene su propia copia del repositorio, y el CD simplemente le indica que actualice su código y reconstruya sus contenedores localmente con Docker Compose. Se eligió este enfoque por ser más simple de operar y depurar en un entorno académico con un solo servidor de destino, evitando la complejidad adicional de gestionar autenticación de un registry de imágenes en producción.

### Disparadores (`on`)

```yaml
on:
  workflow_run:
    workflows: ["DevOps Pipeline UNSA - Hito 2"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
```

- **`workflow_run`** — se dispara cuando **termina** el workflow de CI (`DevOps Pipeline UNSA - Hito 2`) sobre la rama `main`, sea cual sea el resultado; por eso se filtra con una condición a nivel de job (ver abajo).
- **`workflow_dispatch`** permite dispararlo manualmente desde la pestaña Actions, útil para forzar un redeploy sin necesidad de un commit nuevo.

### Condición de ejecución del job

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
```

Igual que en el diseño anterior, esta condición es el corazón del encadenamiento CI → CD: el despliegue **solo ocurre si el CI pasó exitosamente** (o si se disparó manualmente). Si el CI falla, este job se salta por completo y el servidor de producción nunca recibe código no validado.

### Paso único: Deploy por SSH

```yaml
steps:
  - name: Deploy por SSH al Droplet
    uses: appleboy/ssh-action@v1.0.3
    with:
      host: ${{ secrets.DROPLET_HOST }}
      username: ${{ secrets.DROPLET_USER }}
      key: ${{ secrets.DROPLET_SSH_KEY }}
      script: |
        cd ~/medusa-epis-dtc
        git pull origin main
        docker compose up -d --build
```

Se utiliza la action de terceros `appleboy/ssh-action`, que abre una conexión SSH autenticada por llave (no por contraseña) hacia el servidor, y ejecuta un script remoto de tres comandos:

1. `cd ~/medusa-epis-dtc` — entra a la carpeta del proyecto ya clonado en el servidor.
2. `git pull origin main` — trae el código más reciente validado por el CI.
3. `docker compose up -d --build` — reconstruye las imágenes locales con el código actualizado y reinicia los contenedores (`postgres`, `redis`, `medusa`, `storefront`) en modo *detached*.

### Sobre los GitHub Secrets utilizados

| Secret | Contenido | Por qué es secreto |
|---|---|---|
| `DROPLET_HOST` | IP pública del Droplet de DigitalOcean | Aunque no es crítico, se evita exponerlo en el código fuente. |
| `DROPLET_USER` | Usuario del sistema (`root`) | Buena práctica evitar hardcodear credenciales de acceso. |
| `DROPLET_SSH_KEY` | Llave privada SSH (formato OpenSSH), generada exclusivamente para este pipeline | Es la credencial real de acceso al servidor — su exposición permitiría a cualquiera tomar control total del Droplet. |

La llave SSH usada por GitHub Actions es **distinta** a la llave personal del desarrollador — se generó una llave dedicada solo para el pipeline (`~/.ssh/github_actions_deploy` en el servidor), siguiendo el principio de menor privilegio: si esta llave se filtrara, se puede revocar sin afectar el acceso personal del equipo al servidor.

### Diferencia clave con un enfoque de registry (GHCR)

| Aspecto | Deploy por SSH (actual) | Build + Push a GHCR (descartado) |
|---|---|---|
| Dónde se construye la imagen | En el propio servidor de producción | En el runner de GitHub Actions |
| Requiere autenticación de registry | No | Sí (login a `ghcr.io`) |
| Rollback a una versión anterior | Vía `git checkout <commit>` en el servidor | Vía `docker pull <imagen>:<sha>` |
| Complejidad de configuración | Baja (solo SSH) | Media (credenciales de registry + visibilidad del paquete) |
| Recomendado para | Un solo servidor de destino, entorno académico | Múltiples servidores/entornos, escalado horizontal |

Se optó por SSH tras identificar que el enfoque de build-in-CI generaba fallos de compilación del storefront (Next.js) por dependencias de red no disponibles en tiempo de build (`ECONNREFUSED` al intentar pre-renderizar páginas que consultan al backend), un problema que no ocurre al construir directamente en el servidor, donde backend y storefront están disponibles en la misma red Docker.
---

## Workflow 3: Deploy Docs to GitHub Pages

**Archivo:** `.github/workflows/deploy-docs.yml` *(nombre referencial)*
**Nombre del job:** `deploy`

### Propósito

Publica el contenido de la carpeta `docs/` del repositorio como un sitio estático en **GitHub Pages**, sirviendo de documentación pública/portafolio del proyecto (diagramas, reportes, especificaciones).

### Disparador

```yaml
on:
  push:
    branches: [ main ]
```

Corre únicamente en push a `main` — no en pull requests ni en `develop`, ya que solo tiene sentido publicar documentación de la rama estable. A diferencia del CD, este workflow **no depende del CI**, porque no construye ni valida código de la aplicación — solo sirve archivos estáticos ya existentes en el repo.

### Permisos

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

`pages: write` e `id-token: write` son requeridos específicamente por las actions oficiales de despliegue a GitHub Pages (`actions/deploy-pages`), que usan autenticación OIDC en vez de tokens tradicionales.

### Pasos

| Paso | Acción | Detalle |
|---|---|---|
| **Checkout** | `actions/checkout@v4` | Descarga el código. |
| **Setup Pages** | `actions/configure-pages@v4` | Configura el entorno de GitHub Pages para el repositorio. |
| **Upload artifact** | `actions/upload-pages-artifact@v3`, con `path: './docs'` | Empaqueta el contenido de `docs/` como artefacto desplegable. |
| **Deploy to GitHub Pages** | `actions/deploy-pages@v4` | Publica el artefacto, generando una URL pública accesible. |

---

## Cómo se complementan los tres workflows

```mermaid
flowchart TD
    A[git push a main] --> B[Workflow CI]
    A --> D[Workflow Pages]

    B --> B1[Instala dependencias]
    B1 --> B2[Type-check backend y storefront]
    B2 --> B3[Build de Medusa]
    B3 --> B4[Migraciones contra Postgres real]
    B4 --> B5[Build de imagen Docker de prueba]
    B5 --> B6{¿Todo pasó?}
    B6 -->|Sí| B7[✅ CI exitoso]
    B6 -->|No| B8[❌ CI falla, se notifica]

    B7 -->|workflow_run: completed + success| C[Workflow CD se dispara]
    B8 -.->|workflow_run: completed + failure| X[CD NO se ejecuta]

    C --> C1[Conexión SSH al Droplet]
    C1 --> C2[git pull origin main]
    C2 --> C3[docker compose up -d --build]
    C3 --> C4[Servidor actualizado en producción]

    D --> D1[Empaqueta carpeta docs/]
    D1 --> D2[Publica en GitHub Pages]
    D2 --> D3[Sitio público accesible]
```

El punto clave de este diseño: **el CD ya no es un workflow paralelo e independiente — es una continuación condicional del CI**. Solo el workflow de Pages se mantiene como una rama totalmente aparte del flujo, ya que documenta el proyecto sin tocar el código de la aplicación.

---

## Arquitectura de despliegue en producción

El proyecto está desplegado en un **Droplet de DigitalOcean** (Ubuntu 24.04, 4GB RAM), obtenido mediante el crédito educativo del GitHub Student Developer Pack. El servidor mantiene una copia clonada del repositorio y ejecuta los cuatro servicios definidos en `docker-compose.yml` directamente con Docker Compose, sin depender de un registry externo de imágenes.

| Servicio | Puerto expuesto | Descripción |
|---|---|---|
| `postgres` | Interno únicamente (red Docker) | Base de datos PostgreSQL 15 |
| `redis` | Interno únicamente (red Docker) | Cache / event bus |
| `medusa` | `9000` | Backend de Medusa (admin en `/app`) |
| `storefront` | `8000` | Tienda Next.js de cara al cliente |

> **Nota de seguridad:** en una iteración inicial del despliegue, los puertos de `postgres` (5432) y `redis` (6379) estaban mapeados públicamente en `docker-compose.yml`. Un escaneo automatizado de DigitalOcean (en colaboración con Shadowserver Foundation) detectó esta exposición y se corrigió eliminando el mapeo de puertos públicos para ambos servicios, dejándolos accesibles únicamente dentro de la red interna de Docker (`medusa_network_epis`). Este es un caso conocido donde Docker modifica las reglas de `iptables` directamente, **evadiendo el firewall del sistema operativo (`ufw`)** — por lo que la única mitigación efectiva es no exponer el puerto en el propio `docker-compose.yml`.

Acceso público:
- Admin de Medusa: `http://142.93.14.166:9000/app`
- Storefront: `http://http://142.93.14.166/:8000`

---

## Cómo verificar que el pipeline corrió bien

1. Ir a la pestaña **Actions** del repositorio en GitHub.
2. Confirmar que el workflow `DevOps Pipeline UNSA - Hito 2` aparece con ✅ verde para el commit más reciente en `main`.
3. Verificar que, **inmediatamente después**, se disparó automáticamente una nueva ejecución de `CD - Deploy a Droplet` (debe aparecer como evento `workflow_run` en su historial, no como `push`).
4. Confirmar que `Deploy Docs to GitHub Pages` también corrió en verde (de forma independiente al CI/CD).
5. Si el CD fue exitoso, verificar en el propio servidor (`docker compose ps`) que los contenedores se recrearon recientemente (columna `CREATED`), y probar el acceso público a `http://<ip-del-droplet>:9000/app` y `http://<ip-del-droplet>:8000`.
6. Probar el despliegue local con `docker compose pull && docker compose up -d` y confirmar acceso a `localhost:9000/app` y `localhost:8000`.

> **Prueba del encadenamiento:** para verificar que el CD realmente espera al CI, se puede introducir intencionalmente un error de tipos en `apps/backend` y hacer push — el CI debe fallar en rojo, y el CD no debe dispararse en absoluto (no debe aparecer ninguna ejecución nueva en su historial).

---

*Documentación generada para el Hito 2 — Curso de Ingeniería de Procesos de Software, UNSA/EPIS, 2026-A. Equipo: Baca, Chipana, Palma, Mejia, Sullca.*
