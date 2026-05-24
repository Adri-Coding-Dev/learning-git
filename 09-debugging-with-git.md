# 09 · Debugging con Git

## Git como herramienta de análisis

Git no es solo un sistema de control de versiones: es una base de datos del historial de cambios que puede usarse para responder preguntas de debugging críticas:

- ¿En qué commit se introdujo este bug?
- ¿Quién modificó esta línea y por qué?
- ¿Qué cambió entre la versión que funcionaba y la que falla?
- ¿Cuándo funcionó esto por última vez?

---

## git bisect: búsqueda binaria de regresiones

`git bisect` implementa búsqueda binaria en el historial de commits para encontrar el commit exacto que introdujo un bug. Es la herramienta más infrautilizada de Git.

### Motivación

Si tienes 1000 commits entre "funciona" y "está roto", probar cada uno sería impracticable. La búsqueda binaria reduce el problema a log₂(1000) ≈ 10 pruebas.

### Bisect manual

```bash
# ESCENARIO: El sistema de pagos falla. Funcionaba hace 3 semanas.
# Tenemos ~300 commits entre entonces y ahora.

# 1. Iniciar la sesión de bisect
$ git bisect start

# 2. Marcar el estado actual como "malo"
$ git bisect bad                    # HEAD está roto
# o: $ git bisect bad HEAD

# 3. Marcar el último commit conocido como "bueno"
$ git bisect good v2.1.0            # el tag de hace 3 semanas
# o por fecha: $ git bisect good "2024-01-15"
# o por SHA: $ git bisect good a3f9c2b

# Git hace checkout automáticamente al commit del punto medio:
# Bisecting: 149 revisions left to test after this
# [d8e4f0c...] feat: refactor payment processor

# 4. Probar el commit actual
$ python -m pytest tests/payments/ -x
# ¿Funciona? → git bisect good
# ¿No funciona? → git bisect bad

$ git bisect good   # este commit está bien
# Bisecting: 74 revisions left to test
# [7f3e1a9...] chore: update stripe SDK

$ git bisect bad    # este commit está mal
# Bisecting: 36 revisions left to test
# ...

# Repetir hasta que bisect identifique el commit culpable:
# 7f3e1a9 is the first bad commit
# commit 7f3e1a9d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9ab
# Author: Pedro López <pedro@empresa.com>
# Date:   Mon Jan 22 14:23:11 2024
#
#     chore: update stripe SDK to v12.0

# 5. Terminar la sesión (Git vuelve a HEAD)
$ git bisect reset
```

### Bisect automático

Si tienes un script que devuelve 0 (éxito) o non-zero (fallo), bisect puede ejecutarse completamente automático:

```bash
# Script de prueba: test_payment.sh
#!/bin/bash
python -m pytest tests/payments/test_stripe_integration.py -x --tb=no -q
# retorna 0 si pasa, 1 si falla

$ git bisect start
$ git bisect bad HEAD
$ git bisect good v2.1.0
$ git bisect run ./test_payment.sh

# Git hace bisect automáticamente y reporta el commit culpable
# running: ./test_payment.sh
# ...
# 7f3e1a9 is the first bad commit
```

### Bisect con casos más complejos

```bash
# Skip un commit que no puedes compilar (código roto temporalmente)
$ git bisect skip

# Skip un rango de commits
$ git bisect skip v2.1.3..v2.1.5

# Ver el log de la sesión de bisect
$ git bisect log

# Reproducir la sesión (útil para documentar)
$ git bisect replay bisect.log
```

---

## git blame: trazabilidad línea por línea

`git blame` muestra, para cada línea de un fichero, quién la escribió, en qué commit y cuándo.

```bash
$ git blame src/payments/stripe_handler.py
^a3f9c2b (Ana García     2024-01-10 09:15:33 +0100  1) import stripe
^a3f9c2b (Ana García     2024-01-10 09:15:33 +0100  2)
7f3e1a9d (Pedro López    2024-01-22 14:23:11 +0100  3) stripe.api_key = config.STRIPE_KEY
7f3e1a9d (Pedro López    2024-01-22 14:23:11 +0100  4) stripe.api_version = "2024-01-01"  # Breaking change!
^a3f9c2b (Ana García     2024-01-10 09:15:33 +0100  5)
d8e4f0c1 (María Sánchez  2024-01-18 11:42:07 +0100  6) def process_payment(amount: int, currency: str) -> PaymentResult:
```

El `^` al inicio indica commits del primer commit del fichero.

```bash
# Blame con más contexto
$ git blame -L 40,60 src/payments/stripe_handler.py   # solo líneas 40-60
$ git blame -w src/payments/stripe_handler.py          # ignorar cambios de whitespace
$ git blame -M src/payments/stripe_handler.py          # detectar líneas movidas dentro del fichero
$ git blame -C src/payments/stripe_handler.py          # detectar líneas copiadas de otros ficheros

# Blame de un commit específico (cómo era el fichero en ese momento)
$ git blame v2.1.0 -- src/payments/stripe_handler.py
```

### Flujo típico de debugging con blame

