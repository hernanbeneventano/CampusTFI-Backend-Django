# Backend de CampusTFI

El servidor del campus virtual **CampusTFI**, implementado con **Django**. Las
rutas se registran en URLconf y se sirven mediante su aplicación ASGI, con
Uvicorn como servidor.

Es una de las tres piezas del proyecto, cada una en su repositorio:

| Pieza | Dónde |
| --- | --- |
| Este servidor | acá |
| La interfaz (React y Vite) | [TFI-Campus](https://github.com/hernanbeneventano/TFI-Campus) |
| El servicio de catálogos externos (Node) | aparte |

El navegador le habla solo a este servidor; es este el que consulta los
catálogos externos, porque ya sabe quién pregunta y si tiene permiso.

## Requisitos

Python 3.11 o superior.

## Puesta en marcha

Desde PowerShell, en la raíz del proyecto:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
python -m app.main
```

El servidor escucha en `http://127.0.0.1:3000`. Para desarrollo, la recarga
automática está activada por defecto y se puede apagar con
`RECARGA_AUTOMATICA=no`.

## Firestore y archivos

Para conectar Firestore, guardá la clave de cuenta de servicio en
`backend/firebase-key.json` (excluida de Git) o configurá
`GOOGLE_APPLICATION_CREDENTIALS` en `.env`. `FIRESTORE_ACTIVO=no` desactiva la
persistencia y deja el campus en memoria.

Los archivos se almacenan en Cloudflare R2 cuando está configurado. Consultá
`.env.example` para las variables disponibles; las credenciales reales no se
suben al repositorio.

## Despliegue en Render

Con [`render.yaml`](render.yaml) en la raíz, Render ofrece crear el servicio ya
configurado. Si se llena el formulario a mano:

| Campo | Valor |
| --- | --- |
| Build command | `pip install -r requirements.txt` |
| Start command | `python -m app.main` |
| Health check | `/api/salud` |

Tres cosas que, si faltan, se notan recién al probar:

- **`HOST=0.0.0.0`.** El servidor escucha en `127.0.0.1` por omisión, que
  dentro de un contenedor no lo alcanza nadie. `PORT` lo pone Render.
- **`FRONTEND_URL`** con el origen de la interfaz, sin la ruta del
  repositorio ni barra final. Sin esto el navegador rechaza cada respuesta por
  origen cruzado y la pantalla queda vacía sin explicar por qué.
- **La clave de la cuenta de servicio** va como *Secret File* en
  Render › Environment, y `GOOGLE_APPLICATION_CREDENTIALS` apunta a su ruta.
  Nunca al repositorio.

Las credenciales de Cloudflare R2 y `FIRMA_FOTOS` se cargan en el panel.
Consultá [`.env.example`](.env.example) para la lista completa de variables.

**Una sola instancia.** El campus mantiene su copia de trabajo en memoria y
escribe en Firestore lo que cambió. Con dos instancias cada una tendría su
propio campus y la última en responder pisaría lo de la otra; escalar exige
cambiar antes la forma de guardar, no la cantidad de procesos.

En el plan gratuito el servicio se duerme con la inactividad: la primera
consulta después de un rato tarda unos segundos en despertar y el estado en
memoria se vuelve a cargar desde Firestore.

## Pruebas

Las pruebas del backend se ejecutan desde `backend/`:

```powershell
python -m pruebas.servidor
python -m pruebas.banco
```

La primera verifica la aplicación ASGI, el middleware, los errores HTTP y las
169 rutas registradas. El banco compara las respuestas y el estado del campus
con la grabación de referencia del contrato
(`pruebas/banco/grabaciones/contrato.json.gz`), que es un fixture de pruebas y
no una implementación de servidor.

La especificación OpenAPI mantenida en el repositorio está en
[`../docs/api/openapi.yaml`](../docs/api/openapi.yaml); no se genera en tiempo
de ejecución.
