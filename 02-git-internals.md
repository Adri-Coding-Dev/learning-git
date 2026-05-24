# 02 · Internos de Git: El Grafo de Objetos

## La estructura de .git

Cuando ejecutas `git init`, Git crea el directorio `.git` con esta estructura:

```
.git/
├── HEAD                 → puntero al branch actual (o commit en detached)
├── config               → configuración local del repo
├── description          → descripción (usada por GitWeb)
├── index                → el staging area (binary)
├── objects/             → la base de datos de objetos
│   ├── info/
│   └── pack/            → objetos empaquetados para eficiencia
├── refs/
│   ├── heads/           → ramas locales
│   │   ├── main
│   │   └── feature-x
│   ├── remotes/         → ramas remotas
│   │   └── origin/
│   │       ├── HEAD
│   │       └── main
│   └── tags/            → tags
└── logs/                → reflog (historial de movimientos de punteros)
    ├── HEAD
    └── refs/
```

Cada fichero en `refs/heads/` contiene exactamente un SHA-1: el commit al que apunta esa rama.

```bash
$ cat .git/refs/heads/main
a3f9c2b1d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9ab
```

Una rama en Git es literalmente esto: un fichero con 40 caracteres hexadecimales.

---

## Los cuatro tipos de objetos

Git tiene exactamente cuatro tipos de objetos. Todo en el repositorio es uno de estos cuatro.

### 1. Blob (Binary Large Object)

Un blob almacena el contenido de un fichero. Solo el contenido, sin el nombre ni los permisos.

```bash
$ echo "hello world" | git hash-object --stdin
3b18e512dba79e4c8300dd08aeb37f8e728b8dad

$ echo "hello world" | git hash-object -w --stdin
# -w: escribe el objeto en el repositorio
```

El SHA-1 se calcula sobre: `blob <longitud>\0<contenido>`. Si dos ficheros tienen el mismo contenido, comparten el mismo blob. Git detecta automáticamente este tipo de deduplicación.

```bash
$ git cat-file -t 3b18e512   # muestra el tipo
blob

$ git cat-file -p 3b18e512   # muestra el contenido
hello world
```

### 2. Tree

Un tree es la representación de un directorio. Contiene referencias a blobs (ficheros) y a otros trees (subdirectorios), con permisos y nombres.

```bash
$ git cat-file -p HEAD^{tree}
100644 blob a3f9c2b...  README.md
100644 blob d8e4f0c...  package.json
040000 tree 4b825dc...  src
040000 tree 9e4f2a1...  tests
```

El formato es: `<modo> <tipo> <hash>\t<nombre>`

Modos comunes:
- `100644`: fichero regular
- `100755`: fichero ejecutable
- `120000`: symlink
- `040000`: directorio (tree)

### 3. Commit

Un commit apunta a un tree (el snapshot del repositorio), a su commit padre, y contiene metadata.

```bash
$ git cat-file -p HEAD
tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
parent a3f9c2b1d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9
author Ana García <ana@empresa.com> 1706093472 +0100
committer Ana García <ana@empresa.com> 1706093472 +0100

feat: implement OAuth2 PKCE flow
```

Un merge commit tiene múltiples padres:

```bash
$ git cat-file -p <merge-commit>
tree ...
parent <commit-de-main>
parent <commit-de-feature>
author ...

Merge branch 'feature/oauth2-pkce' into main
```

### 4. Tag (objeto de tag anotado)

Los tags ligeros son solo punteros a commits (como las ramas, pero fijos). Los tags anotados son objetos propios:

```bash
$ git cat-file -p v1.2.0
object a3f9c2b1d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9
type commit
tag v1.2.0
tagger Ana García <ana@empresa.com> 1706093472 +0100

Release 1.2.0: OAuth2 PKCE support, performance improvements
```

---

## El DAG: Directed Acyclic Graph

Los objetos commit forman un DAG. Cada commit tiene referencias a sus padres, formando aristas dirigidas hacia el pasado. El grafo es acíclico porque el SHA-1 de un commit depende del contenido de sus padres: un commit no puede ser su propio ancestro.

```
A ← B ← C ← D ← E (main)
             ↑
             F ← G ← H (feature)
```

