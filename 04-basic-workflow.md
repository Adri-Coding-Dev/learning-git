# 04 · Flujo de Trabajo Básico: El Ciclo Diario

## Operaciones con remotos

Un repositorio remoto es una versión del repositorio alojada en otro lugar (GitHub, GitLab, servidor propio). La convención es llamar al remoto principal `origin`.

```bash
# Ver remotos configurados
$ git remote -v
origin  https://github.com/empresa/proyecto.git (fetch)
origin  https://github.com/empresa/proyecto.git (push)

# Añadir un remoto adicional (útil en workflows con forks)
$ git remote add upstream https://github.com/original/proyecto.git

# Cambiar la URL de un remoto
$ git remote set-url origin git@github.com:empresa/proyecto.git
```

### clone

```bash
# Clonar un repositorio completo
$ git clone https://github.com/empresa/proyecto.git

# Clonar en un directorio con nombre específico
$ git clone https://github.com/empresa/proyecto.git mi-proyecto

# Clonar solo una rama (útil para repos grandes)
$ git clone --branch develop --single-branch https://github.com/empresa/proyecto.git

# Shallow clone (solo los N commits más recientes)
$ git clone --depth=1 https://github.com/empresa/proyecto.git
```

---

## fetch vs pull: la diferencia crítica

Esta es una fuente de confusión frecuente.

### git fetch

`fetch` descarga todos los objetos y referencias del remoto pero **no modifica tu working directory ni tus ramas locales**.

```bash
$ git fetch origin
remote: Counting objects: 15, done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 15 (delta 7)
Unpacking objects: 100% (15/15), done.
From https://github.com/empresa/proyecto
   a3f9c2b..d8e4f0c  main     -> origin/main
 * [new branch]      feat/api-v2 -> origin/feat/api-v2
```

Después del fetch, `origin/main` apunta al estado actual del remoto, pero tu `main` local no se ha movido. Puedes inspeccionar los cambios antes de integrarlos:

```bash
$ git log main..origin/main --oneline   # qué llegó del remoto
$ git diff main origin/main             # qué cambió
```

### git pull

`pull` es `fetch` + `merge` (o `fetch` + `rebase` con `--rebase`).

```bash
$ git pull origin main
# equivalente a:
$ git fetch origin main
$ git merge origin/main

# Con rebase (mejor para mantener historial lineal)
$ git pull --rebase origin main
# equivalente a:
$ git fetch origin main
$ git rebase origin/main
```

**Recomendación profesional:** En la mayoría de los equipos, configurar pull con rebase por defecto produce un historial más limpio:

```bash
$ git config --global pull.rebase true
# o por repo:
$ git config pull.rebase true
```

---

## Remote tracking branches

Las ramas remotas (como `origin/main`) son **ramas de tracking**: referencias locales que Git actualiza cuando haces fetch. No puedes hacer checkout directamente a ellas para trabajar.

```bash
$ git branch -a          # todas las ramas (locales y remotas)
* main
  feat/notifications
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
  remotes/origin/feat/api-v2

$ git branch -vv         # ramas con tracking info
* main              a3f9c2b [origin/main: ahead 2, behind 1] feat: add export
  feat/notifications d8e4f0c [origin/feat/notifications] chore: add deps
```

El `ahead 2, behind 1` significa: tu rama local tiene 2 commits que el remoto no tiene, y el remoto tiene 1 commit que tú no tienes.

### Crear rama local desde remota

```bash
# Manera moderna (Git >= 2.23)
$ git switch -c feat/api-v2 origin/feat/api-v2

# Manera clásica
$ git checkout -b feat/api-v2 origin/feat/api-v2

# Forma corta si el nombre coincide
$ git checkout feat/api-v2
# Git detecta que existe origin/feat/api-v2 y configura el tracking
```

---

## push: publicar cambios

```bash
# Push de la rama actual al remoto con tracking
$ git push origin feat/notifications

# Primera vez: establecer upstream tracking
$ git push -u origin feat/notifications
# Después, puedes hacer solo: git push

# Push a una rama con nombre diferente en el remoto
$ git push origin feat/notifications:feat/notif-v2

# Eliminar una rama remota
$ git push origin --delete feat/old-branch
# o equivalentemente:
$ git push origin :feat/old-branch

# Push de tags
$ git push origin --tags        # todos los tags
$ git push origin v1.2.0        # tag específico
```

⚠️ **Force push (`git push --force`):** Solo en ramas privadas que nadie más usa. En ramas compartidas es destructivo: sobreescribe el historial del remoto y corrompe el trabajo de otros. Ver `13-mistakes-and-anti-patterns.md`.

```bash
# --force-with-lease: más seguro que --force
# Falla si el remoto ha avanzado desde tu último fetch
$ git push --force-with-lease origin feat/rewritten-history
```

