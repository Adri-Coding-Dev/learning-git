# 08 · Rebase e Historia: Reescritura Controlada

## Merge vs Rebase: el debate fundamental

Esta es la discusión técnica más polarizante en la cultura Git. Ambas herramientas integran cambios de una rama en otra, pero producen historiales diferentes.

### Merge: preserva el historial real

```bash
$ git checkout main
$ git merge feature/oauth2
```

Antes:
```
main:    A - B - C
feature: A - B - D - E - F
```

Después:
```
main:    A - B - C - - - - - G (merge commit)
                  \         /
feature:           D - E - F
```

El merge commit `G` tiene dos padres: `C` y `F`. El historial refleja exactamente lo que ocurrió: dos líneas de trabajo paralelas que se unieron en un punto.

**Ventaja:** Historial verdadero. Puedes ver cuándo se hizo cada integración.
**Desventaja:** El historial de un repo con muchos merges puede ser difícil de leer.

### Rebase: historia lineal

```bash
$ git checkout feature/oauth2
$ git rebase main
```

Antes:
```
main:    A - B - C
feature: A - B - D - E - F
```

Después:
```
main:    A - B - C
feature: A - B - C - D' - E' - F'
```

El rebase "mueve" los commits D, E, F de `feature` para que partan de `C` en lugar de `B`. Los commits originales D, E, F no se modifican: se crean nuevos commits D', E', F' con nuevo SHA-1 pero el mismo diff.

```bash
$ git checkout main
$ git merge feature/oauth2   # ahora es un fast-forward limpio
```

Resultado:
```
main: A - B - C - D' - E' - F'
```

Historia perfectamente lineal. Sin merge commits.

**Ventaja:** Historial limpio y legible. `git log` es una línea recta.
**Desventaja:** Reescribe los SHA-1. Si otros desarrolladores tenían la rama original, su historia diverge.

---

## La regla de oro del rebase

> **Nunca hagas rebase de commits que están en una rama pública compartida.**

Cuando haces rebase, los commits originales siguen existiendo en el repositorio (en el reflog), pero las referencias de rama apuntan a los nuevos commits. Si alguien más tiene los commits originales, su historia divergirá de la tuya.

```
# Ana hace rebase de feature/oauth2
# Carlos tiene la versión pre-rebase de feature/oauth2

# El push de Ana requiere force push:
$ git push --force-with-lease origin feature/oauth2

# Carlos intenta hacer pull:
$ git pull origin feature/oauth2
# Git intenta mergear la versión pre-rebase de Carlos con la versión
# post-rebase de Ana. Caos garantizado.
```

**Cuándo es seguro hacer rebase:**
- La rama solo la uses tú (feature branch personal)
- Antes de hacer push por primera vez
- Con `--force-with-lease` y coordinando con el equipo

---

## Flujo de rebase diario

El uso más común de rebase es mantener una feature branch actualizada con `main`:

```bash
# Mientras trabajas en feature/oauth2, main ha avanzado
$ git fetch origin

# Ver qué commits llegaron a main
$ git log feature/oauth2..origin/main --oneline
d8e4f0c fix: correct database connection pool size
a3f9c2b feat: add rate limiting middleware

# Rebasear feature sobre el main actualizado
$ git rebase origin/main

# Si hay conflictos durante el rebase:
# Git pausa en cada commit conflictivo
# Resolver el conflicto en el fichero
$ git add src/conflicted_file.py
$ git rebase --continue   # continuar con el siguiente commit

# Si el conflicto es demasiado complejo:
$ git rebase --abort      # volver al estado pre-rebase

# Push con force-with-lease (necesario porque reescribo historia)
$ git push --force-with-lease origin feature/oauth2
```

---

## Interactive Rebase: reescritura quirúrgica

El interactive rebase (`git rebase -i`) es la herramienta más poderosa para limpiar el historial de una rama antes de crear el PR.

```bash
# Editar los últimos N commits interactivamente
$ git rebase -i HEAD~5

# Editar desde un commit específico hasta HEAD
$ git rebase -i a3f9c2b
```

Esto abre el editor con una lista de commits:

```
pick a3f9c2b feat: add OAuth2 PKCE endpoint
pick d8e4f0c WIP: tests (broken)
pick 7f3e1a9 fix typo
pick 2c8b4d5 fix: handle null user in PKCE validation
pick 9e4f2a1 more tests

# Rebase 1b6c3d8..9e4f2a1 onto 1b6c3d8 (5 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
```

### Operaciones de interactive rebase

#### squash: combinar commits

```
pick a3f9c2b feat: add OAuth2 PKCE endpoint
squash d8e4f0c WIP: tests (broken)
squash 7f3e1a9 fix typo
squash 2c8b4d5 fix: handle null user in PKCE validation
squash 9e4f2a1 more tests
```

Git combina todos en un commit y abre el editor para escribir el mensaje final:

