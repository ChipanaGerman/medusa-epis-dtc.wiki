<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CI/CD — Pipeline de Integración y Despliegue Continuo</h1>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#visi%C3%B3n-general">Visión general</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#arquitectura-del-pipeline">Arquitectura del pipeline</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#workflow-1-ci--validaci%C3%B3n-y-calidad">Workflow 1: CI — Validación y Calidad</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#workflow-2-cd--build-and-push-medusa-image">Workflow 2: CD — Build and Push Medusa Image</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#workflow-3-deploy-docs-to-github-pages">Workflow 3: Deploy Docs to GitHub Pages</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#c%C3%B3mo-se-complementan-los-tres-workflows">Cómo se complementan los tres workflows</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#despliegue-local-con-la-imagen-publicada">Despliegue local con la imagen publicada</a></li>
<li><a href="https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#c%C3%B3mo-verificar-que-el-pipeline-corri%C3%B3-bien">Cómo verificar que el pipeline corrió bien</a></li>
</ol>
<hr>
<h2>Visión general</h2>
<p>Este proyecto (<strong>medusa-epis-dtc</strong>) implementa un pipeline de <strong>CI/CD (Integración Continua / Despliegue Continuo)</strong> sobre <strong>GitHub Actions</strong>, compuesto por <strong>tres workflows</strong>:</p>

Workflow | Archivo | Propósito
-- | -- | --
CI | .github/workflows/ci.yml | Validar que el código (backend Medusa + storefront Next.js) compila, tipa correctamente y que la infraestructura Docker es válida.
CD | .github/workflows/cd.yaml | Construir la imagen Docker del proyecto y publicarla en GitHub Container Registry (GHCR) para que pueda desplegarse en cualquier máquina sin necesidad de compilarla manualmente.
Pages | .github/workflows/devops-unsa-pages.yml (o el nombre que corresponda) | Publicar la carpeta docs/ como sitio estático en GitHub Pages, sirviendo como documentación pública del proyecto.


<p>Acceso una vez levantado:</p>
<ul>
<li>Admin de Medusa: <code>http://localhost:9000/app</code></li>
<li>Storefront: <code>http://localhost:8000</code></li>
</ul>
<hr>
<h2>Cómo verificar que el pipeline corrió bien</h2>
<ol>
<li>Ir a la pestaña <strong>Actions</strong> del repositorio en GitHub.</li>
<li>Confirmar que el workflow <code>DevOps Pipeline UNSA - Hito 2</code> aparece con ✅ verde para el commit más reciente en <code>main</code>.</li>
<li>Verificar que, <strong>inmediatamente después</strong>, se disparó automáticamente una nueva ejecución de <code>CD - Build and Push Medusa Image</code> (debe aparecer como evento <code>workflow_run</code> en su historial, no como <code>push</code>).</li>
<li>Confirmar que <code>Deploy Docs to GitHub Pages</code> también corrió en verde (de forma independiente al CI/CD).</li>
<li>Si el CD fue exitoso, verificar la imagen publicada en la pestaña <strong>Packages</strong> del perfil/organización de GitHub, con el tag correspondiente al SHA del commit validado.</li>
<li>Probar el despliegue local con <code>docker compose pull &amp;&amp; docker compose up -d</code> y confirmar acceso a <code>localhost:9000/app</code> y <code>localhost:8000</code>.</li>
</ol>
<blockquote>
<p><strong>Prueba del encadenamiento:</strong> para verificar que el CD realmente espera al CI, se puede introducir intencionalmente un error de tipos en <code>apps/backend</code> y hacer push — el CI debe fallar en rojo, y el CD no debe dispararse en absoluto (no debe aparecer ninguna ejecución nueva en su historial).</p>
</blockquote>
<hr>
<p><em>Documentación generada para el Hito 2 — Curso de Ingeniería de Procesos de Software, UNSA/EPIS, 2026-A. Equipo: Baca, Chipana, Palma, Mejia, Sullca.</em></p></body></html><!--EndFragment-->
</body>
</html># CI/CD — Pipeline de Integración y Despliegue Continuo

## Índice

