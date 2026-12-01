# NPM Publish (reusable workflow)

Reusable workflow that tests, builds and publishes an `@janiscommerce/*` package to npm
when a release tag (`vX.Y.Z` / `vX.Y.Z-beta.N`) is pushed.

## Uso mínimo

```yaml
name: NPM Publish

on:
  push:
    tags:
      - '**'

jobs:
  publish:
    permissions:
      contents: read
      id-token: write
    uses: janis-commerce/.github/.github/workflows/npm-publish.yml@master
    with:
      access: restricted
    secrets:
      npm_token: ${{ secrets.npm_token }}
```

## Ejemplo con `install-command` (paquete que necesita legacy peer deps)

```yaml
    uses: janis-commerce/.github/.github/workflows/npm-publish.yml@master
    with:
      install-command: npm install --legacy-peer-deps
      access: restricted
    secrets:
      npm_token: ${{ secrets.npm_token }}
```

## Inputs

| Input | Default | Descripción |
| --- | --- | --- |
| `node-version` | `22.x` | Versión de Node usada para instalar, testear y publicar. |
| `install-command` | `npm install` | Comando de instalación. Valores permitidos: `npm install`, `npm ci`, `npm install --legacy-peer-deps`, `yarn install`. Cualquier otro valor hace fallar el job (no se pasan argumentos libres). |
| `run-lint` | `false` | Corre `npm run lint` antes de publicar. |
| `run-tests` | `true` | Corre `npm run test` antes de publicar. |
| `build-types` | `false` | Corre `npm run build-types` antes de publicar (paquetes que shipean declaraciones TS). |
| `cache` | `false` | Cachea dependencias de npm entre corridas. Requiere `package-lock.json` en el repo. |
| `access` | `public` | Nivel de acceso del paquete en npm (`public` o `restricted`). También cambia el acceso de un paquete ya existente. |
| `notify-slack` | `true` | Notifica la versión publicada a Slack. |
| `slack-username` | `''` (nombre del repo) | Nombre a mostrar en la notificación de Slack. |

## Secrets

| Secret | Requerido | Descripción |
| --- | --- | --- |
| `npm_token` | Sí | Token de npm con permiso de publish. Si el paquete tiene trusted publishing (OIDC) configurado, npm lo usa y este token queda de fallback. |
| `SLACK_WEBHOOK` | Solo si `notify-slack: true` | Webhook de Slack para la notificación. |

## Notas

- Publicar solo está permitido desde un tag `vX.Y.Z(-suffix)` cuyo commit sea ancestro de `master` (o `beta` si el tag tiene sufijo) — cualquier otro tag/branch falla el job antes de instalar nada.
- El dist-tag de npm se deriva del sufijo del tag: `vX.Y.Z` → `latest`, `vX.Y.Z-beta.N` → `beta`, `vX.Y.Z-rc.N` → `rc`, etc.