```
feat(auth): implement OAuth2 PKCE flow

Adds PKCE support for mobile clients that cannot safely store
client_secret. Implements RFC 7636.

- New endpoint: POST /oauth/authorize with code_challenge
- Validates code_verifier on token exchange
- Full test coverage for happy path and error cases

Closes #347
```

#### fixup: squash silencioso

Como `squash` pero descarta el mensaje del commit que se fusiona. Útil para commits de "fix typo" o "address review feedback":

```
pick a3f9c2b feat: add OAuth2 PKCE endpoint
fixup d8e4f0c fix typo in variable name
fixup 7f3e1a9 address review: use constant for expiry
```

#### reword: cambiar mensaje

```
reword a3f9c2b feat: add OAuth2 PKCE endpoint
pick d8e4f0c test: add PKCE integration tests
```

Git abre el editor solo para el mensaje de ese commit, sin cambiar el contenido.

#### edit: modificar un commit antiguo

```
pick a3f9c2b feat: add OAuth2 PKCE endpoint
edit d8e4f0c test: add PKCE integration tests   ← pause here
pick 7f3e1a9 docs: update API documentation
```

Git pausa en ese commit. Puedes modificar ficheros, añadir cambios:

```bash
# Git está pausado en d8e4f0c
$ vim tests/test_pkce.py   # añadir más tests
$ git add tests/test_pkce.py
$ git commit --amend       # añadir al commit actual
$ git rebase --continue    # continuar
```

#### drop: eliminar un commit

```
pick a3f9c2b feat: add OAuth2 PKCE endpoint
drop d8e4f0c debug: print token to console   ← eliminar esto
pick 7f3e1a9 test: add PKCE tests
```

#### reorder: cambiar el orden

Simplemente reordena las líneas en el editor. Los commits se aplican de arriba a abajo.

```
pick 7f3e1a9 test: add PKCE tests       ← estos dos
pick a3f9c2b feat: add OAuth2 PKCE endpoint  ← se intercambian
```

---

## Estrategias de limpieza de historial antes de PR

### El flujo recomendado

```bash
# 1. Durante el desarrollo: commits frecuentes, sin preocuparse del mensaje
$ git commit -m "wip"
$ git commit -m "fix"
$ git commit -m "más fixes"
$ git commit -m "ok creo que ya funciona"

# 2. Antes de abrir el PR: limpiar el historial
$ git rebase -i origin/main

# 3. En el editor: squash/fixup todos los WIP commits en commits atómicos bien descritos
# Ejemplo: 8 commits de WIP → 2 commits limpios

# 4. Resultado: PR con historial profesional
```

### Commits atómicos

Un commit atómico es aquel que:
- Implementa un solo cambio lógico
- Compila y pasa todos los tests por sí solo
- Tiene un mensaje que explica completamente el cambio

Los commits atómicos permiten hacer `git bisect` efectivo y `git revert` quirúrgico.

---

## git commit --amend: el rebase de un solo commit

`--amend` reescribe el último commit. Útil para correcciones rápidas antes de hacer push.

```bash
# Añadir cambios olvidados al último commit
$ vim src/forgotten_file.py
$ git add src/forgotten_file.py
$ git commit --amend --no-edit   # --no-edit: no cambia el mensaje

# Corregir el mensaje del último commit
$ git commit --amend -m "feat(auth): implement OAuth2 PKCE flow correctly"

# ⚠️ --amend cambia el SHA-1. Si ya hiciste push, necesitarás force push.
```

---

## Reflog como red de seguridad del rebase

El reflog registra todos los movimientos de HEAD, incluyendo los del rebase. Si un rebase sale mal, siempre puedes volver al estado anterior:

```bash
$ git rebase -i HEAD~10
# ¡Algo salió muy mal!

$ git reflog
a3f9c2b HEAD@{0}: rebase (finish): returning to refs/heads/feature/oauth2
d8e4f0c HEAD@{1}: rebase (pick): feat: add OAuth2 PKCE endpoint
...
9e4f2a1 HEAD@{10}: rebase (start): checkout HEAD~10

# Antes del rebase estábamos en:
$ git reset --hard HEAD@{10}
# Volvemos al estado exacto pre-rebase
```

---

## Comparación final: cuándo usar cada uno

| Situación | Herramienta recomendada |
|-----------|------------------------|
| Integrar `main` en tu feature branch | `git rebase origin/main` |
| Mergear un PR aprobado | Merge commit o squash (decide el equipo) |
| Limpiar commits antes del PR | `git rebase -i` |
| Hotfix urgente que va a `main` | Merge directo (sin rebase) |
| Mantener rama sincronizada | `git pull --rebase` |
| Nunca | Rebase de `main` o cualquier rama compartida |

El siguiente módulo usa Git como herramienta de debugging: `git bisect` y `git blame` para localizar regresiones.
