# 06 · Pull Requests y Code Review

## El PR como unidad de trabajo profesional

Un Pull Request (PR) —llamado Merge Request (MR) en GitLab— no es solo un mecanismo técnico para mergear código. En un equipo profesional, es la unidad fundamental de colaboración asíncrona.

Un PR bien gestionado:
- Documenta el "por qué" de un cambio para el equipo actual y para el futuro
- Es el punto de integración de CI/CD: tests, linting, análisis estático
- Es el canal de transferencia de conocimiento entre desarrolladores
- Crea un registro permanente de decisiones de diseño

---

## Anatomía de un PR profesional

### Título

El título debe seguir la misma convención que los commits (Conventional Commits):

```
feat(auth): implement OAuth2 PKCE flow for mobile clients
fix(reports): correct page numbering when PDF has >100 pages
chore(deps): upgrade webpack to 5.x
```

### Descripción

Una buena descripción de PR responde estas preguntas:

```markdown
## ¿Qué hace este PR?

Implementa el flujo PKCE (Proof Key for Code Exchange) para clientes
móviles que no pueden almacenar secretos de cliente de forma segura.

## ¿Por qué?

Los clientes iOS y Android no tienen un entorno seguro para almacenar
el `client_secret`. PKCE resuelve esto usando un code_verifier/
code_challenge generado en cada petición.

RFC 7636: https://tools.ietf.org/html/rfc7636

## ¿Cómo se prueba?

1. `cd tests && python -m pytest tests/auth/test_pkce.py -v`
2. Usar el Postman collection en `/docs/postman/oauth2-pkce.json`
3. Flow manual: abrir la app móvil en staging y autenticarse

## ¿Hay cambios en la API o la BD?

- Nueva columna `pkce_challenge` en `oauth_sessions` (migración incluida)
- Nuevo endpoint: `POST /oauth/token` ahora acepta `code_verifier`

## Checklist

- [x] Tests unitarios añadidos/actualizados
- [x] Tests de integración pasan
- [x] Documentación actualizada
- [x] Migration script probado en staging
- [ ] Feature flag configurado en LaunchDarkly (pendiente DevOps)
```

---

## Tamaño del PR: el factor más importante

**El tamaño de un PR es el mayor predictor de la calidad del review.**

Un estudio de SmartBear encontró que los revisores efectivos no pueden revisar más de 200-400 líneas de código en una sesión. Más allá de eso, el cerebro empieza a aprobar sin examinar.

```
≤ 200 líneas:   Review profundo posible. Bugs se encuentran.
200-400 líneas: Review decente con esfuerzo.
400-800 líneas: Review superficial. El revisor busca patrones obvios.
> 800 líneas:   LGTM por agotamiento. Los bugs pasan.
```

### Cómo mantener PRs pequeños

**Estrategia 1: Stack de PRs**

Divide la feature en capas y abre PRs que dependen entre sí:

```
PR #1: Añadir schema de base de datos (migración)
PR #2: Añadir capa de repositorio (depende de #1)
PR #3: Añadir lógica de negocio (depende de #2)
PR #4: Añadir endpoints REST (depende de #3)
PR #5: Añadir frontend (depende de #4)
```

**Estrategia 2: Feature flags**

Mergea código incompleto pero desactivado. La feature se completa en main a lo largo de múltiples PRs pequeños.

**Estrategia 3: Separar refactoring de features**

Nunca mezcles refactoring y nueva funcionalidad en el mismo PR. Si necesitas refactorizar para añadir una feature, son dos PRs separados.

---

## El proceso de CI checks

Todo PR en un equipo profesional pasa por un pipeline de CI antes de poder mergearse:

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks
on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install ruff
      - run: ruff check src/

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: pytest tests/ --cov=src --cov-report=xml
      - uses: codecov/codecov-action@v3

  type-check:
    runs-on: ubuntu-latest
    steps:
      - run: mypy src/ --strict

  security:
    runs-on: ubuntu-latest
    steps:
      - run: bandit -r src/ -ll

  size-check:
    runs-on: ubuntu-latest
    steps:
      - name: Check PR size
        run: |
          LINES=$(git diff origin/main --stat | tail -1 | awk '{print $4}')
          if [ "$LINES" -gt 600 ]; then
            echo "::warning::PR is large ($LINES lines). Consider splitting."
          fi
