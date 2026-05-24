# 01 · Fundamentos: El Modelo de Tres Áreas

## Las tres áreas de Git

Todo trabajo en Git ocurre en tres áreas conceptualmente distintas. Confundirlas es la fuente de la mayoría de los errores de principiante.

```
┌──────────────────┐    git add     ┌──────────────────┐    git commit    ┌──────────────────┐
│  Working         │ ─────────────► │  Staging Area    │ ───────────────► │  Repository      │
│  Directory       │                │  (Index)         │                  │  (.git)          │
│                  │ ◄───────────── │                  │ ◄─────────────── │                  │
└──────────────────┘  git restore   └──────────────────┘  git restore     └──────────────────┘
                                                           --staged
```

### Working Directory

El working directory es la vista del sistema de ficheros que ves en tu disco. Es donde editas código. Los cambios aquí son **volátiles**: si eliminas un fichero y no lo has commiteado, lo pierdes.

Git llama a este área también "working tree".

### Staging Area (Index)

El staging area (también llamado "index") es un buffer intermedio entre tu working directory y el repositorio. Es un concepto que SVN no tiene y que muchos sistemas más simples omiten.

**¿Por qué existe el staging area?**

Permite construir commits con precisión quirúrgica. Puedes tener diez ficheros modificados en tu working directory y elegir exactamente qué cambios van en el próximo commit. Esto es crítico para mantener un historial limpio.

```bash
# Tienes modificados: auth.py, database.py, config.py
# Solo quieres commitear los cambios de auth.py

$ git add auth.py
$ git commit -m "fix: validate JWT expiration on refresh"
# database.py y config.py siguen modificados pero no en el commit
```

El staging area también permite commitear partes de un fichero:

```bash
$ git add -p auth.py   # modo interactivo: elige qué hunks incluir
```

### Repository (.git)

El repositorio es la base de datos de objetos de Git. Vive en el directorio `.git` en la raíz del proyecto. Contiene todos los commits, blobs, trees y referencias. Nunca debes editar esta carpeta manualmente.

---

## HEAD: el puntero al estado actual

HEAD es un puntero especial que indica "dónde estás ahora". Normalmente apunta a una rama, que a su vez apunta al commit más reciente de esa rama.

```
HEAD → main → commit D → commit C → commit B → commit A
```

Cuando haces un nuevo commit, la rama avanza automáticamente:

```
antes:  HEAD → main → D
commit: HEAD → main → E  (E apunta a D como padre)
```

### Detached HEAD

Si haces checkout directamente a un commit (no a una rama), HEAD apunta al commit directamente:

```bash
$ git checkout a3f9c2b
# HEAD está ahora en a3f9c2b
```

Esto se llama "detached HEAD state". Puedes explorar el código, incluso hacer commits, pero esos commits no están vinculados a ninguna rama. Si cambias de rama, los perderás (a menos que crees una rama primero).

```bash
# Si hiciste commits en detached HEAD y quieres salvarlos:
$ git branch rescue-branch   # crea una rama desde HEAD actual
```

---

## El ciclo de vida de los ficheros

Git clasifica los ficheros en cuatro estados:

```
Untracked → Staged (new) → Committed
              ↑
Modified  → Staged (modified) → Committed
              ↑
Deleted   → Staged (deleted) → Committed
```

### Estados en detalle

**Untracked:** Git no sabe de la existencia de este fichero. Acaba de crearse o fue añadido explícitamente a `.gitignore`.

**Modified:** Git conoce el fichero (está en el repositorio), pero su contenido en el working directory difiere del último commit.

**Staged:** El fichero (o los cambios en él) están en el staging area, listos para el próximo commit.

**Committed:** Los cambios están en el repositorio permanentemente.

```bash
$ git status   # muestra el estado de todos los ficheros
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   src/auth.py          ← staged

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
        modified:   src/database.py      ← modified

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        src/newfeature.py               ← untracked
```

---

## Commits: la unidad fundamental

Un commit en Git contiene:
- Un snapshot del árbol completo (referencia a un objeto tree)
- Referencia al commit padre (o padres)
- Autor y fecha
- Committer y fecha (puede diferir del autor en patches enviados por email)
- Mensaje de commit

```bash
$ git cat-file -p HEAD
tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
parent a3f9c2b1d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9
author Ana García <ana@empresa.com> 1706093472 +0100
committer Ana García <ana@empresa.com> 1706093472 +0100

feat: implement OAuth2 PKCE flow for mobile clients

Adds PKCE (Proof Key for Code Exchange) support to the authorization
endpoint. Required for mobile clients that cannot securely store
client secrets.

Closes #347
```

### Anatomía de un buen mensaje de commit