---

## Flujo completo de feature branch

El siguiente es el flujo estándar en la mayoría de equipos que usan GitHub Flow o variantes:

```bash
# === DÍA 1: Iniciar la feature ===

# 1. Asegurarse de estar en main actualizado
$ git checkout main
$ git pull --rebase origin main

# 2. Crear rama de feature
$ git checkout -b feat/JIRA-1234-user-export

# 3. Primer ciclo de trabajo
$ vim src/export/csv_exporter.py
$ vim tests/export/test_csv_exporter.py

# 4. Ver qué cambió
$ git status
$ git diff

# 5. Staging selectivo
$ git add src/export/csv_exporter.py
$ git add tests/export/test_csv_exporter.py

# 6. Commit
$ git commit -m "feat(export): implement CSV export for user data

Adds a new CSV exporter that supports:
- Configurable field selection
- UTF-8 with BOM for Excel compatibility
- Streaming for large datasets (>100k rows)

Closes JIRA-1234"

# 7. Push (primero establece tracking)
$ git push -u origin feat/JIRA-1234-user-export


# === DÍA 2: Continuar el trabajo ===

# 8. Retomar la rama (si reabriste el terminal)
$ git checkout feat/JIRA-1234-user-export

# 9. Actualizar desde main si hay cambios (evitar conflictos grandes)
$ git fetch origin
$ git rebase origin/main

# 10. Más trabajo...
$ vim src/export/csv_exporter.py
$ git add -p src/export/csv_exporter.py   # staging interactivo
$ git commit -m "fix(export): handle null values in optional fields"

# 11. Push (el tracking ya está configurado)
$ git push


# === APERTURA DEL PR ===

# 12. Desde la UI de GitHub/GitLab: crear PR
# Template del PR incluye:
# - Descripción del cambio
# - Link al ticket
# - Capturas/demo si aplica
# - Checklist de self-review


# === DESPUÉS DE LA REVIEW ===

# 13. Incorporar feedback del reviewer
$ vim src/export/csv_exporter.py
$ git add src/export/csv_exporter.py
$ git commit -m "refactor(export): extract field formatter per review feedback"
$ git push

# 14. Si main avanzó mientras esperabas review
$ git fetch origin
$ git rebase origin/main
$ git push --force-with-lease  # necesario después de rebase


# === MERGE ===

# 15. Merge via GitHub UI (squash, merge commit, o rebase merge)
# Ver 06-pull-requests-and-code-review.md para la discusión de estrategias

# 16. Limpieza local
$ git checkout main
$ git pull
$ git branch -d feat/JIRA-1234-user-export
```

---

## Stash: trabajo temporal

El stash guarda cambios del working directory y staging area sin crear un commit.

```bash
# Guardar cambios actuales en el stash
$ git stash
$ git stash push -m "trabajo en progreso: export CSV"

# Ver la lista de stashes
$ git stash list
stash@{0}: On feat/export: trabajo en progreso: export CSV
stash@{1}: On main: experimento descartado

# Aplicar el stash más reciente (y eliminarlo del stash)
$ git stash pop

# Aplicar sin eliminar del stash
$ git stash apply stash@{0}

# Aplicar en una nueva rama
$ git stash branch nueva-rama stash@{0}

# Eliminar un stash específico
$ git stash drop stash@{0}

# Limpiar todos los stashes
$ git stash clear
```

**Cuándo usar stash:**
- Necesitas cambiar de rama urgentemente (hotfix) pero no quieres commitear trabajo a medias
- Quieres probar algo rápido en `main` sin perder tu trabajo actual

**Cuándo NO usar stash:**
- Como sustituto de commits frecuentes. El stash no es backup.
- Para compartir trabajo con otros. El stash es local.

---

## Configuración recomendada para trabajo en equipo

```bash
# Identidad
$ git config --global user.name "Ana García"
$ git config --global user.email "ana@empresa.com"

# Editor
$ git config --global core.editor "code --wait"   # VS Code
$ git config --global core.editor "vim"            # Vim

# Pull con rebase por defecto
$ git config --global pull.rebase true

# Push solo la rama actual (no todas)
$ git config --global push.default current

# Mostrar el branch en el prompt (en .bashrc/.zshrc)
# Git viene con un script de ayuda:
$ source /usr/lib/git-core/git-sh-prompt
# export PS1='[\u@\h \W$(__git_ps1 " (%s)")]\$ '

# Aliases útiles
$ git config --global alias.st status
$ git config --global alias.co checkout
$ git config --global alias.lg "log --oneline --graph --decorate --all"
$ git config --global alias.last "log -1 HEAD --stat"
```

El siguiente módulo cubre flujos más complejos: hotfixes urgentes, releases, backporting y estrategias de rollback.
