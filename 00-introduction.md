# 00 · Introducción: El Problema del Control de Versiones

## El problema que Git resuelve

Antes de entender Git, hay que entender el problema que justifica su existencia.

Imagina que trabajas en una base de código con otras quince personas. Cada una modifica ficheros distintos, a veces los mismos ficheros, en distintos momentos. Sin un sistema de control de versiones, el flujo de trabajo colapsa en tres patrones disfuncionales:

**Patrón 1: El directorio compartido.**
Un servidor NFS, una carpeta de Dropbox, un repositorio SVN centralizado. Quien guarda último, gana. El historial no existe. Los conflictos se resuelven a mano o se ignoran. La trazabilidad es imposible.

**Patrón 2: El email de archivos.**
`v2_final_DEFINITIVO_revisado_juan.zip`. Cualquier equipo que haya operado así reconoce inmediatamente el problema: no hay una fuente de verdad, el merge es manual, y reconstruir qué pasó hace tres semanas es arqueología.

**Patrón 3: El lock exclusivo.**
Sistemas como CVS o Perforce en modo lock: antes de editar un fichero, lo "reservas" y nadie más puede tocarlo. Funciona para equipos pequeños con archivos grandes (assets de videojuegos, por ejemplo), pero escala mal y es incompatible con el trabajo en paralelo.

Git fue diseñado para resolver estos problemas de forma diferente: **distribución, velocidad y modelado explícito de la historia**.

---

## Historia y contexto

Git fue creado por Linus Torvalds en 2005 para gestionar el desarrollo del kernel de Linux, después de que la comunidad perdiera el acceso a BitKeeper (el sistema propietario que usaban hasta entonces).

Los requisitos iniciales eran explícitos:
- Velocidad
- Diseño simple
- Soporte robusto para desarrollo no lineal (miles de ramas en paralelo)
- Totalmente distribuido
- Capaz de manejar proyectos grandes como el kernel de Linux con eficiencia

Estos requisitos explican decisiones de diseño que a veces parecen extrañas desde fuera: el modelo de objetos inmutables, el hashing SHA-1, la ausencia de un servidor central obligatorio.

---

## Git vs otros sistemas de control de versiones

### SVN (Subversion) — centralizado

SVN mantiene un servidor central autoritativo. Los commits van al servidor. El historial vive en el servidor. Si no tienes red, no puedes commitear.

Git es **distribuido**: cada clon es un repositorio completo con toda la historia. Puedes commitear sin red. El "servidor central" (GitHub, GitLab, Bitbucket) es una convención, no una arquitectura obligatoria.

### Mercurial — distribuido, modelo similar

Mercurial y Git son conceptualmente similares. Ambos distribuidos, ambos basados en snapshots, ambos con hashing. Las diferencias son principalmente en la interfaz y en algunas decisiones de diseño (Mercurial es más conservador con la reescritura de historia). Git ganó la adopción masiva.

### Perforce — centralizado, optimizado para assets binarios

Perforce escala bien con archivos grandes y binarios (motores de videojuegos, por ejemplo). Git tiene dificultades con binarios grandes sin extensiones como Git LFS. Para código fuente texto, Git es superior en todos los aspectos relevantes.

---

## El modelo conceptual fundamental: snapshots vs diffs

Esta es la distinción más importante para construir el modelo mental correcto.

### El modelo de diffs (SVN, CVS, patches)

Un sistema basado en diffs almacena la versión inicial de un fichero y luego una secuencia de cambios (diffs) que, aplicados en orden, reconstruyen cualquier versión.

```
v1: archivo completo
v2: patch(v1 → v2)
v3: patch(v2 → v3)
v4: patch(v3 → v4)
```

Para obtener v4, aplicas todos los patches en secuencia. Para obtener v2, aplicas solo el primero.

**Ventaja:** eficiencia en almacenamiento si los cambios son pequeños.
**Desventaja:** el cálculo de cualquier versión requiere recorrer la cadena desde el inicio. El branching es caro. La fusión de cambios no lineales es compleja.

### El modelo de snapshots (Git)

Git almacena snapshots completos del estado del repositorio en cada commit.

```
commit A: snapshot completo del repo en t=0
commit B: snapshot completo del repo en t=1
commit C: snapshot completo del repo en t=2
```

Cada snapshot es una foto del árbol de directorios completo. Si un fichero no cambió entre commits, Git no lo duplica: almacena una referencia al mismo objeto. Esto hace el modelo eficiente en espacio sin sacrificar la simplicidad conceptual.

**La consecuencia directa:** checkout de cualquier commit es una operación de tiempo constante (O(1) en número de commits). No hay que "reproducir" nada. Git simplemente lee el snapshot.

---

## El grafo subyacente

Los commits en Git forman un **Directed Acyclic Graph (DAG)**. Cada commit apunta a su commit padre (o padres, en el caso de un merge commit). Las aristas van hacia atrás en el tiempo.

```
A ← B ← C ← D (main)
         ↑
         E ← F (feature)
```

En este grafo:
- `D` es el commit más reciente de `main`
- `F` es el commit más reciente de `feature`
- Ambas ramas comparten la historia hasta `C`
- `C` es el **merge base** de estas dos ramas

Operaciones como `merge`, `rebase`, `cherry-pick` y `bisect` son operaciones sobre este grafo. Entenderlas como tales elimina la magia y hace el comportamiento predecible.

---

## Por qué esto importa en un entorno profesional

En un equipo de ingeniería:

- **Trazabilidad:** Cada línea de código puede vincularse al commit que la introdujo, al PR donde fue revisada, y al ticket que la justifica.
- **Reversibilidad:** Cualquier estado del repositorio puede recuperarse. Ningún error es permanente si el commit existe.
- **Paralelismo:** Múltiples equipos pueden trabajar en aislamiento y fusionar sus cambios de forma controlada.
- **Automatización:** Git es el trigger de todos los pipelines de CI/CD modernos. El grafo de commits define qué se construye, qué se testea, qué se despliega.

El siguiente fichero entra en los fundamentos operativos: qué son el working directory, el staging area y cómo funciona el ciclo de vida de un commit.
