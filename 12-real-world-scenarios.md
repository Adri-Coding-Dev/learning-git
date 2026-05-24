# 12 · Escenarios Reales de Empresa

## Cómo usar este módulo

Cada escenario simula una situación real que encontrarás en equipos profesionales. Para cada uno: contexto, síntomas, diagnóstico, solución paso a paso y lecciones aprendidas.

---

## Escenario 1: Bug crítico en producción a las 2am

**Contexto:** Plataforma SaaS B2B. 03:15am. Una alerta de PagerDuty te despierta: el 40% de los usuarios no pueden iniciar sesión. El equipo de soporte está recibiendo tickets masivos. Eres el ingeniero on-call.

**Diagnóstico inicial:**

```bash
# Conectarte al servidor y ver logs
$ kubectl logs -n production deployment/auth-service --tail=100
# Error: "JWT secret key mismatch"

# Ver el último deploy
$ git log --tags --simplify-by-decoration --oneline -5
a3f9c2b (tag: v3.2.1) feat: implement key rotation for JWT secrets
d8e4f0c (tag: v3.2.0) chore: dependency updates
7f3e1a9 (tag: v3.1.5) fix: improve session cleanup

# v3.2.1 fue el deploy de ayer. El problema está ahí.
```

**Investigación:**

```bash
$ git show v3.2.1 --stat
a3f9c2b feat: implement key rotation for JWT secrets
 src/auth/jwt_handler.py    | 47 +++++++++++-----
 src/config/secrets.py      | 12 ++++--
 tests/auth/test_jwt.py     | 28 ++++++++++

$ git show v3.2.1 -- src/config/secrets.py
# El código asume que el secreto JWT está en la variable JWT_SECRET_NEW
# pero el deployment de Kubernetes sigue inyectando JWT_SECRET
```

**Decisión: rollback inmediato, hotfix después**

```bash
# PASO 1: Rollback a la versión estable (via Kubernetes)
$ kubectl set image deployment/auth-service \
    auth-service=gcr.io/empresa/auth-service:v3.2.0 \
    -n production

# Verificar que el rollback está activo
$ kubectl rollout status deployment/auth-service -n production
$ curl -f https://app.empresa.com/health

# PASO 2: Notificar al equipo y al management
# Status page, Slack #incidents, email a clientes si fue >30 min

# PASO 3: Preparar el hotfix (cuando la situación está estabilizada)
$ git checkout main
$ git pull origin main
$ git checkout -b hotfix/INCIDENT-2024-01-jwt-env-var

$ vim src/config/secrets.py
# Corregir: JWT_SECRET_NEW → JWT_SECRET (o hacer la variable configurable)

$ git add src/config/secrets.py
$ git commit -m "fix(auth): use correct env var name for JWT secret

The v3.2.1 implementation expected JWT_SECRET_NEW but the Kubernetes
secrets configuration uses JWT_SECRET. This caused auth failures
for 100% of sessions after the deploy.

Rollback to v3.2.0 was applied at 03:22am. This hotfix adds backward
compatibility: reads JWT_SECRET_NEW with fallback to JWT_SECRET.

Incident: INCIDENT-2024-01
Duration: 7 minutes (03:15 - 03:22am)
Impact: ~40% of active sessions"

$ git push origin hotfix/INCIDENT-2024-01-jwt-env-var
# PR de emergencia, revisión acelerada (2 approvals), merge, deploy
```

**Postmortem:** El deploy de v3.2.1 cambió el nombre de variable de entorno sin actualizar la configuración de Kubernetes. El proceso de deploy debe incluir verificación de variables de entorno requeridas. Se añade un step de "config validation" al pipeline de CD.

---

## Escenario 2: Conflicto entre dos equipos en el mismo módulo

**Contexto:** El equipo A (autenticación) y el equipo B (pagos) llevan 3 semanas trabajando en paralelo. Ambos modificaron `src/models/user.py` extensamente. Hoy ambos PRs están aprobados y hay que integrarlos.

**Estado inicial:**

```bash
$ git log --all --oneline --graph
* 9e4f2a1 (feat/team-b-payment-profile) feat: add payment_methods to User model
* 2c8b4d5 feat: add billing_address to User model
* 1b6c3d8 refactor: extract validation to UserValidator
| * a3f9c2b (feat/team-a-auth-upgrade) feat: add mfa_enabled and mfa_secret to User
| * d8e4f0c feat: add session_limit to User model
| * 7f3e1a9 refactor: convert User.email to EmailField type
|/
* 4b825dc (main) feat: initial User model
```

**Integrar primero el PR de team A (llegó primero):**

```bash
$ git checkout main
$ git merge feat/team-a-auth-upgrade --no-ff
# Sin conflictos. main avanza.
```

**Intentar integrar team B:**

```bash
$ git merge feat/team-b-payment-profile
CONFLICT (content): Merge conflict in src/models/user.py
Auto-merging src/models/user.py
Automatic merge failed; fix conflicts and then commit the result.
```

**Análisis del conflicto:**

