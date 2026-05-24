# 03 · Branching Models: Estrategias de Ramificación

## Por qué importa elegir un modelo

Una rama en Git es un puntero de 41 bytes. Crearla es instantáneo y gratis. El coste no está en la creación de ramas, está en **la coordinación entre desarrolladores** cuando hay que integrarlas.

Un branching model es un conjunto de convenciones sobre:
- Qué ramas existen y con qué propósito
- Cómo fluye el código entre ramas
- Cuándo se hace merge, rebase, o cherry-pick
- Qué va a producción y cómo

Elegir el modelo equivocado para el tamaño y ritmo del equipo genera fricción, conflictos frecuentes, y deploys problemáticos.

---

## Git Flow

Publicado por Vincent Driessen en 2010. Fue el modelo dominante durante la década del 2010.

### Estructura de ramas

```
main          → producción. Solo recibe merges de release/* y hotfix/*
develop       → integración. Rama base para features.
feature/*     → desarrollo de funcionalidades. Nacen de develop.
release/*     → preparación de release. Nacen de develop.
hotfix/*      → correcciones urgentes. Nacen de main.
```

### Flujo de una feature

```
develop
  │
  ├──── feature/oauth2-pkce ────────────────────────────┐
  │     (desarrollo, tests)                              │
  │                                                      │
  └◄─────────────────────── merge ──────────────────────┘
  │
  ├──── release/1.2.0 ──────────────────────────────────┐
  │     (QA, bugfixes menores, bump versión)             │
  │                                                      │
  └◄─────── merge ──────────────────────────────────────┘
  │
main ◄─── merge (con tag v1.2.0)
```

### Flujo de un hotfix

```
main (v1.1.0) ──── hotfix/fix-sql-injection ────┐
                   (fix urgente)                 │
                                                 ├──► main (tag v1.1.1)
                                                 │
develop ◄────────────────── merge ───────────────┘
```

### Comandos con git-flow CLI

```bash
# Inicializar git flow en un repo existente
$ git flow init

# Iniciar una feature
$ git flow feature start oauth2-pkce
# equivalente a: git checkout -b feature/oauth2-pkce develop

# Publicar la feature (push al remoto)
$ git flow feature publish oauth2-pkce

# Finalizar la feature (merge en develop, elimina la rama)
$ git flow feature finish oauth2-pkce
# equivalente a:
# git checkout develop
# git merge --no-ff feature/oauth2-pkce
# git branch -d feature/oauth2-pkce

# Iniciar un release
$ git flow release start 1.2.0

# Finalizar un release
$ git flow release finish 1.2.0
# merge en main y develop, crea tag v1.2.0
```

### Cuándo usar Git Flow

✅ Proyectos con **ciclos de release versionados**: software de escritorio, librerías, APIs con versioning semántico.
✅ Equipos que necesitan mantener **múltiples versiones en producción** simultáneamente.
✅ Organizaciones con un proceso de QA formal antes de cada release.

❌ No es adecuado para **deploy continuo**: la fricción de mantener develop sincronizado con main es alta.
❌ Complejidad excesiva para equipos pequeños o proyectos web que despliegan múltiples veces al día.

---

## GitHub Flow

Publicado por GitHub en 2011. Modelo mucho más simple, orientado a deploy continuo.

### Reglas

1. `main` siempre está desplegable en producción
2. Para cualquier cambio, crear una rama desde `main`
3. Hacer commits frecuentes y hacer push de la rama
4. Abrir un Pull Request cuando el trabajo está listo (o antes, como draft)
5. Una vez revisado y aprobado, mergear en `main`
6. Deployar inmediatamente tras el merge

### Flujo completo

```bash
# 1. Crear rama desde main
$ git checkout main
$ git pull origin main
$ git checkout -b feat/user-export

# 2. Trabajar y publicar
$ git add .
$ git commit -m "feat: add CSV export for user data"
$ git push origin feat/user-export

# 3. Abrir PR (desde la UI de GitHub)
# 4. CI pasa, review aprobada
# 5. Merge a main (via GitHub UI o:)
$ git checkout main
$ git merge --squash feat/user-export
$ git commit -m "feat: add CSV export for user data (#234)"
$ git push origin main

# 6. Deploy automático via CI/CD
# 7. Eliminar rama
$ git push origin --delete feat/user-export
```

### Cuándo usar GitHub Flow

