# 07 · Resolución de Conflictos

## Por qué ocurren los conflictos

Un conflicto en Git ocurre cuando dos commits modifican la misma parte del mismo fichero de formas incompatibles, y Git no puede determinar automáticamente cuál versión debe prevalecer.

Git puede resolver automáticamente muchos casos: si una rama modifica la línea 10 y otra modifica la línea 50, Git simplemente aplica ambos cambios. El conflicto aparece cuando ambas ramas tocan el mismo bloque de líneas.

```
Commit A: "return user.id"
Commit B: "return user.uuid"
Commit C: "return user.external_id"

# B y C parten de A y modifican la misma línea → CONFLICTO al mergear B y C
```

---

## Tipos de conflictos

### 1. Conflicto de contenido (content conflict)

El más común. Dos ramas modificaron las mismas líneas.

```python
# En main (viene de develop):
def get_user_identifier(user):
    return user.id

# En feature/uuid-migration:
def get_user_identifier(user):
    return user.uuid
```

### 2. Conflicto de borrado vs modificación (delete/modify conflict)

Una rama elimina un fichero que la otra rama ha modificado.

```bash
$ git merge feature/cleanup
CONFLICT (modify/delete): src/utils/legacy_helper.py deleted in
feature/cleanup and modified in HEAD.
```

### 3. Conflicto de renombrado (rename conflict)

Una rama renombra un fichero que la otra ha modificado o también renombrado.

```bash
CONFLICT (rename/rename): src/helpers.py renamed to src/utils.py in
HEAD and to src/lib/helpers.py in feature/restructure.
```

### 4. Conflictos de árbol (tree conflicts)

Conflictos en la estructura de directorios que no son conflictos de contenido puro.

---

## El marcador de conflicto: anatomía

Cuando ocurre un conflicto, Git modifica el fichero afectado con marcadores:

```python
def get_user_identifier(user):
<<<<<<< HEAD
    return user.id
=======
    return user.uuid
>>>>>>> feature/uuid-migration
```

- `<<<<<<< HEAD`: inicio del conflicto. Lo que viene es tu versión actual.
- `=======`: separador entre las dos versiones.
- `>>>>>>> feature/uuid-migration`: fin del conflicto. Lo que viene es la versión de la otra rama.

### Formato diff3 (más contexto)

```bash
$ git config merge.conflictstyle diff3
```

Con `diff3`, ves también el ancestro común (base):

```python
def get_user_identifier(user):
<<<<<<< HEAD
    return user.id
||||||| merged common ancestors
    return user.legacy_id
=======
    return user.uuid
>>>>>>> feature/uuid-migration
```

Ahora ves que ambas ramas partieron de `user.legacy_id`. La migración en `main` fue a `user.id` y en `feature` fue a `user.uuid`. Con esta información es más fácil tomar la decisión correcta.

---

## Proceso de resolución paso a paso

### 1. Iniciar el merge y detectar conflictos

```bash
$ git merge feature/uuid-migration
Auto-merging src/auth/user_service.py
CONFLICT (content): Merge conflict in src/auth/user_service.py
Auto-merging src/models/user.py
CONFLICT (content): Merge conflict in src/models/user.py
Automatic merge failed; fix conflicts and then commit the result.

$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   src/auth/user_service.py
        both modified:   src/models/user.py
```

### 2. Abortar si necesitas más contexto

```bash
# Si no entiendes el conflicto, aborta y busca más información
$ git merge --abort
# El repositorio vuelve al estado pre-merge
```

### 3. Resolver cada fichero conflictivo

Para cada fichero en conflicto:

```bash
# Ver todos los conflictos del fichero
$ grep -n "<<<<<<" src/auth/user_service.py

# Abrir en el editor y resolver manualmente
$ vim src/auth/user_service.py
```

La resolución puede ser:
- **Quedarse con HEAD (tu versión):** eliminar la sección `feature`
- **Quedarse con la rama:** eliminar la sección `HEAD`
- **Combinar ambas:** construir una solución que incorpore ambos cambios
- **Reescribir:** en algunos casos, la resolución correcta no es ninguna de las dos versiones

```python
# Después de resolver:
def get_user_identifier(user):
    # uuid es el nuevo estándar. Fallback a id para compatibilidad.
    return user.uuid or user.id
```

**Elimina todos los marcadores de conflicto.** Si dejas `<<<<<<<` en el fichero, el build fallará.

### 4. Marcar como resuelto y commitear

```bash
$ git add src/auth/user_service.py
$ git add src/models/user.py

$ git status
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

$ git commit
# Git propone un mensaje de merge commit. Puedes añadir contexto:
# "Merge branch 'feature/uuid-migration': resolved uuid vs id conflict
#  using uuid with id as fallback for backward compatibility"
```

---

## Herramientas de resolución

### git mergetool