```bash
# 1. Encontrar la línea problemática
$ grep -n "api_version" src/payments/stripe_handler.py
4: stripe.api_version = "2024-01-01"

# 2. Ver quién la escribió y en qué commit
$ git blame -L 4,4 src/payments/stripe_handler.py
7f3e1a9d (Pedro López 2024-01-22 14:23:11 +0100 4) stripe.api_version = "2024-01-01"

# 3. Ver el contexto completo de ese commit
$ git show 7f3e1a9d
# Muestra el diff completo del commit

# 4. Ver el PR/MR asociado (si el mensaje incluye el número)
$ git log 7f3e1a9d --format="%H %s %b"
# Buscar "Closes #" o "Fixes #" en el mensaje

# 5. Investigar por qué se tomó esa decisión
$ git log --all --oneline --follow src/payments/stripe_handler.py
# Ver el historial completo del fichero, incluyendo renombrados
```

---

## git log: análisis avanzado del historial

```bash
# Búsqueda en mensajes de commit (útil para encontrar dónde se implementó algo)
$ git log --grep="stripe" --oneline

# Búsqueda por autor
$ git log --author="Pedro" --oneline --since="2024-01-01"

# Commits que modificaron un fichero específico
$ git log --oneline -- src/payments/stripe_handler.py

# Commits que modificaron una función específica (requiere configuración de driver)
$ git log -L :process_payment:src/payments/stripe_handler.py

# Buscar en el contenido del código (pickaxe)
$ git log -S "stripe.api_version" --oneline   # commits que añadieron/eliminaron esa cadena
$ git log -G "api_version.*2024" --oneline    # commits cuyo diff matchea ese regex

# Ver todos los cambios en un fichero a lo largo del tiempo
$ git log -p src/payments/stripe_handler.py

# Estadísticas de cambios por fichero
$ git log --stat --since="1 month ago"
```

---

## git diff para comparación diagnóstica

```bash
# Comparar con la versión que funcionaba
$ git diff v2.1.0 HEAD -- src/payments/

# Ver solo los nombres de ficheros que cambiaron
$ git diff v2.1.0 HEAD --name-only

# Diff de un fichero entre dos commits
$ git diff v2.1.0 HEAD src/payments/stripe_handler.py

# Diff de un solo commit (qué introdujo ese commit)
$ git show 7f3e1a9d

# Comparar una rama con main
$ git diff main...feature/payments   # triple punto: desde el punto de divergencia
```

---

## Flujo completo de debugging de regresión

**Escenario:** Los pagos con tarjeta de crédito fallan en producción desde hace 2 días. El 18% de las transacciones están fallando.

```bash
# FASE 1: Identificar el rango

# Ver los deploys recientes con sus tags
$ git log --tags --simplify-by-decoration --oneline
d8e4f0c (tag: v2.3.1) chore: bump version to 2.3.1
7f3e1a9 (tag: v2.3.0) chore: bump version to 2.3.0
a3f9c2b (tag: v2.2.5) chore: bump version to 2.2.5

# El problema empezó hace 2 días → v2.3.0 o v2.3.1
# v2.2.5 es el baseline "bueno"

# FASE 2: Bisect automático

$ git bisect start
$ git bisect bad v2.3.1
$ git bisect good v2.2.5

# Script de prueba que simula una transacción real
$ cat test_payment_integration.sh
#!/bin/bash
python -c "
from src.payments.stripe_handler import process_payment
result = process_payment(1000, 'EUR')
exit(0 if result.success else 1)
"

$ git bisect run ./test_payment_integration.sh
# Resultado: 7f3e1a9d es el primer commit malo

# FASE 3: Análisis del commit culpable

$ git show 7f3e1a9d
commit 7f3e1a9d8e4f0c2b9a8d7e6f1c4b3a2d1e0f9ab
Author: Pedro López <pedro@empresa.com>
Date:   Mon Jan 22 14:23:11 2024

    chore: update stripe SDK to v12.0

    Closes #489

diff --git a/src/payments/stripe_handler.py b/src/payments/stripe_handler.py
-stripe.api_version = "2023-08-16"
+stripe.api_version = "2024-01-01"

# FASE 4: Confirmar la causa raíz

# La versión 2024-01-01 de la API de Stripe deprecó el campo "amount"
# en favor de "amount_in_cents" con nomenclatura diferente.
# El SDK se actualizó pero no se actualizó el código que usa la nueva API.

# FASE 5: Fix

$ git bisect reset
$ git checkout -b hotfix/stripe-api-version-fix
$ vim src/payments/stripe_handler.py
# Restaurar la versión de API o actualizar el código para la nueva API

$ git add src/payments/stripe_handler.py
$ git commit -m "fix(payments): revert stripe API version to 2023-08-16

The 2024-01-01 API version changed the charge object structure.
Our integration was not updated to match. Reverting to 2023-08-16
while JIRA-2891 tracks the proper migration.

Fixes regression introduced in 7f3e1a9 (chore: update stripe SDK)"

$ git push origin hotfix/stripe-api-version-fix
# PR de emergencia → merge urgente → deploy
```

---

## Comandos de diagnóstico adicionales

```bash
# Ver todos los commits que NO están en main (para saber qué hay en tu rama)
$ git cherry -v main

# Encontrar commits que introdujeron o eliminaron una función
$ git log -S "def process_payment" --pickaxe-all --oneline

# Ver la evolución de una función específica
$ git log -L :process_payment:src/payments/stripe_handler.py

# Listar todos los ficheros que han cambiado en los últimos 30 días
$ git diff --name-only HEAD "@{30 days ago}"

# Ver el commit más reciente que tocó cada fichero
$ git ls-files | xargs -I{} git log -1 --format="%ai %H {} %s" -- {}
```

El siguiente módulo cubre la integración de Git con sistemas de CI/CD: cómo los commits se convierten en deploys automáticos.