✅ Aplicaciones web con **deploy continuo** (múltiples deploys al día).
✅ Equipos donde **main siempre está en producción** o a un click de estarlo.
✅ Proyectos pequeños o medianos con equipos ágiles.
✅ SaaS, APIs internas, microservicios.

❌ No adecuado para proyectos con **múltiples versiones de producción** activas.
❌ Requiere disciplina: si main no está siempre verde, el modelo se rompe.

---

## Trunk Based Development (TBD)

El modelo más exigente técnicamente, pero el más usado en organizaciones de alta velocidad (Google, Meta, Netflix).

### Principio central

Todos los desarrolladores integran en `main` (el "trunk") al menos una vez al día. Las ramas de feature, si existen, duran horas, no días.

### Variantes

**Short-lived feature branches (< 1 día):**
```bash
$ git checkout -b feat/add-retry-logic
# 2-4 horas de trabajo
$ git push origin feat/add-retry-logic
# PR automático, review rápida, merge
```

**Commit directo al trunk (equipos muy maduros):**
```bash
# Directamente en main con feature flags
$ git commit -m "feat: add retry logic [behind RETRY_ENABLED flag]"
$ git push origin main
```

### Feature Flags: el elemento crítico

TBD requiere que código incompleto pueda existir en producción sin afectar a usuarios. Los feature flags son el mecanismo:

```python
# El código está en main, pero solo activo para ciertos usuarios
if feature_flags.is_enabled("new_checkout_flow", user_id):
    return new_checkout_handler(request)
else:
    return legacy_checkout_handler(request)
```

Servicios como LaunchDarkly, Unleash o Flagsmith gestionan feature flags a escala.

### Release branches opcionales

En TBD puro, no hay ramas de release. En variantes más conservadoras, se crean ramas de release desde el trunk solo para cherry-picks de estabilización:

```bash
$ git checkout -b release/2024-01-15 main
# Cherry-pick solo los fixes de estabilización
$ git cherry-pick <hotfix-commit>
```

### Cuándo usar TBD

✅ Equipos con **alta madurez técnica** y cobertura de tests robusta.
✅ Organizaciones con **CI/CD completamente automatizado**.
✅ Cultura de **feature flags** establecida.
✅ Proyectos donde la velocidad de integración es crítica.

❌ Requiere inversión significativa en infraestructura de testing y deployment.
❌ Riesgoso sin una cultura de testing consolidada.
❌ No adecuado para equipos junior o proyectos sin CI/CD maduro.

---

## Comparación directa

| Criterio | Git Flow | GitHub Flow | Trunk Based |
|----------|----------|-------------|-------------|
| Complejidad del modelo | Alta | Baja | Media-Alta |
| Frecuencia de deploy | Baja (por releases) | Alta (continua) | Muy alta (continua) |
| Múltiples versiones en prod | ✅ | ❌ | ❌ (sin branches) |
| Feature flags requeridos | No | No | Sí (para TBD puro) |
| Ideal para | Software versionado | SaaS/Web | Big Tech, alto volumen |
| Riesgo de conflictos | Alto (long-lived branches) | Bajo | Muy bajo |
| Requisito de madurez CI/CD | Bajo | Medio | Alto |

---

## Naming conventions para ramas

Independientemente del modelo elegido, las convenciones de nombres son importantes para la legibilidad y la automatización:

```
feat/<ticket-id>-descripcion-corta
fix/<ticket-id>-descripcion-del-bug
hotfix/<ticket-id>-descripcion-critica
release/<version-semantica>
chore/<descripcion-tarea>
refactor/<componente-afectado>
```

Ejemplos reales:
```
feat/JIRA-1234-user-export-csv
fix/GH-567-null-pointer-session-refresh
hotfix/INCIDENT-89-sql-injection-auth
release/2.4.1
chore/update-dependencies-q1-2024
```

Muchos equipos configuran hooks o reglas de CI para rechazar ramas que no sigan el patrón.

---

## Recomendación práctica por tipo de organización

**Startup temprana (1-5 ingenieros, producto único):**
→ GitHub Flow. Simplicidad máxima. El overhead de Git Flow no vale la pena.

**Empresa mid-size con producto web (5-50 ingenieros):**
→ GitHub Flow con convenciones estrictas de naming y PR templates.

**Software B2B con versioning formal (SaaS enterprise, librerías):**
→ Git Flow o variante simplificada de él.

**Scale-up / Big Tech con múltiples equipos:**
→ Trunk Based Development con feature flags.

El siguiente módulo detalla el ciclo diario de trabajo: clone, fetch, pull, push, y cómo funcionan las ramas remotas.
