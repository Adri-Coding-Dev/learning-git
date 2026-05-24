# 11 · Git a Escala: Monorepos y Repositorios Grandes

## El problema de escala en Git

Git fue diseñado para el kernel de Linux: un proyecto grande pero gestionable. A escala de Google, Meta o Microsoft, surgen problemas que requieren soluciones específicas:

- Repositorios con millones de ficheros y decenas de gigabytes
- Miles de desarrolladores trabajando simultáneamente
- Historial de 10-20 años con millones de commits
- CI/CD que necesita clonar rápidamente sin descargar todo

---

## Monorepos: ventajas y costes

Un monorepo es un único repositorio Git que contiene múltiples proyectos, servicios o paquetes.

### Estructura típica

```
monorepo/
├── services/
│   ├── auth-service/
│   ├── payment-service/
│   ├── notification-service/
│   └── user-service/
├── libraries/
│   ├── common-utils/
│   ├── database-clients/
│   └── api-contracts/
├── frontend/
│   ├── web-app/
│   └── mobile-app/
├── infrastructure/
│   ├── terraform/
│   └── kubernetes/
└── tools/
    └── build-system/
```

### Ventajas del monorepo

**Visibilidad cross-team:** Un cambio en `libraries/api-contracts` que rompe `services/payment-service` es visible inmediatamente. En un multi-repo, este problema emerge tardíamente.

**Refactoring atómico:** Renombrar una función que se usa en 5 servicios es un solo PR en un monorepo. En multi-repo, son 5 PRs que deben coordinarse.

**Reutilización sin pain de versiones:** No hay "¿qué versión de common-utils usa payment-service?". Todos usan el código de main.

**CI/CD unificado:** Un commit en main puede desplegar todos los servicios afectados en el orden correcto.

### Costes del monorepo

**Performance de Git:** `git status`, `git add .`, `git log` se vuelven lentos con millones de ficheros.

**CI/CD naive es caro:** Sin optimización, cada commit ejecuta tests de todos los servicios aunque solo haya cambiado uno.

**Gestión de acceso:** Git no tiene control de acceso a nivel de subdirectorio (CODEOWNERS es recomendación, no enforcement).

---

## Shallow clone: clonar sin toda la historia

Para CI/CD, raramente necesitas el historial completo. Un shallow clone descarga solo los N commits más recientes.

```bash
# Clonar solo el último commit (máxima velocidad)
$ git clone --depth=1 https://github.com/empresa/monorepo.git

# Clonar los últimos 50 commits (útil para git bisect)
$ git clone --depth=50 https://github.com/empresa/monorepo.git

# Clonar una sola rama (no descarga otras ramas)
$ git clone --single-branch --branch main https://github.com/empresa/monorepo.git

# Combinación típica en CI:
$ git clone --depth=1 --single-branch --branch main https://github.com/empresa/monorepo.git

# Si luego necesitas más historia:
$ git fetch --unshallow
```

En GitHub Actions, `actions/checkout` hace shallow clone por defecto:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0   # 0 = historial completo (para semantic-release, git blame, etc.)
    # fetch-depth: 1 es el default (shallow)
```

---

## Sparse checkout: clonar solo parte del árbol

Sparse checkout permite tener solo un subconjunto del árbol de trabajo en el disco. Crítico para monorepos donde un desarrollador solo necesita 1 de los 50 servicios.

```bash
# Método moderno (Git >= 2.25)
$ git clone --filter=blob:none --sparse https://github.com/empresa/monorepo.git
$ cd monorepo

# Activar sparse checkout
$ git sparse-checkout init --cone

# Especificar qué directorios quieres
$ git sparse-checkout set services/payment-service libraries/common-utils

# Verificar qué está en el working directory
$ ls
services/  libraries/
# Solo esos dos directorios. El resto no está en disco.

# Añadir más directorios después
$ git sparse-checkout add services/auth-service

# Ver la configuración actual
$ git sparse-checkout list
libraries/common-utils
services/auth-service
services/payment-service
```

### Con --filter=blob:none (partial clone)

```bash
# Descarga solo trees y commits, sin blobs (contenido de ficheros)
# Los blobs se descargan on-demand cuando los necesitas
$ git clone --filter=blob:none https://github.com/empresa/monorepo.git

# Combinación óptima para CI/CD en monorepo:
$ git clone \
  --filter=blob:none \
  --sparse \
  --depth=1 \
  --single-branch \
  --branch main \
  https://github.com/empresa/monorepo.git

$ git sparse-checkout set services/payment-service libraries/common-utils
```

---

## CODEOWNERS: gobierno del código

El fichero `CODEOWNERS` (en `.github/CODEOWNERS` o en la raíz) define quién es responsable de cada parte del repositorio. En plataformas como GitHub y GitLab, los code owners son añadidos automáticamente como revisores obligatorios.

```
# .github/CODEOWNERS