```bash
$ git mergetool
# Abre la herramienta configurada para cada fichero conflictivo

# Configurar vimdiff
$ git config --global merge.tool vimdiff
$ git config --global mergetool.vimdiff.path vimdiff

# Configurar VS Code
$ git config --global merge.tool vscode
$ git config --global mergetool.vscode.cmd 'code --wait $MERGED'
```

### Comandos de checkout para resolver

```bash
# Quedarse completamente con una versión para un fichero entero
$ git checkout --ours src/auth/user_service.py    # tu versión (HEAD)
$ git checkout --theirs src/auth/user_service.py  # la versión de la otra rama
```

### Ver qué cambió en cada versión

```bash
# Ver qué cambió en HEAD respecto al ancestro común
$ git diff --diff-filter=U --name-only   # solo ficheros con conflictos

# Ver el diff de un fichero conflictivo
$ git log --merge src/auth/user_service.py   # commits que causaron el conflicto
$ git show HEAD:src/auth/user_service.py     # versión en HEAD
$ git show MERGE_HEAD:src/auth/user_service.py  # versión de la rama que mergeas
```

---

## Estrategia profesional para minimizar conflictos

### 1. Integra frecuentemente

El conflicto más fácil de resolver es el que no ocurre. Las ramas de larga duración acumulan divergencia. Rebasear sobre `main` frecuentemente reduce el tamaño de los conflictos.

```bash
# Al inicio de cada sesión de trabajo:
$ git fetch origin
$ git rebase origin/main
```

### 2. Divide el trabajo verticalmente, no horizontalmente

Cuando dos desarrolladores trabajan en la misma área del código, los conflictos son inevitables. La solución de diseño es dividir el trabajo por módulos, no por capas.

```
# Mal: ambos tocan todos los ficheros
Dev A: modifica auth.py, user.py, database.py
Dev B: modifica auth.py, user.py, database.py

# Bien: cada uno tiene dominio claro
Dev A: módulo de autenticación (auth.py, jwt.py, sessions.py)
Dev B: módulo de perfiles (user.py, preferences.py, avatar.py)
```

### 3. Comunica los cambios que afectan a interfaces compartidas

Si vas a renombrar una función o cambiar la firma de una API interna, avisa al equipo antes de mergear. Los conflictos de API son los más difíciles de resolver porque requieren entender ambos lados.

### 4. Tests como guía de resolución

Cuando tienes un conflicto complejo y no estás seguro de cuál versión es la correcta, los tests son tu guía:

```bash
$ git merge feature/complex-changes
# Conflictos en múltiples ficheros
# Resolver los conflictos
$ python -m pytest tests/ -x   # -x: para en el primer fallo
# Iterar hasta que todos los tests pasen
```

---

## Conflicto real: ejemplo completo

**Escenario:** El equipo de backend y el equipo de seguridad modificaron simultáneamente el módulo de autenticación.

Backend añadió soporte para autenticación con magic links (en `feature/magic-links`). El equipo de seguridad refactorizó la validación de tokens para ser más estricta (en `feature/security-hardening`).

```bash
$ git checkout main
$ git merge feature/security-hardening   # sin conflictos, merge limpio
$ git merge feature/magic-links          # CONFLICTOS
```

```python
# src/auth/token_validator.py después del merge
class TokenValidator:
<<<<<<< HEAD
    def validate(self, token: str, strict: bool = True) -> ValidationResult:
        """Validate token with optional strict mode (security hardening)."""
        if strict:
            return self._strict_validate(token)
        return self._basic_validate(token)
||||||| merged common ancestors
    def validate(self, token: str) -> bool:
        """Validate token authenticity."""
        return self._check_signature(token)
=======
    def validate(self, token: str, token_type: str = "jwt") -> bool:
        """Validate token. Supports jwt and magic_link types."""
        if token_type == "magic_link":
            return self._validate_magic_link(token)
        return self._check_signature(token)
>>>>>>> feature/magic-links
```

**Resolución:** Ambos cambios son válidos y deben combinarse:

```python
class TokenValidator:
    def validate(
        self,
        token: str,
        token_type: str = "jwt",
        strict: bool = True
    ) -> ValidationResult:
        """Validate token with type support and configurable strictness.
        
        Args:
            token: The token string to validate
            token_type: 'jwt' or 'magic_link'
            strict: If True, applies security-hardened validation rules
        """
        if token_type == "magic_link":
            return self._validate_magic_link(token, strict=strict)
        if strict:
            return self._strict_validate(token)
        return self._basic_validate(token)
```

Después de resolver:

```bash
$ git add src/auth/token_validator.py
$ python -m pytest tests/auth/ -v   # verificar que los tests pasan
$ git commit -m "merge: combine security hardening and magic link token support

Resolved conflict in TokenValidator.validate() by merging both
parameter additions (token_type from magic-links, strict from
security-hardening). Both features are fully functional."
```

El siguiente módulo cubre rebase e historial interactivo, que son las herramientas más poderosas —y más peligrosas— de Git.
