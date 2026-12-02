# Reusable workflows

Workflows reusables (`workflow_call`) que usan los paquetes `@janiscommerce/*`. Cada package
los llama desde su propio `.github/workflows/*.yml` — nada de esto corre solo, necesita un
caller en el repo del paquete.

| Workflow | Qué hace | Quién lo llama |
| --- | --- | --- |
| [`build-status.yml`](#build-statusyml) | Lint + test + build-types en matriz de versiones de Node | El package, en CI (push/PR) |
| [`coverage-status.yml`](#coverage-statusyml) | Corre coverage y lo sube a Coveralls | El package, en CI (push/PR) |
| [`release-approve.yml`](#release-approveyml) | Aprueba (`/approve` de un leader) y mergea PRs `release/vX.Y.Z`, taggea al mergear a master | El package, en su flujo de release por PR |
| [`npm-publish.yml`](#npm-publishyml) | Instala, testea, buildea y publica a npm cuando se pushea el tag de release | El package, disparado por push de tag |
| [`slack-notify-publish.yml`](#slack-notify-publishyml) | Notifica a Slack la versión publicada | Internamente por `npm-publish.yml` — no hace falta llamarlo aparte |

## Ejemplo: un package usando los tres flujos juntos

```yaml
# .github/workflows/ci.yml — corre en cada push/PR
name: CI
on: [push, pull_request]
jobs:
  build:
    uses: janis-commerce/.github/.github/workflows/build-status.yml@master
  coverage:
    uses: janis-commerce/.github/.github/workflows/coverage-status.yml@master
    secrets: inherit
```

```yaml
# .github/workflows/release.yml — aprueba y mergea PRs de release
name: Release
on:
  pull_request:
    types: [opened, synchronize]
  issue_comment:
    types: [created]
  push:
    branches: [master]
jobs:
  release:
    uses: janis-commerce/.github/.github/workflows/release-approve.yml@master
    secrets:
      app_private_key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

```yaml
# .github/workflows/npm-publish.yml — publica cuando el merge de arriba crea el tag
name: NPM Publish
on:
  push:
    tags: ['**']
jobs:
  publish:
    permissions:
      contents: read
      id-token: write
    uses: janis-commerce/.github/.github/workflows/npm-publish.yml@master
    with:
      install-command: npm install --legacy-peer-deps
      access: restricted
    secrets:
      npm_token: ${{ secrets.npm_token }}
```

Con esos tres archivos: cada push/PR corre build+coverage, un PR `release/vX.Y.Z` se aprueba y
mergea con `/approve`, el merge a master taggea, y el tag dispara el publish a npm (que al
final notifica solo a Slack, sin que el package tenga que llamar nada para eso).

---

## `build-status.yml`

Corre lint/test/build-types contra una matriz de versiones de Node.

**Inputs**

| Input | Default | Descripción |
| --- | --- | --- |
| `node-versions` | `["18.x", "22.x", "26.x"]` | JSON array de versiones de Node contra las que buildear. |
| `run-lint` | `true` | Corre `npm run lint`. |
| `run-tests` | `true` | Corre `npm run test`. |
| `build-types` | `false` | Corre `npm run build-types` (paquetes que shipean declaraciones TS). |

Sin secrets.

## `coverage-status.yml`

Corre el script de coverage y sube el resultado a Coveralls.

**Inputs**

| Input | Default | Descripción |
| --- | --- | --- |
| `node-version` | `22.x` | Versión de Node para instalar y correr coverage. |
| `coverage-script` | `coverage-ci` | Script de npm que corre el coverage (debe generar `./coverage/lcov.info`). |

Usa `secrets.GITHUB_TOKEN` automático para subir a Coveralls — no requiere secrets propios del caller.

## `release-approve.yml`

Gestiona el flujo de release por PR: un PR `release/vX.Y.Z` contra la default branch se aprueba
con un comentario `/approve` de un leader (o admin de la org), valida que solo cambien
`package.json`/`package-lock.json`/`CHANGELOG.md` con un bump de versión válido, lo mergea, y al
mergearse a master crea el tag `vX.Y.Z` automáticamente.

**Inputs**

| Input | Default | Descripción |
| --- | --- | --- |
| `leader-teams` | `back-leaders,apps-leaders,ui-leaders` | Teams (comma-separated) habilitados para abrir/aprobar PRs de release. |

**Secrets**

| Secret | Requerido | Descripción |
| --- | --- | --- |
| `app_private_key` | Sí | Private key de la GitHub App de release. |

## `npm-publish.yml`

Instala, testea, buildea y publica el paquete a npm cuando se pushea un tag de release válido
(ancestro de `master`/`beta`). Al terminar, dispara `slack-notify-publish.yml` internamente.

**Inputs**

| Input | Default | Descripción |
| --- | --- | --- |
| `node-version` | `22.x` | Versión de Node usada para instalar, testear y publicar. |
| `install-command` | `npm install` | Comando de instalación. Valores permitidos: `npm install`, `npm ci`, `npm install --legacy-peer-deps`, `yarn install`. Cualquier otro valor hace fallar el job (no se aceptan argumentos libres). |
| `run-lint` | `false` | Corre `npm run lint` antes de publicar. |
| `run-tests` | `true` | Corre `npm run test` antes de publicar. |
| `build-types` | `false` | Corre `npm run build-types` antes de publicar. |
| `cache` | `false` | Cachea dependencias de npm entre corridas. Requiere `package-lock.json`. |
| `access` | `public` | Nivel de acceso del paquete en npm (`public` o `restricted`). |
| `notify-slack` | `true` | Notifica la versión publicada a Slack. |
| `slack-username` | `''` (nombre del repo) | Nombre a mostrar en la notificación de Slack. |

**Secrets**

| Secret | Requerido | Descripción |
| --- | --- | --- |
| `npm_token` | Sí | Token de npm con permiso de publish (fallback si no hay trusted publishing configurado). |
| `SLACK_WEBHOOK` | Solo si `notify-slack: true` | Webhook de Slack para la notificación. |

## `slack-notify-publish.yml`

Lo llama `npm-publish.yml` internamente — no hace falta invocarlo desde el package.

**Inputs**

| Input | Default | Descripción |
| --- | --- | --- |
| `username` | `''` (nombre del repo, capitalizado) | Nombre a mostrar como remitente en Slack. |

**Secrets**

| Secret | Requerido | Descripción |
| --- | --- | --- |
| `SLACK_WEBHOOK` | Sí | Webhook de Slack. Si falta, la notificación se saltea sin fallar el job. |