1. [[Visión general](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#visi%C3%B3n-general)](#visión-general)
2. [[Arquitectura del pipeline](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#arquitectura-del-pipeline)](#arquitectura-del-pipeline)
3. [[Workflow 1: CI — Validación y Calidad](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#workflow-1-ci--validaci%C3%B3n-y-calidad)](#workflow-1-ci--validación-y-calidad)
4. [[Workflow 2: CD — Build and Push Medusa Image](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#workflow-2-cd--build-and-push-medusa-image)](#workflow-2-cd--build-and-push-medusa-image)
5. [[Workflow 3: Deploy Docs to GitHub Pages](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#workflow-3-deploy-docs-to-github-pages)](#workflow-3-deploy-docs-to-github-pages)
6. [[Cómo se complementan los tres workflows](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#c%C3%B3mo-se-complementan-los-tres-workflows)](#cómo-se-complementan-los-tres-workflows)
7. [[Despliegue local con la imagen publicada](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#despliegue-local-con-la-imagen-publicada)](#despliegue-local-con-la-imagen-publicada)
8. [[Cómo verificar que el pipeline corrió bien](https://claude.ai/chat/3988b749-10e1-44f7-9cce-eb7e9b03ad69#c%C3%B3mo-verificar-que-el-pipeline-corri%C3%B3-bien)](#cómo-verificar-que-el-pipeline-corrió-bien)

---

## Visión general

Este proyecto (**medusa-epis-dtc**) implementa un pipeline de **CI/CD (Integración Continua / Despliegue Continuo)** sobre **GitHub Actions**, compuesto por **tres workflows**:

| Workflow | Archivo | Propósito |
|---|---|---|
| **CI** | `.github/workflows/ci.yml` | Validar que el código (backend Medusa + storefront Next.js) compila, tipa correctamente y que la infraestructura Docker es válida. |
| **CD** | `.github/workflows/cd.yaml` | Construir la imagen Docker del proyecto y publicarla en GitHub Container Registry (GHCR) para que pueda desplegarse en cualquier máquina sin necesidad de compilarla manualmente. |
| **Pages** | `.github/workflows/devops-unsa-pages.yml` *(o el nombre que corresponda)* | Publicar la carpeta `docs/` como sitio estático en GitHub Pages, sirviendo como documentación pública del proyecto. |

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

## Workflow 2: CD — Build and Push Medusa Image

**Archivo:** `.github/workflows/cd.yaml`
**Nombre del job:** `build-and-push`

### Propósito

Este es el workflow que materializa el **despliegue continuo**: automatiza exactamente lo que antes se hacía manualmente con:

```bash
docker build -t ghcr.io/chipanagerman/medusa-epis-2026:latest .
docker push ghcr.io/chipanagerman/medusa-epis-2026:latest
```

### Disparadores (`on`)

```yaml
on:
  workflow_run:
    workflows: ["DevOps Pipeline UNSA - Hito 2"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
```

- **`workflow_run`** — en vez de dispararse directamente por un `push`, este workflow escucha cuándo **termina** el workflow de CI (`DevOps Pipeline UNSA - Hito 2`) sobre la rama `main`. El evento se dispara tanto si el CI tuvo éxito como si falló; por eso es necesaria una condición adicional a nivel de job (ver más abajo) para filtrar y avanzar solo en caso de éxito.
- **`workflow_dispatch`** permite además dispararlo **manualmente** desde la pestaña Actions de GitHub, sin necesidad de hacer un commit — útil para forzar una nueva publicación de imagen sin cambios de código (por ejemplo, tras rotar un secreto).

### Condición de ejecución del job

```yaml
jobs:
  build-and-push:
    runs-on: ubuntu-latest
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
```

Esta línea es el corazón del encadenamiento CI → CD:

- Si el evento que disparó el workflow fue `workflow_dispatch` (ejecución manual), el job corre sin más condiciones.
- Si el evento fue `workflow_run` (el CI acaba de terminar), el job **solo corre si `conclusion == 'success'`** — es decir, si el CI pasó. Si el CI falló o fue cancelado, el job se salta automáticamente y no se publica ninguna imagen.

### Variables de entorno globales

```yaml
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: chipanagerman/medusa-epis-2026
```

Define el registro de contenedores (**GitHub Container Registry**) y el nombre completo de la imagen, reutilizados en los pasos siguientes para evitar repetición.

### Permisos (`permissions`)

```yaml
permissions:
  contents: read
  packages: write
```

GitHub Actions opera con permisos mínimos por defecto; aquí se declara explícitamente que el job necesita:
- `contents: read` — leer el código del repo.
- `packages: write` — publicar paquetes (la imagen Docker) en GHCR.

### Pasos (`steps`)

| Paso | Acción | Detalle |
|---|---|---|
| **Checkout código** | `actions/checkout@v4`, con `ref: ${{ github.event.workflow_run.head_sha \|\| github.sha }}` | Descarga exactamente el commit que el CI validó — no el último de la rama, que podría haber cambiado entre que terminó el CI y arrancó el CD. |
| **Login a GitHub Container Registry** | `docker/login-action@v3` | Autentica contra `ghcr.io` usando `github.actor` y `secrets.GITHUB_TOKEN`. |
| **Build y push de la imagen** | `docker/build-push-action@v5` | Construye la imagen usando el `Dockerfile` de la raíz del repo y la publica con **dos tags**. |

### Sobre `secrets.GITHUB_TOKEN`

Este token es **generado automáticamente por GitHub** en cada ejecución del workflow — no requiere configuración manual ni almacenar credenciales propias. Tiene scope limitado al repositorio y expira al finalizar el job, lo que lo hace seguro para este uso.

### Sobre el doble tag

```yaml
tags: |
  ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
  ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.event.workflow_run.head_sha || github.sha }}
```

Cada build publica **dos etiquetas** apuntando a la misma imagen:

- **`:latest`** — siempre apunta a la versión más reciente; es la que se usa por defecto en despliegues (`docker-compose.yml` la referencia así).
- **`:<sha-del-commit-validado-por-ci>`** — etiqueta inmutable vinculada al commit exacto que pasó el CI y generó esa imagen, permitiendo *rollback* a una versión específica si `latest` introduce una regresión:
  ```bash
  docker pull ghcr.io/chipanagerman/medusa-epis-2026:<sha>
  ```

### Visibilidad del paquete

Por defecto, los paquetes publicados en GHCR desde Actions quedan **privados**. Para que cualquier integrante del equipo (o el servidor de despliegue) pueda hacer `docker pull`/`docker compose pull` sin autenticarse:

1. Ir a GitHub → perfil → pestaña **Packages**.
2. Abrir `medusa-epis-2026`.
3. **Package settings** → **Change visibility** → **Public**.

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

    C --> C1[Login a GHCR]
    C1 --> C2[Build de imagen Docker real]
    C2 --> C3[Push con tag :latest]
    C2 --> C4[Push con tag :sha-del-commit]
    C3 --> C5[Imagen disponible para despliegue]

    D --> D1[Empaqueta carpeta docs/]
    D1 --> D2[Publica en GitHub Pages]
    D2 --> D3[Sitio público accesible]
```

El punto clave de este diseño: **el CD ya no es un workflow paralelo e independiente — es una continuación condicional del CI**. Solo el workflow de Pages se mantiene como una rama totalmente aparte del flujo, ya que documenta el proyecto sin tocar el código de la aplicación.

---

## Despliegue local con la imagen publicada

Una vez que el Workflow CD publica la imagen, cualquier integrante del equipo puede desplegar el proyecto **sin necesidad de construir la imagen localmente**, usando el `docker-compose.yml` del repositorio, apuntando a la imagen de GHCR:

```bash
docker compose pull
docker compose up -d
```

Esto descarga la imagen más reciente publicada (`:latest`) y levanta los cuatro servicios:

| Servicio | Puerto | Descripción |
|---|---|---|
| `postgres` | `5432` | Base de datos PostgreSQL 15 |
| `redis` | `6379` | Cache / event bus |
| `medusa` | `9000`, `5173` | Backend de Medusa (admin en `/app`) |
| `storefront` | `8000` | Tienda Next.js de cara al cliente |

Acceso una vez levantado:
- Admin de Medusa: `http://localhost:9000/app`
- Storefront: `http://localhost:8000`

---

## Cómo verificar que el pipeline corrió bien

1. Ir a la pestaña **Actions** del repositorio en GitHub.
2. Confirmar que el workflow `DevOps Pipeline UNSA - Hito 2` aparece con ✅ verde para el commit más reciente en `main`.
3. Verificar que, **inmediatamente después**, se disparó automáticamente una nueva ejecución de `CD - Build and Push Medusa Image` (debe aparecer como evento `workflow_run` en su historial, no como `push`).
4. Confirmar que `Deploy Docs to GitHub Pages` también corrió en verde (de forma independiente al CI/CD).
5. Si el CD fue exitoso, verificar la imagen publicada en la pestaña **Packages** del perfil/organización de GitHub, con el tag correspondiente al SHA del commit validado.
6. Probar el despliegue local con `docker compose pull && docker compose up -d` y confirmar acceso a `localhost:9000/app` y `localhost:8000`.

> **Prueba del encadenamiento:** para verificar que el CD realmente espera al CI, se puede introducir intencionalmente un error de tipos en `apps/backend` y hacer push — el CI debe fallar en rojo, y el CD no debe dispararse en absoluto (no debe aparecer ninguna ejecución nueva en su historial).

---

*Documentación generada para el Hito 2 — Curso de Ingeniería de Procesos de Software, UNSA/EPIS, 2026-A. Equipo: Baca, Chipana, Palma, Mejia, Sullca.*