Propiedades clave del DAG:
- **Inmutabilidad:** Cambiar cualquier cosa en un commit (mensaje, fecha, contenido, padre) produce un SHA-1 diferente. Los commits son inmutables.
- **Verificabilidad:** Puedes verificar la integridad de todo el historial desde cualquier commit hacia atrás.
- **Topología:** Las operaciones de Git son transformaciones del grafo: merge añade aristas, rebase reescribe nodos.

---

## Cómo se calcula un SHA-1

El hash de un commit es determinista: dado el mismo contenido, siempre produce el mismo hash.

```
SHA-1("commit <longitud>\0tree <tree-hash>\nparent <parent-hash>\nauthor ...\n\n<mensaje>")
```

Consecuencia: si cambias el mensaje de commit, cambias el hash. Si rebaseas (cambia el padre), cambias el hash. Por eso el rebase "reescribe historia": no modifica commits existentes, crea commits nuevos con SHA-1 distintos.

```bash
# Visualizar el grafo de objetos
$ git log --all --oneline --graph --decorate
* a3f9c2b (HEAD -> main) feat: add rate limiting
* d8e4f0c fix: correct token expiration logic
| * 7f3e1a9 (feature/notifications) feat: add email service
| * 2c8b4d5 chore: add notification dependencies
|/
* 9e4f2a1 refactor: extract auth middleware
* 1b6c3d8 init: project scaffold
```

---

## Packfiles: eficiencia a escala

Los objetos individuales (loose objects) son eficientes para escritura pero ineficientes para transferencia y almacenamiento a largo plazo. Git periódicamente (o cuando haces `git gc`) empaqueta objetos en **packfiles**.

Un packfile almacena objetos como deltas entre sí, recuperando eficiencia similar al modelo de diffs para almacenamiento, sin sacrificar la semántica de snapshots para operaciones.

```bash
$ ls .git/objects/pack/
pack-a3f9c2b1d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9.idx   # índice
pack-a3f9c2b1d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9.pack  # datos

$ git count-objects -v   # estadísticas del repositorio
count: 12               # loose objects
size: 48                # KB
in-pack: 1847           # objetos en packfiles
packs: 1
size-pack: 2340         # KB de packfiles
```

---

## El reflog: la red de seguridad

El reflog es un historial de todos los movimientos de referencias (HEAD, branches). Es local, no se pushea. Se limpia automáticamente después de ~90 días.

```bash
$ git reflog
a3f9c2b (HEAD -> main) HEAD@{0}: commit: feat: add rate limiting
d8e4f0c HEAD@{1}: rebase (finish): returning to refs/heads/main
7f3e1a9 HEAD@{2}: rebase (pick): fix: correct token expiration
9e4f2a1 HEAD@{3}: checkout: moving from feature to main
2c8b4d5 HEAD@{4}: commit: chore: add notification dependencies
```

**El reflog salva operaciones que parecen irreversibles.** Si haces un reset hard por error, el commit anterior sigue en el reflog:

```bash
$ git reset --hard HEAD~3   # ¡ups! borré 3 commits
$ git reflog                # encontrar el SHA antes del reset
$ git reset --hard a3f9c2b  # recuperar
```

---

## Verificación de integridad

```bash
# Verificar integridad de la base de datos de objetos
$ git fsck
Checking object directories: 100%
Checking connectivity: done.

# Si hay objetos corruptos o colgantes:
$ git fsck --unreachable   # muestra objetos no referenciados
$ git fsck --dangling      # objetos colgantes (sin referencias)
```

---

## Ejercicio de introspección

Para entender los internos, vale la pena recorrer el grafo manualmente en un repositorio de prueba:

```bash
$ git init test-internals && cd test-internals
$ echo "hello" > README.md
$ git add README.md
$ git commit -m "init"

# 1. Ver el commit HEAD
$ git cat-file -p HEAD

# 2. Seguir el puntero al tree
$ git cat-file -p HEAD^{tree}

# 3. Seguir al blob del README
$ git cat-file -p <blob-hash>

# 4. Ver el fichero del staging area (index)
$ git ls-files --stage

# 5. Ver el contenido de refs/heads/main
$ cat .git/refs/heads/main

# 6. Ver a dónde apunta HEAD
$ cat .git/HEAD
```

Este ejercicio convierte Git de caja negra a sistema comprensible. El siguiente módulo construye sobre este fundamento para explicar cómo funcionan las ramas y los modelos de branching en equipos reales.
