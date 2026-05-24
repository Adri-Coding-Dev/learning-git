# Git Mastery: De Junior a Ingeniero Senior

> **Filosofía central:** Git no es un historial lineal de cambios. Es un grafo acíclico dirigido (DAG) de snapshots inmutables. Entender esto cambia fundamentalmente cómo razonas sobre ramas, merges, rebases y conflictos.

---

## ¿Qué es este repositorio?

Este repositorio es un programa de formación técnica en Git diseñado para desarrolladores que quieren operar con fluidez en entornos profesionales reales: equipos con CI/CD, code review obligatorio, branching strategies definidas y alta frecuencia de integración.

No es una lista de comandos. Es un modelo mental completo.

---

## ¿Qué aprenderás?

Al completar este programa serás capaz de:

- Razonar sobre el estado interno de un repositorio a nivel de objetos (blobs, trees, commits)
- Diseñar e implementar branching strategies adaptadas a cada tipo de equipo
- Resolver conflictos complejos con criterio, no por ensayo y error
- Reescribir historia de forma segura y con propósito
- Usar Git como herramienta de debugging para localizar regresiones
- Integrar Git con pipelines de CI/CD y sistemas de code review
- Operar con eficiencia en repositorios a escala (monorepos, shallow clones, sparse checkout)
- Identificar y evitar los antipatrones más destructivos en equipos profesionales

---

## Orden de lectura recomendado

```
00-introduction.md          → Por qué Git. El problema que resuelve.
01-fundamentals.md          → Área de trabajo, staging, commits, HEAD
02-git-internals.md         → El grafo interno: blobs, trees, DAG
03-branching-models.md      → Git Flow, GitHub Flow, Trunk Based Development
04-basic-workflow.md        → El ciclo diario de trabajo
05-advanced-workflows.md    → Hotfixes, releases, backporting, rollbacks
06-pull-requests-and-code-review.md  → PRs en contexto empresarial
07-conflict-resolution.md   → Conflictos: tipos, resolución, estrategia
08-rebase-and-history.md    → Merge vs rebase. Interactive rebase.
09-debugging-with-git.md    → bisect, blame, análisis de regresiones
10-ci-cd-integration.md     → Git como trigger de pipelines
11-git-at-scale.md          → Monorepos, shallow clones, CODEOWNERS
12-real-world-scenarios.md  → Simulaciones completas de situaciones reales
13-mistakes-and-anti-patterns.md  → Errores que destruyen equipos
14-cheatsheet.md            → Referencia rápida por categoría

exercises/01-basics.md      → Práctica: commits y ramas
exercises/02-conflicts.md   → Práctica: conflictos guiados
exercises/03-rebase-scenarios.md  → Práctica: reescritura de historia
exercises/04-team-simulation.md   → Práctica: multi-desarrollador
```

---

## El modelo mental que necesitas antes de empezar

La mayoría de los problemas con Git vienen de pensar en él como un sistema de archivos con historial de cambios, similar a Google Drive o Dropbox. Esa analogía es incorrecta y genera confusión sistemática.

**Git almacena snapshots, no diffs.**

Cada commit es una fotografía completa del repositorio en un momento dado, identificada por un hash SHA-1 de 40 caracteres. Los commits apuntan a sus padres. Las ramas son simplemente punteros móviles a commits. HEAD es un puntero al puntero actual.

Cuando internalizas esto, preguntas como "¿qué hace `git rebase`?" o "¿por qué hay un conflicto aquí?" tienen respuestas claras y predecibles.

---

## Prerequisitos

- Acceso a terminal con Git instalado (`git --version` >= 2.30)
- Editor de texto configurado (`git config --global core.editor`)
- Conocimiento básico de línea de comandos (navegación de directorios, variables de entorno)

No se requiere experiencia previa con Git, pero sí se asume madurez técnica para procesar conceptos abstractos desde el principio.

---

## Cómo usar los ejercicios

Cada archivo en `exercises/` incluye instrucciones paso a paso y objetivos verificables. Se recomienda ejecutar los ejercicios en un repositorio temporal creado específicamente para cada uno, nunca en código de producción.

```bash
mkdir ~/git-practice && cd ~/git-practice
git init
```

---

## Convenciones en este repositorio

- Los bloques de código con `$` indican comandos de shell
- Los bloques sin `$` muestran output esperado o contenido de archivos
- Las notas marcadas con ⚠️ indican errores comunes o comportamientos contraintuitivos
- Las notas marcadas con 💡 indican decisiones de diseño que vale la pena entender en profundidad