# Owners globales: necesarios para cambios en raíz
*               @tech-lead-team

# Servicios: cada equipo es owner de su servicio
services/auth-service/          @team-auth
services/payment-service/       @team-payments @security-team
services/notification-service/  @team-platform

# Librerías compartidas: review del equipo de plataforma
libraries/                      @team-platform @tech-lead-team

# Infraestructura: solo DevOps
infrastructure/                 @team-devops

# Contratos de API: review cruzado
libraries/api-contracts/        @team-platform @team-auth @team-payments

# CI/CD config: DevOps siempre, más el tech lead
.github/                        @team-devops @tech-lead-team
*.yml                           @team-devops
```

---

## CI/CD selectivo en monorepos

El problema: si cada commit en el monorepo ejecuta tests de todos los servicios, el pipeline tarda horas.

La solución: detectar qué cambió y solo testear/desplegar lo afectado.

```bash
# Script para detectar servicios afectados
#!/bin/bash
# scripts/affected_services.sh

BASE_COMMIT=${BASE_SHA:-origin/main}
HEAD_COMMIT=${HEAD_SHA:-HEAD}

CHANGED_FILES=$(git diff --name-only $BASE_COMMIT $HEAD_COMMIT)

AFFECTED=()

# Revisar cada servicio
for service in services/*/; do
  service_name=$(basename $service)
  # ¿Algún fichero del servicio cambió?
  if echo "$CHANGED_FILES" | grep -q "^$service"; then
    AFFECTED+=($service_name)
  fi
done

# ¿Cambió alguna librería compartida?
if echo "$CHANGED_FILES" | grep -q "^libraries/"; then
  # Todos los servicios son potencialmente afectados
  AFFECTED=($(ls services/))
fi

echo "${AFFECTED[@]}"
```

```yaml
# .github/workflows/monorepo-ci.yml
name: Monorepo CI

on:
  pull_request:

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      affected: ${{ steps.detect.outputs.services }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # necesario para comparar con base

      - id: detect
        run: |
          SERVICES=$(./scripts/affected_services.sh)
          echo "services=$SERVICES" >> $GITHUB_OUTPUT

  test:
    needs: detect-changes
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: ${{ fromJson(needs.detect-changes.outputs.affected) }}
    steps:
      - uses: actions/checkout@v4
      - name: Test ${{ matrix.service }}
        run: |
          cd services/${{ matrix.service }}
          make test
```

---

## Git LFS: ficheros grandes

Git no maneja bien ficheros binarios grandes (videos, modelos ML, assets). Git LFS (Large File Storage) almacena los ficheros grandes en un servidor separado y guarda solo punteros en el repositorio Git.

```bash
# Instalar Git LFS
$ git lfs install

# Rastrear tipos de ficheros con LFS
$ git lfs track "*.psd"
$ git lfs track "*.mp4"
$ git lfs track "models/*.bin"

# El fichero .gitattributes se actualiza automáticamente
$ cat .gitattributes
*.psd filter=lfs diff=lfs merge=lfs -text
*.mp4 filter=lfs diff=lfs merge=lfs -text
models/*.bin filter=lfs diff=lfs merge=lfs -text

# Añadir y commitear como siempre
$ git add design-mockup.psd
$ git commit -m "design: update homepage mockup"
# LFS automáticamente sube el fichero al servidor LFS
# y guarda solo el puntero en Git

# Ver qué ficheros están en LFS
$ git lfs ls-files

# Clonar sin descargar los ficheros LFS (solo punteros)
$ GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/empresa/repo.git
```

---

## Optimización de performance para repos grandes

```bash
# Activar filesystem monitor (mucho más rápido para git status en repos grandes)
$ git config core.fsmonitor true
$ git config core.untrackedCache true

# Parallelizar operaciones de checkout
$ git config checkout.workers 0   # 0 = automático (todos los cores)

# Habilitar commit-graph (acelera operaciones sobre el grafo de commits)
$ git config fetch.writeCommitGraph true
$ git maintenance start   # mantenimiento automático en background

# Compactar el repositorio manualmente
$ git gc --aggressive
$ git repack -a -d --depth=250 --window=250
```

---

## Herramientas del ecosistema para monorepos

**Nx (JavaScript/TypeScript):**
```bash
$ npx nx affected:test   # solo testea lo que cambió
$ npx nx affected:build  # solo construye lo que cambió
```

**Turborepo (JavaScript/TypeScript):**
```bash
$ turbo run test --filter=...[origin/main]   # solo servicios afectados
```

**Bazel (agnóstico de lenguaje):**
```bash
$ bazel test //services/payment-service/...   # tests de un servicio
$ bazel build //...   # construye todo el monorepo con cache inteligente
```

El siguiente módulo integra todo lo aprendido en escenarios reales de empresa completos.