```bash
$ git diff --diff-filter=U   # ver solo ficheros conflictivos

# En src/models/user.py:
<<<<<<< HEAD
class User(BaseModel):
    email: EmailField          # ← team A cambió el tipo
    mfa_enabled: bool = False  # ← team A añadió esto
    mfa_secret: Optional[str] = None
    session_limit: int = 5
||||||| merged common ancestors
class User(BaseModel):
    email: str
=======
    email: str                 # ← team B no tiene el cambio de tipo
    payment_methods: List[PaymentMethod] = []  # ← team B añadió esto
    billing_address: Optional[Address] = None   # ← team B añadió esto
>>>>>>> feat/team-b-payment-profile
```

**Resolución:**

La resolución correcta combina todos los campos de ambas ramas, usando el tipo `EmailField` introducido por team A:

```python
class User(BaseModel):
    # Auth fields (from team-a-auth-upgrade)
    email: EmailField          # upgraded type from team A
    mfa_enabled: bool = False
    mfa_secret: Optional[str] = None
    session_limit: int = 5
    
    # Payment fields (from team-b-payment-profile)
    payment_methods: List[PaymentMethod] = []
    billing_address: Optional[Address] = None
```

```bash
$ git add src/models/user.py

# Verificar que todos los tests pasan
$ pytest tests/ -v

$ git commit -m "merge: integrate auth and payment User model extensions

Resolved conflict in User model by combining:
- MFA fields and EmailField type from team-a-auth-upgrade
- payment_methods and billing_address from team-b-payment-profile

Both teams verified the resolution is correct."
```

**Lección:** Cuando múltiples equipos trabajan en el mismo modelo de datos, la comunicación proactiva evita conflictos costosos. Considerar RFC (Request for Comments) interno antes de hacer cambios estructurales en modelos compartidos.

---

## Escenario 3: Rollback urgente de una feature completa

**Contexto:** Se hizo merge de `feat/new-pricing-engine` hace 4 horas. Comenzaron a llegar reportes de que algunas cuentas enterprise estaban siendo facturadas incorrectamente. El equipo de finanzas pide revertir inmediatamente.

```bash
# Encontrar el merge commit
$ git log --oneline --merges -5
a3f9c2b (HEAD -> main) Merge pull request #892: feat/new-pricing-engine
d8e4f0c Merge pull request #881: chore: dependency updates

# Revertir el merge commit
# -m 1 significa: mantener la línea del padre 1 (main pre-merge)
$ git revert -m 1 a3f9c2b

# El editor se abre con el mensaje de revert propuesto
# Mejorar el mensaje:
# Revert "feat(billing): implement new pricing engine"
# 
# Reverting due to incorrect billing calculations for enterprise accounts.
# Some accounts with volume discounts were being overbilled by up to 15%.
# 
# The feature will be re-introduced after fixing the volume discount
# calculation in the enterprise tier.
# 
# Incident: INC-2024-02
# PR: #892
# Original commit: a3f9c2b

$ git push origin main
# Deploy del revert

# Verificar que el revert es correcto
$ git diff v3.3.0..HEAD -- src/billing/
# Debe mostrar que volvimos al estado de v3.3.0
```

**Gestionar la re-integración posterior:**

```bash
# Cuando el bug está arreglado, NO puedes simplemente re-mergear la rama original
# porque Git pensará que los cambios ya están integrados (fueron revertidos, no eliminados)

# El proceso correcto:
$ git checkout feat/new-pricing-engine

# Revertir el revert en la rama de feature (sí, revertir el revert)
$ git revert <revert-commit-sha>

# Hacer el fix en la rama
$ vim src/billing/enterprise_calculator.py
$ git add src/billing/enterprise_calculator.py
$ git commit -m "fix(billing): correct volume discount calculation for enterprise

The discount calculation was using the base price instead of the
tiered price as the discount base. This caused overbilling for
accounts with >1000 seats."

# Nuevo PR, revisión completa de la lógica de pricing
$ git push origin feat/new-pricing-engine
```

---

## Escenario 4: Feature crítica sin romper main

**Contexto:** Hay que reescribir el motor de búsqueda (migration de Elasticsearch 7 a 8). El trabajo tomará 6 semanas. Durante esas 6 semanas, el equipo sigue desplegando fixes y features menores a producción desde `main`. La búsqueda no puede estar rota en ningún momento.

**Estrategia: feature flag + commits frecuentes a main**

```python
# src/search/engine.py
import os
from src.feature_flags import flags

def search(query: str, **kwargs):
    if flags.is_enabled("USE_ES8_ENGINE"):
        return _es8_search(query, **kwargs)
    else:
        return _es7_search(query, **kwargs)

def _es7_search(query, **kwargs):
    # implementación actual (Elasticsearch 7)
    ...

def _es8_search(query, **kwargs):
    # nueva implementación (Elasticsearch 8)
    # en desarrollo durante 6 semanas
    ...
```

**Proceso de desarrollo con feature flag:**