El formato estándar en equipos profesionales sigue la convención [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <descripción corta>

[cuerpo opcional: explica el "por qué", no el "qué"]

[footer: referencias a issues, breaking changes]
```

**Types comunes:**
- `feat`: nueva funcionalidad
- `fix`: corrección de bug
- `refactor`: cambio de código sin cambio de comportamiento
- `test`: añadir o modificar tests
- `docs`: solo documentación
- `chore`: tareas de mantenimiento (deps, config)
- `perf`: mejora de rendimiento
- `ci`: cambios en CI/CD

**Reglas de calidad:**
1. La primera línea ≤ 72 caracteres
2. Usa imperativo: "add feature" no "added feature"
3. El cuerpo explica el "por qué", no el "qué" (el diff ya muestra el "qué")
4. Referencia los tickets relacionados

```bash
# ❌ Mal
$ git commit -m "fix"
$ git commit -m "update stuff"
$ git commit -m "asjdklasdjkl"

# ✅ Bien
$ git commit -m "fix: prevent race condition in session refresh"
$ git commit -m "feat(auth): add PKCE support for mobile OAuth2 flow"
```

---

## Operaciones básicas y sus efectos

### git add

```bash
$ git add fichero.py          # añade un fichero específico
$ git add src/                # añade un directorio completo
$ git add .                   # añade todo el working directory
$ git add -p                  # modo interactivo, hunk por hunk
$ git add -u                  # añade solo ficheros tracked (no untracked)
```

### git commit

```bash
$ git commit -m "mensaje"     # commit con mensaje inline
$ git commit                  # abre el editor configurado
$ git commit --amend          # modifica el commit más reciente

# ⚠️ --amend reescribe historia. Solo en commits no pusheados.
```

### git restore (Git >= 2.23)

```bash
$ git restore fichero.py           # descarta cambios en working directory
$ git restore --staged fichero.py  # saca del staging area (no modifica el fichero)
$ git restore --source=HEAD~2 fichero.py  # restaura fichero desde 2 commits atrás
```

### git diff

```bash
$ git diff                     # working directory vs staging area
$ git diff --staged            # staging area vs último commit
$ git diff HEAD                # working directory vs último commit
$ git diff main..feature       # diferencia entre dos ramas
$ git diff a3f9c2b..d8e4f0c   # entre dos commits específicos
```

---

## .gitignore: qué no debe entrar en el repositorio

`.gitignore` define patrones de ficheros que Git debe ignorar. Es un fichero de texto en la raíz del repositorio (o en subdirectorios para ignorar localmente).

```gitignore
# Dependencias
node_modules/
vendor/
.venv/

# Artefactos de build
dist/
build/
*.pyc
__pycache__/

# Configuración local
.env
.env.local
*.local

# IDEs
.idea/
.vscode/
*.swp

# OS
.DS_Store
Thumbs.db

# Secretos (NUNCA deben entrar en el repo)
*.pem
*.key
secrets.yaml
```

⚠️ **Si accidentalmente commiteaste un secreto, no basta con eliminarlo en el siguiente commit.** El secreto sigue en la historia. Necesitas revocar el secreto inmediatamente y usar `git filter-repo` para limpiar la historia. Ver `13-mistakes-and-anti-patterns.md`.

---

## Flujo completo: el primer día de trabajo

```bash
# 1. Clonar el repositorio
$ git clone https://github.com/empresa/proyecto.git
$ cd proyecto

# 2. Verificar en qué rama estás
$ git branch
* main

# 3. Crear una rama para tu tarea
$ git checkout -b feat/user-notifications
# equivalente moderno:
$ git switch -c feat/user-notifications

# 4. Hacer cambios y verificar estado
$ vim src/notifications.py
$ git status

# 5. Añadir al staging area
$ git add src/notifications.py

# 6. Commit con mensaje descriptivo
$ git commit -m "feat(notifications): add email notification service"

# 7. Más trabajo...
$ vim src/notifications.py
$ vim tests/test_notifications.py
$ git add -p  # staging interactivo
$ git commit -m "test(notifications): add unit tests for email service"

# 8. Push de la rama al remoto
$ git push -u origin feat/user-notifications
# -u establece el upstream tracking

# 9. Crear Pull Request desde la interfaz web (GitHub/GitLab)
```

---

## Resumen de estados y transiciones

```
Untracked ──git add──► Staged(new) ──git commit──► Committed
                                                        │
                                                    modificas
                                                        │
                                                        ▼
          ◄──git restore──  Staged(mod) ◄──git add── Modified
```

El siguiente módulo explora la estructura interna de `.git`: cómo Git almacena realmente los objetos y por qué el DAG es el modelo correcto para razonar sobre el repositorio.