```

Los checks más comunes:
- **Lint:** estilo de código (ruff, eslint, rubocop)
- **Tests:** cobertura mínima, tests que no pasan bloquean el merge
- **Type checking:** mypy, TypeScript, Flow
- **Security scanning:** SAST (Bandit, Semgrep, Snyk)
- **Dependency audit:** vulnerabilidades en dependencias
- **Build:** que el código compila/se construye

---

## Realizar un code review efectivo

### Qué buscar

**Nivel 1: Correctitud**
- ¿El código hace lo que dice que hace?
- ¿Hay edge cases no cubiertos?
- ¿Los tests cubren los casos importantes?
- ¿Hay posibles race conditions o problemas de concurrencia?

**Nivel 2: Diseño**
- ¿La abstracción tiene sentido?
- ¿Viola principios de SOLID, DRY, KISS?
- ¿La interfaz pública es razonable?
- ¿Hay deuda técnica siendo introducida?

**Nivel 3: Legibilidad**
- ¿Los nombres de variables/funciones son descriptivos?
- ¿Los comentarios explican el "por qué" no el "qué"?
- ¿El código es comprensible sin contexto adicional?

**Nivel 4: Performance y seguridad**
- ¿Hay queries N+1?
- ¿Hay datos sensibles expuestos en logs?
- ¿Hay inputs no sanitizados?

### Cómo dar feedback

El feedback de code review tiene un coste social. La forma importa tanto como el contenido.

```
# ❌ Feedback que daña la cultura
"Esto está mal."
"¿Por qué harías esto?"
"Usa un Map, es obvio."

# ✅ Feedback constructivo
"Creo que aquí hay un edge case: si `user` es null, 
 la línea 42 lanzará una NullPointerException. 
 ¿Qué te parece añadir una verificación?"

"Sugerencia: podríamos usar un Map aquí para O(1) en lugar de O(n).
 No bloqueante, pero mejoraría el rendimiento con listas grandes."

"Pregunta: ¿por qué elegiste esta aproximación en lugar de usar
 el servicio de notificaciones existente? Quizás me falta contexto."
```

Usa prefijos para clasificar tus comentarios:
- `[blocking]`: debe resolverse antes del merge
- `[suggestion]`: mejora opcional, no bloquea
- `[question]`: genuina pregunta de comprensión
- `[nit]`: detalle menor (typo, formato)
- `[praise]`: reconocer buenas decisiones

### Responder a feedback

```
# En el hilo del comentario:
"Tienes razón. He añadido la verificación de null en el commit 
 a3f9c2b. ¿Puedes revisarlo?"

"Buen punto sobre el Map. He refactorizado en el commit d8e4f0c."

"La razón es que el servicio de notificaciones no soporta 
 webhooks externos todavía (issue #456). He añadido un comentario
 en el código explicando esto."
```

Nunca respondas simplemente "OK" o "hecho" sin explicar qué hiciste.

---

## Estrategias de merge

GitHub/GitLab ofrecen tres estrategias para mergear un PR:

### Merge commit (`--no-ff`)

```
main: A - B - C - - - - - - F (merge commit)
                  \         /
feature:           D - E --/
```

Preserva el historial completo. El merge commit documenta cuándo se integró la feature. Útil cuando el historial de la rama tiene valor narrativo.

### Squash and merge

```
main: A - B - C - D' (squash commit)
                   ↑
                   D' contiene todos los cambios de D, E, F del feature branch
```

Todos los commits de la feature se comprimen en uno solo en `main`. El historial de `main` queda limpio y lineal. Los commits intermedios del feature branch (WIP, fixes de typos) desaparecen.

**Cuándo usar squash:** La mayoría de equipos con GitHub Flow lo prefieren. Un PR = un commit en main.

### Rebase and merge

```
main antes: A - B - C
feature:    A - B - C - D - E - F

main después: A - B - C - D' - E' - F'
```

Los commits del feature branch se reaplican sobre main con nuevos SHA-1. No hay merge commit. El historial es lineal. Los commits individuales se preservan (a diferencia de squash).

**Cuándo usar rebase:** Cuando quieres historial lineal pero los commits individuales tienen valor (bien escritos, atómicos).

---

## Draft PRs y la cultura de feedback temprano

Un Draft PR (o WIP PR en GitLab) señala que el trabajo está en progreso y no está listo para review final. Es una herramienta para:

- Obtener feedback de arquitectura antes de implementar todo
- Compartir progreso con el equipo
- Que el CI empiece a correr antes del review

```bash
# Al hacer push, crear el PR como draft desde la UI
# O con el CLI de GitHub:
$ gh pr create --draft --title "feat: PKCE flow" --body "WIP"
```

La regla de oro: **abre el PR antes de que estés listo para el merge.** Feedback temprano es más barato que feedback tardío.

---

## CODEOWNERS: review automático por área

El archivo `.github/CODEOWNERS` asigna revisores automáticos según los archivos modificados:

```
# Cualquier cambio en la raíz requiere review del tech lead
*       @tech-lead

# Cambios en auth requieren review del equipo de seguridad
src/auth/    @security-team @tech-lead

# Cambios en la API pública requieren review de múltiples personas
src/api/     @backend-team @api-design-committee

# Cambios en CI/CD requieren review de DevOps
.github/     @devops-team
*.yml        @devops-team
```

El siguiente módulo aborda el tema más temido: resolución de conflictos.