```bash
# Semana 1-2: crear la estructura básica de ES8
$ git checkout -b feat/PLAT-456-es8-migration
# pequeños PRs semanales, todos con feature flag desactivado

# PR 1 (semana 1): estructura básica
$ git commit -m "feat(search): add ES8 engine skeleton behind feature flag

USE_ES8_ENGINE flag is disabled by default.
ES8 engine currently returns empty results (stub).

PLAT-456"

# PR 2 (semana 2): implementar búsqueda básica
$ git commit -m "feat(search): implement basic full-text search for ES8"

# ... 8 PRs pequeños durante 6 semanas ...

# Semana 6: la migración está lista. Activar el flag para testing interno.
# Testing en staging con USE_ES8_ENGINE=true
# Si todo bien: activar para el 5% de usuarios en producción (canary)
# Después: 25%, 50%, 100%
# Finalmente: eliminar el feature flag y el código de ES7
```

**Gestión de la rama de larga duración:**

```bash
# Actualizar desde main frecuentemente (mínimo diario)
$ git fetch origin
$ git rebase origin/main

# Si el rebase produce conflictos frecuentes: hablar con el equipo
# sobre qué partes de search están modificando en main
```

---

## Escenario 5: Recuperar trabajo de un rebase mal hecho

**Contexto:** Un desarrollador junior hizo `git push --force` a una rama compartida después de un rebase mal hecho. Varios commits del equipo desaparecieron del remoto.

```bash
# El desarrollador junior hizo:
$ git rebase -i HEAD~20   # rebase mal hecho, se cargó commits de otros
$ git push --force origin feat/shared-feature   # sobrescribió el remoto

# El equipo detecta el problema:
$ git fetch origin
$ git log feat/shared-feature...origin/feat/shared-feature
# Los commits de Ana y Carlos no están en el remoto
```

**Recuperación:**

```bash
# Encontrar los commits perdidos en el reflog del desarrollador
# (Si el dev tiene los commits localmente, están en su reflog)
$ git reflog show origin/feat/shared-feature
# o en la historia local antes del force push

# En el servidor de GitHub/GitLab, buscar en el historial de la PR

# Si tenemos el SHA de los commits perdidos:
$ git cherry-pick <sha-del-commit-de-ana>
$ git cherry-pick <sha-del-commit-de-carlos>

# Re-aplicar en la rama
$ git push --force-with-lease origin feat/shared-feature
# Notificar a todo el equipo que la rama fue restaurada
```

**Medidas preventivas para que no vuelva a ocurrir:**

```bash
# 1. Proteger ramas shared: requerir PRs, no permitir force push
# (configurar en GitHub branch protection)

# 2. Configurar el repositorio local del desarrollador junior:
$ git config branch.feat/shared-feature.pushRemote no

# 3. Proceso de equipo:
# - Ramas de feature son PERSONALES hasta el merge
# - Si múltiples personas trabajan en una rama: no rebase, solo merge
# - --force-with-lease en lugar de --force siempre
```

**Lección:** El force push en ramas compartidas es el error más destructivo posible. Las branch protection rules son la primera línea de defensa. La educación del equipo es la segunda.

---

## Escenario 6: Bisect para encontrar una regresión de performance

**Contexto:** El tiempo de respuesta del endpoint `/api/reports/generate` pasó de 200ms a 4000ms en algún momento de las últimas 3 semanas. Hay ~120 commits en ese período.

```bash
# Script de benchmark
$ cat benchmark_report.sh
#!/bin/bash
# Levanta el servidor en background, hace la petición, mide el tiempo
python -m uvicorn app:app --host 0.0.0.0 --port 8000 &
SERVER_PID=$!
sleep 2

RESPONSE_TIME=$(curl -o /dev/null -s -w "%{time_total}" \
  -H "Authorization: Bearer test-token" \
  http://localhost:8000/api/reports/generate?type=monthly)

kill $SERVER_PID

# Si tarda más de 1 segundo, es "malo"
python3 -c "
import sys
t = $RESPONSE_TIME
print(f'Response time: {t:.3f}s')
sys.exit(0 if t < 1.0 else 1)
"

$ git bisect start
$ git bisect bad HEAD
$ git bisect good "3 weeks ago"
$ git bisect run ./benchmark_report.sh

# Resultado después de ~7 iteraciones:
# a3f9c2b is the first bad commit
# feat(reports): add cross-references between report sections

$ git show a3f9c2b
# El commit añadió N+1 queries al generar cross-references
# Cada sección del reporte lanzaba una query por cada referencia

$ git bisect reset
```

**Fix:**

```bash
$ git checkout -b fix/PERF-234-report-query-optimization
# Optimizar las queries: cargar todas las referencias en una sola query
$ vim src/reports/cross_reference_engine.py
$ git commit -m "fix(reports): optimize cross-reference queries from O(n) to O(1)

The cross-reference feature introduced in a3f9c2b was performing
N individual DB queries per section (one per reference). This caused
the monthly report endpoint to regress from 200ms to 4000ms.

Fix: prefetch all references in a single JOIN query before rendering.

Benchmark: 200ms baseline → 210ms with fix (verified on staging)
Fixes: PERF-234"
```

El siguiente módulo cataloga los errores más comunes y cómo evitarlos.
