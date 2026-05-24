# 05 · Flujos Avanzados: Hotfixes, Releases y Rollbacks

## Hotfix branches: urgencia con control

Un hotfix es una corrección crítica que debe llegar a producción inmediatamente, sin pasar por el ciclo normal de feature → develop → release.

### Flujo de hotfix en Git Flow

```bash
# ESCENARIO: Vulnerabilidad SQL injection en producción
# main está en v2.1.0

# 1. Crear hotfix desde main (producción)
$ git checkout main
$ git pull origin main
$ git checkout -b hotfix/INCIDENT-042-sql-injection

# 2. Aplicar el fix
$ vim src/auth/login_handler.py
$ git add src/auth/login_handler.py
$ git commit -m "fix(auth): sanitize username input to prevent SQL injection

CVE-2024-1234: Username field was not properly escaped before
being interpolated into the authentication query. Switched to
parameterized queries.

INCIDENT-042"

# 3. Actualizar versión (bump patch version)
$ vim package.json   # 2.1.0 → 2.1.1
$ git add package.json
$ git commit -m "chore: bump version to 2.1.1"

# 4. Merge en main con tag
$ git checkout main
$ git merge --no-ff hotfix/INCIDENT-042-sql-injection
$ git tag -a v2.1.1 -m "Hotfix: SQL injection in auth (CVE-2024-1234)"
$ git push origin main --tags

# 5. Merge en develop para que el fix también esté en el próximo release
$ git checkout develop
$ git merge --no-ff hotfix/INCIDENT-042-sql-injection
$ git push origin develop

# 6. Eliminar la rama de hotfix
$ git branch -d hotfix/INCIDENT-042-sql-injection
$ git push origin --delete hotfix/INCIDENT-042-sql-injection
```

### Flujo de hotfix en GitHub Flow

En GitHub Flow no hay `develop`. El hotfix es simplemente una rama de fix que se mergea directamente en `main`:

```bash
$ git checkout main && git pull
$ git checkout -b fix/INCIDENT-042-sql-injection
# ... hacer el fix ...
$ git push -u origin fix/INCIDENT-042-sql-injection
# Crear PR con urgencia marcada, proceso acelerado de review
# Merge a main → deploy inmediato
```

---

## Release branches: preparar una versión

Una rama de release es un buffer entre el desarrollo activo y la producción. Permite hacer QA, bumps de versión y pequeños bugfixes sin bloquear el desarrollo de nuevas features en `develop`.

```bash
# ESCENARIO: Preparar v2.2.0 para release

# 1. Crear rama de release desde develop
$ git checkout develop
$ git pull origin develop
$ git checkout -b release/2.2.0

# 2. Bump de versión
$ vim package.json       # 2.1.1 → 2.2.0
$ vim CHANGELOG.md       # documentar cambios de la versión
$ git add package.json CHANGELOG.md
$ git commit -m "chore: prepare release 2.2.0"

# 3. QA encuentra un bug menor durante el testing de release
$ vim src/reports/pdf_generator.py
$ git add src/reports/pdf_generator.py
$ git commit -m "fix(reports): correct page numbering in PDF export"

# 4. Release aprobada. Merge en main y en develop

$ git checkout main
$ git merge --no-ff release/2.2.0
$ git tag -a v2.2.0 -m "Release 2.2.0: PDF reports, export improvements"
$ git push origin main --tags

$ git checkout develop
$ git merge --no-ff release/2.2.0
$ git push origin develop

# 5. Limpiar
$ git branch -d release/2.2.0
$ git push origin --delete release/2.2.0
```

---

## Backporting: llevar fixes a versiones antiguas

Muchas organizaciones mantienen múltiples versiones de su software en producción simultáneamente (clientes con contratos de soporte a largo plazo, diferentes tiers de servicio). Cuando hay un fix crítico, debe backportearse a todas las versiones afectadas.

### Escenario

```
main          → v3.0 (desarrollo activo)
release/2.x   → v2.5 (soporte activo)
release/1.x   → v1.9 (soporte de seguridad únicamente)
```

Un fix de seguridad en main debe ir a las tres versiones.

### Procedimiento de backport con cherry-pick

```bash
# El fix ya fue mergeado en main con el commit: a3f9c2b

# Backport a 2.x
$ git checkout release/2.x
$ git pull origin release/2.x
$ git cherry-pick a3f9c2b

# Si cherry-pick produce conflictos:
$ git cherry-pick a3f9c2b
# CONFLICT (content): Merge conflict in src/auth/login_handler.py
$ vim src/auth/login_handler.py   # resolver
$ git add src/auth/login_handler.py
$ git cherry-pick --continue

$ git push origin release/2.x
# Crear tag: v2.5.3

# Backport a 1.x (puede tener más conflictos por diferencias mayores)
$ git checkout release/1.x
$ git cherry-pick a3f9c2b
# Probablemente más conflictos por APIs diferentes
# Resolver, commit, push
# Crear tag: v1.9.11
```

