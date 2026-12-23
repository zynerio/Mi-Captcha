# Mi Captcha

![Versión](https://img.shields.io/badge/version-1.5-7ea16b)
![PHP](https://img.shields.io/badge/PHP-8.1%2B-777bb3)
![MySQL](https://img.shields.io/badge/MySQL-5.7%2B%20%2F%208.x-00758f)
![Licencia](https://img.shields.io/badge/licencia-uso%20propio-596f62)

Sistema de captcha **auto gestionable** para añadir una capa extra de seguridad a
webs y CMS. Incluye generación de captcha visual (texto distorsionado), API REST,
widget JavaScript embebible, SDK PHP y panel de administración moderno y
responsive — todo en español y sin dependencias externas.

```html
<div class="mic-captcha" data-key="mk_TU_CLAVE_PUBLICA"></div>
<script src="https://tu-servidor.com/api/widget.js" defer></script>
```

## Vista previa

| | |
|---|---|
| Widget embebido en un formulario <img width="884" height="894" alt="widget-demo" src="https://github.com/user-attachments/assets/e6ae8e60-4202-4fa2-841f-7c80006246da" />
|Acceso al panel con captcha <img width="884" height="894" alt="login" src="https://github.com/user-attachments/assets/6d871781-e51b-4500-a9d2-1fd2710c7a4f" />
|
| **Widget en un formulario de ejemplo** | **Acceso al panel (con captcha)** |

**Dashboard** con estadísticas, serie de 7 días, fallos recientes y motivos de fallo:

<img width="884" height="849" alt="dashboard" src="https://github.com/user-attachments/assets/f7a3dfa4-f779-492e-8376-0e9d9d5d3ba8" />


**Auditoría de intentos** con filtros por clave, resultado, motivo y periodo:

<img width="884" height="849" alt="auditoria" src="https://github.com/user-attachments/assets/98d1c62f-2222-4e73-a6fd-a97d9c922b92" />


**Claves API** y **Ajustes** con vista previa en vivo del widget:

<img width="884" height="849" alt="claves-api" src="https://github.com/user-attachments/assets/43aca5cc-e9a6-4ed1-8017-cc3a09fe59bb" />

<img width="884" height="894" alt="ajustes" src="https://github.com/user-attachments/assets/6f392dde-7304-4a73-804f-2fe69d5caad5" />


## Índice

- [Características](#características)
- [Vista previa](#vista-previa)
- [Requisitos](#requisitos)
- [Instalación rápida](#instalación-rápida)
- [Integración en 30 segundos](#integración-en-30-segundos)
- [API REST](#api-rest)
- [Panel de administración](#panel-de-administración)
- [Auditoría de errores](#auditoría-de-errores)
- [Seguridad](#seguridad)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Documentación](#documentación)
- [Paleta de colores](#paleta-de-colores)
- [Licencia](#licencia)

## Características

- **Captcha clásico con estilo propio**: texto distorsionado generado con GD,
  ruido, marca de agua opcional con el logo y colores configurables desde una
  paleta propia. Sensible a mayúsculas/minúsculas y con longitud ajustable (3–8).
- **API REST**: generar, verificar y validar captchas desde cualquier lenguaje.
- **Widget JS embebible**: una sola etiqueta `<script>` para proteger formularios
  en WordPress, uCMS, HTML estático, etc. Resiste fallos de red (timeout de 15 s
  con botón **Reintentar**) y emite eventos `mic:success` / `mic:error`.
- **Panel de administración**: tema oscuro, mobile-first, claves API, catálogo de
  dominios, lista negra, ajustes con vista previa en vivo, selector de color HSV
  propio, documentación integrada, cambio de contraseña con caducidad obligatoria,
  estadísticas y registro de actividad con exportación CSV.
- **Personalización total del widget**: colores de la tarjeta, sombra, mensajes,
  campo de texto, botón recargar y botón Verificar — incluidos valores
  **transparentes** donde tiene sentido.
- **Seguridad robusta**: tokens de un solo uso con caducidad, respuestas firmadas
  con HMAC-SHA256, validación server-to-server, rate limiting y restricción de
  dominios por clave.
- **Panel protegido**: el login del propio panel incluye el captcha de Mi Captcha
  (clave interna auto-gestionada, desactivable en `config.php` con
  `'login_captcha' => false`).
- **SDK PHP**: cliente listo para proyectos PHP (validación local o remota).
- **Migraciones automáticas**: al actualizar, el panel detecta los cambios de
  base de datos pendientes y los aplica con un clic.

## Requisitos

| Requisito | Mínimo |
|---|---|
| PHP | 8.1+ con `pdo_mysql` y `gd` |
| MySQL / MariaDB | 5.7+ / 10.3+ / 8.x |
| Servidor web | Apache con `mod_headers` recomendado (WAMP, XAMPP, LAMP…) |

## Instalación rápida

1. Copia la carpeta del proyecto a tu servidor (por ejemplo `C:\wamp64\www\micaptcha`).
2. Abre `http://localhost/micaptcha/install.php` en el navegador.
3. Rellena los datos de MySQL y crea el usuario del panel.
4. Entra en el panel: `http://localhost/micaptcha/public/panel/login.php`.
5. Crea una clave API y sigue la guía de integración.

Detalles, virtual host, HTTPS y solución de problemas:
[docs/INSTALACION.md](docs/INSTALACION.md)

> **¿Actualizando desde una versión anterior?** Sube los archivos nuevos sin borrar
> `config/config.php` ni `config/install.lock` y consulta el
> [historial de actualizaciones](docs/ACTUALIZACIONES.md). Si el captcha del login
> falla tras actualizar, abre `install.php` para aplicar la migración pendiente
> desde ahí (vía de emergencia).

## Integración en 30 segundos

Pega el widget en tu formulario:

```html
<form action="/registro" method="post">
  <!-- tus campos del formulario -->
  <div class="mic-captcha" data-key="mk_TU_CLAVE_PUBLICA"></div>
  <script src="https://tu-servidor.com/api/widget.js" defer></script>
  <button type="submit">Enviar</button>
</form>
```

En tu backend PHP, valida el token recibido (`mic_passed_token`):

```php
require 'sdk/micaptcha.php';

$captcha = new MiCaptcha\Sdk\Client(
    'https://tu-servidor.com/public',
    'mk_TU_CLAVE_PUBLICA',
    'TU_SECRETO'
);

if (!$captcha->validateFromRequest()) {
    die('Captcha incorrecto');
}
```

Guía completa (WordPress, eventos JS, API a mano):
[docs/INTEGRACION.md](docs/INTEGRACION.md)

## API REST

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/captcha.php?key=mk_…` | Genera un captcha (imagen PNG en data-URL + token) |
| `POST` | `/api/verify.php` | Verifica la respuesta; devuelve `passed_token` firmado |
| `POST` | `/api/validate.php` | Valida un `passed_token` (server-to-server) |
| `GET` | `/api/widget.js` | Script embebible del widget |

Referencia completa con ejemplos: [docs/API.md](docs/API.md)

```bash
curl "https://tu-servidor.com/api/captcha.php?key=mk_TU_CLAVE"
curl -X POST "https://tu-servidor.com/api/verify.php" \
  -H "Content-Type: application/json" \
  -d '{"key":"mk_TU_CLAVE","token":"...","answer":"ABCDE"}'
```

## Panel de administración

- **Dashboard**: estadísticas de intentos (30 días), serie de 7 días por clave,
  fallos recientes y motivos de fallo.
- **Claves API**: crear, rotar, activar/desactivar, borrar; el secreto se muestra
  una sola vez en un modal con botón de copiar.
- **Catálogo de dominios** y **Lista negra**: control de qué webs pueden usar
  cada clave y bloqueos globales.
- **Captcha del login**: apariencia del captcha de acceso configurable desde el
  panel.
- **Ajustes por clave**: longitud, dificultad, charset, caducidades, colores de
  la imagen y del widget con vista previa en vivo y botón «Restaurar colores».
- **Auditoría**: listado de intentos con filtros por clave, resultado, motivo y
  periodo.
- **Actividad**: registro de acciones del panel con búsqueda y exportación CSV.
- **Documentación integrada**: Resumen, Instalación, Integración, API REST y
  Actualizaciones, renderizados dentro del panel.

## Auditoría de errores

Desde la v1.5, cada verificación queda registrada con el máximo detalle para
poder investigar por qué un captcha falla:

- **Motivo**: correcto, respuesta incorrecta, captcha caducado, captcha ya usado,
  token desconocido, límite de intentos o datos incompletos.
- **Respuesta dada vs. respuesta esperada** (detecta fuentes ambiguas `0`/`O`,
  `1`/`l`).
- **Edad del token**, IP, sitio de origen y navegador.
- Los errores de la API (clave inválida, origen no permitido…) se registran en
  **Actividad** como `api.error`.

Ver [docs/ACTUALIZACIONES.md](docs/ACTUALIZACIONES.md) y
[docs/INTEGRACION.md](docs/INTEGRACION.md#auditoría-de-errores-desde-v15).

## Seguridad

- Las soluciones se guardan como hash HMAC-SHA256, nunca en texto plano.
- Cada captcha usa un token aleatorio de un solo uso con caducidad configurable.
- Tras verificar, se emite un `passed_token` firmado que tu servidor valida sin
  depender del navegador del usuario.
- Rate limiting automático en generación y verificación (los propios bloqueos no
  alimentan el contador).
- Restricción de dominios por clave API (opcional).
- Panel con sesiones endurecidas, CSRF y bloqueo de intentos.
- Las carpetas `src/`, `config/`, `database/` y `sdk/` quedan fuera de la raíz
  web (`.htaccess` incluidos + virtual host recomendado).

## Estructura del proyecto

```
micaptcha/
├── public/          # raíz web (panel + API + assets)
│   ├── api/         # captcha.php, verify.php, validate.php, widget.js
│   ├── panel/       # panel de administración
│   └── assets/      # CSS, JS, fuentes, logos
├── src/             # núcleo PHP (captcha, seguridad, migraciones, BD)
├── config/          # configuración (generada por el instalador)
├── database/        # esquema SQL
├── sdk/             # cliente PHP para otros proyectos
├── docs/            # documentación en Markdown
├── Backups/         # respaldos y zips de release (local)
├── prelogs/         # logos originales del proyecto
├── crear_release.bat # creador de releases y respaldos
└── install.php      # asistente de instalación + actualización de emergencia
```

## Documentación

| Documento | Contenido |
|---|---|
| [docs/INSTALACION.md](docs/INSTALACION.md) | Requisitos, instalador, virtual host, HTTPS, actualizar, problemas frecuentes |
| [docs/INTEGRACION.md](docs/INTEGRACION.md) | Widget, SDK PHP, API REST, personalización, HTTP/HTTPS, auditoría |
| [docs/API.md](docs/API.md) | Referencia completa de la API REST y firma del `passed_token` |
| [docs/ACTUALIZACIONES.md](docs/ACTUALIZACIONES.md) | Historial de versiones desde la 1.0 hasta la 1.5 |

## Paleta de colores

| Nombre | Hex | Uso |
|---|---|---|
| deep-space-blue | `#1c3144` | Fondo principal |
| granite | `#596f62` | Bordes y textos secundarios |
| sage-green | `#7ea16b` | Acentos y botones |
| tea-green | `#c3d898` | Destacados y éxito |
| burgundy | `#70161e` | Alertas y errores |
| ámbar | `#d9a441` | Avisos |

## Licencia

Proyecto interno de uso propio.
