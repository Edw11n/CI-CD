================================================================================
INFORME DE ANÁLISIS, INCOMPATIBILIDADES Y ERRORES DE CÓDIGO
Repositorio: docker/build-push-action
================================================================================


1. REPOSITORIO Y ORGANIZACIÓN HARDCODEADOS EN GENERACIÓN DE TOKENS DE GITHUB APP
--------------------------------------------------------------------------------
- Breve explicación del problema:
  En `.github/workflows/update-dist.yml`, el paso de autenticación `actions/create-github-app-token`
  especificaba valores fijos `owner: docker` y `repositories: build-push-action`.
  En forks o entornos fuera de la organización oficial `docker` (como `Edw11n/CI-CD`),
  el workflow fallaba inmediatamente al intentar solicitar tokens sobre un repositorio ajeno.
- File y línea de código:
  .github/workflows/update-dist.yml (líneas 28-29)
- Cómo arreglarlo:
  Reemplazar los valores hardcodeados por referencias dinámicas al contexto de GitHub:
  owner: ${{ github.repository_owner }}
  repositories: ${{ github.event.repository.name }}


2. ORDEN DE EJECUCIÓN INVERTIDO DE SETUP-NODE Y COREPACK EN WORKFLOW DE CODEQL
--------------------------------------------------------------------------------
- Breve explicación del problema:
  En `.github/workflows/codeql.yml`, el paso `Enable corepack` (`corepack enable`)
  se ejecutaba antes de `actions/setup-node`. Al ejecutarse previamente a la instalación
  y configuración de Node.js (Node 24), Corepack se ejecutaba sobre la versión global
  predeterminada del runner en lugar de la versión de Node definida para la acción,
  desincronizando el runtime del CI.
- File y línea de código:
  .github/workflows/codeql.yml (líneas 27-35)
- Cómo arreglarlo:
  Reordenar los pasos para invocar `actions/setup-node` antes de habilitar Corepack:
  - name: Set up Node
    uses: actions/setup-node@...
    with:
      node-version: ${{ env.NODE_VERSION }}
  - name: Enable corepack
    run: |
      corepack enable
      yarn --version


================================================================================
INFORME SEPARADO: ERRORES DE WORKFLOWS EN EJECUCIÓN (FORKS, E2E Y REGISTRIES)
================================================================================

3. FALLO EN PUSH A GITHUB PACKAGES (GHCR) POR NAMESPACE HARDCODEADO
--------------------------------------------------------------------------------
- Breve explicación del problema:
  Al ejecutarse el workflow de pruebas e2e en un repositorio bifurcado (fork),
  la matriz de `e2e.yml` intentaba publicar la imagen en `ghcr.io/docker/build-push-action-test`.
  El token de autenticación del runner (`GITHUB_TOKEN`) solo cuenta con permisos de
  escritura en el namespace del propietario del fork (`ghcr.io/edw11n/...`), por lo
  que GitHub Packages rechazaba la operación con el error fatal:
  `denied: permission_denied: The requested installation does not exist`.
- File y línea de código:
  .github/workflows/e2e.yml (línea 45) y .github/workflows/.e2e-run.yml (línea 73)
- Cómo arreglarlo:
  Dinamicizar el slug de la imagen Docker en `e2e.yml` usando el owner del repositorio,
  y en `.e2e-run.yml` normalizar el identificador a minúsculas (`tr '[:upper:]' '[:lower:]'`)
  antes de exportar la variable `REGISTRY_SLUG`, permitiendo que el push se dirija
  al namespace correcto del fork con los permisos de `packages: write`.


4. FALLOS DE AUTENTICACIÓN EN REGISTROS REMOTOS Y EN REGISTROS LOCALES ANÓNIMOS
--------------------------------------------------------------------------------
- Breve explicación del problema:
  La matriz del workflow `e2e.yml` incluye registros externos corporativos propiedad
  de Docker Inc. (AWS ECR `175142243308`, Azure, Docker Hub OIDC, Google Artifact
  Registry, GitLab, Quay, Artifactory) que requieren secretos inexistentes en forks.
  Asimismo, en la suite local, `Distribution` es un registro local anónimo (sin auth)
  a diferencia de `Harbor` y `Nexus` (que sí configuran `REGISTRY_USER`). Si el paso
  `Login to Registry` se ejecuta incondicionalmente para `Distribution`, `docker/login-action`
  falla con: `Username and password required`.
- File y línea de código:
  .github/workflows/.e2e-run.yml (líneas 130-175)
- Cómo arreglarlo:
  1. Restringir la asunción del rol IAM de AWS al repositorio oficial upstream.
  2. Implementar un evaluador `check_auth` que distinga entre registros que permiten
     `push` (`can_push`) y aquellos que realmente requieren login (`needs_login`),
     permitiendo a `Distribution` omitir el login mientras `Harbor`, `Nexus` y `GHCR`
     se autentican debidamente.
  3. Para registros remotos sin secretos en forks, se valida la compilación (`push: false`)
     sin intentar una subida no autorizada ni invocar logins fallidos.


5. EXCEPCIÓN FATAL POR 'SECRETS' EN EXPRESIÓN IF Y CLIENT-ID DEPRECADO
--------------------------------------------------------------------------------
- Breve explicación del problema:
  En `.github/workflows/update-dist.yml`, el paso `actions/create-github-app-token`
  utilizaba `app-id` (deprecado en favor de `client-id`). Además, en GitHub Actions
  el contexto `secrets` está explícitamente prohibido dentro de expresiones `if:`
  (`if: secrets.GHACTIONS...`), arrojando un error de sintaxis al evaluar el flujo:
  `Invalid workflow file: Unrecognized named-value: 'secrets'`.
- File y línea de código:
  .github/workflows/update-dist.yml (líneas 21-38)
- Cómo arreglarlo:
  1. Actualizar `app-id` a `client-id`.
  2. Condicionar el paso en base al repositorio oficial (`if: github.repository == 'docker/build-push-action'`),
     evitando el uso ilegal del contexto `secrets` en el `if`.
  3. Asignar permisos `contents: write` al job y proveer un fallback a `secrets.GITHUB_TOKEN`
     en el paso de checkout (`token: ${{ steps.docker-read-app.outputs.token || secrets.GITHUB_TOKEN }}`)
     para que los forks puedan actualizar el dist automáticamente.
