# SIMXSA Portal

Este sitio está listo para publicarse en Azure Static Web Apps.

## Pasos para publicar

1. Sube este proyecto a un repositorio de GitHub.
2. En Azure Portal crea un recurso de Azure Static Web Apps.
3. Conecta el repositorio y selecciona la rama principal (por ejemplo, `main`).
4. Usa estos valores en la configuración:
   - App location: `/`
   - Output location: (dejar vacío)
5. Después de crear el recurso, Azure te dará un token de despliegue.
6. En GitHub, ve a Settings > Secrets and variables > Actions y agrega el secreto:
   - `AZURE_STATIC_WEB_APPS_API_TOKEN`
7. Haz push a la rama principal para que el workflow publique el sitio.

## Nota
Si tu rama principal no se llama `main`, cambia el nombre en [.github/workflows/azure-static-web-apps.yml](.github/workflows/azure-static-web-apps.yml).
# SimxsaWebPage