### Identificar qué commits necesitan backport

```bash
# Commits en main que NO están en release/2.x
$ git log release/2.x..main --oneline

# Commits comunes entre main y release/2.x
$ git log main --not release/2.x --oneline

# Ver si un commit específico está en una rama
$ git branch --contains a3f9c2b
* main
  release/2.x   # sí está
  # release/1.x no aparece → necesita backport
```

---

## Estrategias de rollback

Un rollback es la operación de revertir producción a un estado anterior después de un deploy problemático.

### Opción 1: Revert (safe, preserves history)

`git revert` crea un nuevo commit que invierte los cambios de un commit anterior. Es la opción segura para ramas compartidas porque no reescribe historia.

```bash
# Revertir el último commit
$ git revert HEAD

# Revertir un commit específico
$ git revert a3f9c2b

# Revertir un rango de commits (del más reciente al más antiguo)
$ git revert HEAD~3..HEAD

# Revertir sin crear commit automáticamente (para revisión)
$ git revert --no-commit HEAD~3..HEAD
$ git diff --staged   # revisar qué se revertirá
$ git commit -m "revert: rollback broken release v2.3.0

The release introduced a regression in the payment processing
module affecting 5% of transactions. Reverting to v2.2.5 state.

Incident: INC-0089"
```

### Opción 2: Reset (destructive, solo en ramas privadas)

```bash
# ⚠️ Solo en ramas que no han sido pusheadas o en casos de emergencia extrema
# Reset hard: elimina commits y cambios del working directory
$ git reset --hard HEAD~3

# Reset soft: elimina commits pero mantiene cambios en staging
$ git reset --soft HEAD~3

# Reset mixed (default): elimina commits, mantiene cambios en working dir
$ git reset HEAD~3
```

### Opción 3: Deploy de tag anterior (recomendado en producción)

La estrategia más robusta no usa Git para el rollback: usa el sistema de CI/CD para redesplegar un artefacto anterior.

```bash
# El pipeline de CD tiene acceso a artefactos de deploys anteriores
# Redeploy del tag v2.2.5 sin tocar el código:
$ ./deploy.sh --tag v2.2.5

# Paralelamente, crear un hotfix para el bug que causó el rollback
$ git checkout -b hotfix/fix-payment-regression main
```

### Cuándo usar cada estrategia

| Situación | Estrategia recomendada |
|-----------|----------------------|
| Rama compartida, historial público | `git revert` |
| Rama privada, no pusheada | `git reset` |
| Bug crítico en producción | Redeploy de tag anterior + hotfix |
| Merge accidental | `git revert -m 1 <merge-commit>` |
| Commit accidental en main | `git revert HEAD` + push |

---

## Revert de un merge commit

Un merge commit tiene dos padres. Al revertir, hay que especificar cuál es el padre "principal" (la línea desde la que viene):

```bash
# Ver el merge commit
$ git log --oneline -5
a3f9c2b (HEAD -> main) Merge branch 'feat/broken-feature'
d8e4f0c feat: add broken feature
7f3e1a9 (previous state) feat: add notifications

# Revertir el merge (-m 1 = mantener el padre 1, es decir, main pre-merge)
$ git revert -m 1 a3f9c2b
# Esto crea un commit que elimina los cambios de 'feat/broken-feature'
```

⚠️ **Gotcha importante:** Si más adelante vuelves a mergear la misma rama después del revert, los commits del revert serán tratados como ya integrados. Tendrás que revertir el revert primero.

```bash
# Para re-integrar una feature después de haberla revertido:
$ git revert <revert-commit>    # revertir el revert
$ git merge feat/fixed-feature  # ahora mergear la versión corregida
```

---

## Automatización del proceso

En equipos maduros, los flujos de hotfix y release están parcialmente automatizados:

```yaml
# .github/workflows/release.yml
name: Create Release
on:
  push:
    tags:
      - 'v*'
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build and test
        run: make test
      - name: Create GitHub Release
        uses: softprops/action-gh-release@v1
        with:
          generate_release_notes: true
```

El siguiente módulo aborda Pull Requests y Code Review: el proceso mediante el cual el código pasa de una rama de feature a la rama principal en un entorno profesional.
