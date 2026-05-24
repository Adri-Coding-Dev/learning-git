# 10 · Integración con CI/CD

## Git como trigger de pipelines

En un entorno de ingeniería moderno, Git no es un sistema aislado: es el punto de entrada de toda la automatización. Cada evento de Git (push, PR, merge, tag) puede desencadenar workflows de CI/CD.

La integración Git → CI/CD es lo que convierte un repositorio en una plataforma de delivery.

---

## Eventos de Git y sus pipelines asociados

```
push a feature branch  → lint + tests (feedback rápido al desarrollador)
pull request opened    → tests completos + security scan + preview deploy
pull request updated   → re-ejecutar todos los checks
merge a main           → tests + build + deploy a staging
tag v*                 → build de release + deploy a producción
push a release branch  → tests de regresión + build de release candidate
```

---

## GitHub Actions: pipeline básico

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  PYTHON_VERSION: "3.11"

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v4
        with:
          python-version: ${{ env.PYTHON_VERSION }}

      - name: Cache pip
        uses: actions/cache@v3
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}

      - run: pip install ruff mypy
      - run: ruff check src/
      - run: mypy src/ --strict

  test:
    name: Test (${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}

      - run: pip install -r requirements.txt -r requirements-test.txt

      - name: Run tests
        run: pytest tests/ --cov=src --cov-report=xml --cov-fail-under=80
        env:
          DATABASE_URL: postgresql://postgres:test@localhost/testdb

      - uses: codecov/codecov-action@v3
        with:
          file: coverage.xml

  security:
    name: Security Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install bandit safety
      - run: bandit -r src/ -ll -x tests/
      - run: safety check -r requirements.txt
```

---

## Pipeline de deploy: staging y producción

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]
  release:
    types: [published]

jobs:
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment:
      name: staging
      url: https://staging.empresa.com

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-1

      - name: Build Docker image
        run: |
          docker build -t app:${{ github.sha }} .
          docker tag app:${{ github.sha }} ${{ secrets.ECR_REGISTRY }}/app:${{ github.sha }}

      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin ${{ secrets.ECR_REGISTRY }}
          docker push ${{ secrets.ECR_REGISTRY }}/app:${{ github.sha }}

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster staging \
            --service app \
            --force-new-deployment

      - name: Run smoke tests
        run: |
          sleep 30  # wait for deployment
          curl -f https://staging.empresa.com/health || exit 1

  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    if: github.event_name == 'release'
    environment:
      name: production
      url: https://empresa.com
    needs: []  # producción no depende de staging en este flujo

    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.release.tag_name }}

      # ... mismo proceso que staging pero con cluster de producción
      - name: Deploy to Production ECS
        run: |
          aws ecs update-service \
            --cluster production \
            --service app \
            --force-new-deployment
```

---

## GitLab CI: configuración equivalente

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - build
  - deploy-staging
  - deploy-production

variables:
  PYTHON_VERSION: "3.11"
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"

cache:
  paths:
    - .cache/pip
    - venv/

lint:
  stage: lint
  image: python:3.11
  script:
    - pip install ruff mypy
    - ruff check src/
    - mypy src/ --strict
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

test:
  stage: test
  image: python:3.11
  services:
    - postgres:15
  variables:
    POSTGRES_PASSWORD: test
    DATABASE_URL: postgresql://postgres:test@postgres/testdb
  script:
    - pip install -r requirements.txt -r requirements-test.txt
    - pytest tests/ --cov=src --cov-report=xml
  coverage: '/TOTAL.*\s+(\d+%)$/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-staging:
  stage: deploy-staging
  script:
    - ./scripts/deploy.sh staging $CI_COMMIT_SHA
  environment:
    name: staging
    url: https://staging.empresa.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-production:
  stage: deploy-production
  script:
    - ./scripts/deploy.sh production $CI_COMMIT_TAG
  environment:
    name: production
    url: https://empresa.com
  when: manual    # requiere aprobación manual
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
```

---

## Branch protection rules

Las branch protection rules (en GitHub) o protected branches (en GitLab) son configuraciones que imponen controles sobre ramas críticas:

```yaml
# Configuración de protected branch para 'main' en GitHub (via API o UI):
branch_protection:
  branch: main
  rules:
    - require_pull_request_reviews:
        required_approving_review_count: 2
        dismiss_stale_reviews: true
        require_code_owner_reviews: true   # usa .github/CODEOWNERS
    - require_status_checks:
        strict: true    # la rama debe estar actualizada con main
        contexts:
          - "CI / lint"
          - "CI / test (3.11)"
          - "CI / security"
    - require_linear_history: true   # no merge commits, solo squash o rebase
    - restrict_pushes:
        push_allowed: false   # nadie puede push directo, ni admins
    - require_signed_commits: true
```

---

## Git hooks: automatización local

Los hooks son scripts que Git ejecuta en eventos específicos. Se almacenan en `.git/hooks/`.

Para distribuir hooks con el repositorio, usa herramientas como `pre-commit` o `husky`:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.3.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-merge-conflict
      - id: detect-private-key

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        args: [--strict]
```

```bash
# Instalar los hooks
$ pip install pre-commit
$ pre-commit install   # instala el hook en .git/hooks/pre-commit

# Ejecutar manualmente
$ pre-commit run --all-files
```

### Hook pre-commit manual para verificaciones críticas

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Detectar si hay debugging statements
if grep -rn "pdb.set_trace\|breakpoint()\|console.log\|debugger;" src/; then
    echo "ERROR: Debugging statements found. Remove before committing."
    exit 1
fi

# Detectar secretos hardcodeados básicos
if grep -rn "password\s*=\s*['\"].\+['\"]" src/ --include="*.py"; then
    echo "WARNING: Possible hardcoded password detected."
    exit 1
fi

exit 0
```

---

## Estrategia de versionado semántico con tags

```bash
# Tags automáticos en el pipeline
# Conventional commits + semantic release para versionado automático

# package: semantic-release
# commits de tipo feat → bump MINOR (1.2.0 → 1.3.0)
# commits de tipo fix → bump PATCH (1.2.0 → 1.2.1)
# commits con BREAKING CHANGE → bump MAJOR (1.2.0 → 2.0.0)

# .releaserc.json
{
  "branches": ["main"],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    "@semantic-release/github"
  ]
}
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # necesario para semantic-release
          token: ${{ secrets.GITHUB_TOKEN }}
      - run: npx semantic-release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

El siguiente módulo aborda Git a escala: monorepos, shallow clones y gestión de repositorios grandes.
