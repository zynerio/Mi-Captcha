# Historial de actualizaciones de Mi Captcha

Documento generado a partir de los releases oficiales (`Backups/release`), las
migraciones de base de datos y el historial del proyecto.

| Versión | Fecha | Resumen |
|---|---|---|
| 1.0 | 09/10/2026 | Versión inicial: captcha + API + widget + panel + SDK |
| 1.1 | 15/10/2026 | Fuente TTF y captcha del login configurable desde el panel |
| 1.2 | 16/10/2026 | Migraciones automáticas, colores de tarjeta y dashboard ampliado |
| 1.2b | 16/10/2026 | `app_version` se actualiza solo al migrar |
| 1.2c | 16/10/2026 | Widget a prueba de fallos de red y secretos con copia al portapapeles |
| 1.2d | 16/10/2026 | Corrección menor en Claves API |
| 1.3 | 17/10/2026 | Personalización avanzada del widget y selector de color propio |
| 1.4 | 17/10/2026 | Colores transparentes y mensajes del widget con colores propios |
| 1.4b | 17/10/2026 | Refinamiento de la interfaz de colores |
| 1.5 | 17/10/2026 | Auditoría de errores completa y actualización de emergencia |

---

## 1.0 — Versión inicial (09/10/2026)

Sistema completo de punta a punta:

- **Captcha visual** generado con GD: texto distorsionado, ruido, marca de agua
  opcional con el logo y paleta de colores propia (deep-space-blue, granite,
  sage-green, tea-green, burgundy).
- **API REST**: `captcha.php` (generar), `verify.php` (verificar) y
  `validate.php` (validar `passed_token` server-to-server).
- **Widget JavaScript embebible**: una sola etiqueta `<script>` para proteger
  formularios de cualquier web o CMS, con eventos `mic:success` / `mic:error`.
- **SDK PHP** con validación local (HMAC) o remota.
- **Panel de administración** responsive en español: claves API, catálogo de
  dominios, lista negra, ajustes con vista previa en vivo, documentación
  integrada, registro de actividad y cambio de contraseña con caducidad (90 días).
- **Login del panel protegido** con el propio captcha (clave interna
  `_panel_login`, desactivable en `config.php`).
- **Seguridad**: tokens de un solo uso con caducidad, respuestas como hash
  HMAC-SHA256, rate limiting y restricción de dominios por clave.

## 1.1 — Fuentes TTF y captcha del login configurable (15/10/2026)

- **Fuente TTF incluida** (`public/assets/fonts/DejaVuSans.ttf`): captchas más
  nítidos en todos los sistemas. Nueva opción `'captcha_font'` en `config.php`
  para apuntar a cualquier `.ttf` (recomendado en servidores Linux:
  `fonts-dejavu`).
- **Nueva página «Captcha del login»** en el panel: la apariencia del captcha de
  acceso (longitud, dificultad, colores, marca de agua) se configura desde el
  panel, sin tocar `config.php`.
- Rate-limit de verificación afinado **por clave API**: 15 intentos fallidos
  por IP cada 120 segundos (antes 10/60 globales).
- Correcciones menores de UI (iconos Material, vista previa, documentación).

## 1.2 — Migraciones automáticas, colores de tarjeta y dashboard (16/10/2026)

- **Sistema de migraciones** (`src/Migrations.php`): si la base de datos no
  coincide con el código, el Dashboard muestra la tarjeta «Base de datos
  desactualizada» con un botón que aplica los cambios (registrado en Actividad
  como `db.migrate`). `install.php` también detecta migraciones pendientes.
- **Colores de la tarjeta del widget** (fondo, borde, texto y botón): se
  configuran en los Ajustes, viajan en la respuesta de `captcha.php` (`theme`)
  y el widget los aplica solo.
- **Dashboard ampliado**: tasa de fallos en las tarjetas de estadísticas,
  columna de intentos y tasa de éxito por clave, y tabla **«Fallos recientes»**
  (fecha, clave e IP de los últimos 7 días).
- **Actividad mejorada**: búsqueda de registros y exportación a **CSV**.
- Nueva sección «11. Actualizar una instalación existente» en la documentación.

## 1.2b — `app_version` automático (16/10/2026)

- Al aplicar las migraciones, el valor `app_version` de `config/config.php` se
  actualiza **solo** hasta la versión del código (antes había que editarlo a mano).
- Correcciones menores en el login y la barra lateral.

## 1.2c — Widget a prueba de fallos de red y secretos (16/10/2026)

- **Widget resistente a la red**: peticiones con `AbortController` y timeout de
  15 s; si falla, muestra un aviso con botón **Reintentar** que no borra lo
  escrito, y el evento `mic:error` detalla `detail.network`.
- **Secretos con modal**: al crear o rotar una clave, el secreto se muestra en
  un modal con botón **Copiar** (con respaldo `execCommand` por si la API de
  portapapeles está bloqueada por HTTP).
- **Documentación HTTP/HTTPS**: nueva sección «Alojamiento, HTTP y HTTPS» con la
  tabla de protocolos, mixed content, certificados caducados y «Diagnóstico
  rápido» paso a paso.

## 1.2d — Corrección menor en Claves API (16/10/2026)

- Arreglo puntual en la tabla de claves (`keys.php`).

## 1.3 — Personalización avanzada del widget (17/10/2026)

- **12 ajustes visuales nuevos** del widget (columnas nuevas en la BD, migración
  `20261017_widget_theme`): sombra de la tarjeta, colores de los mensajes de
  éxito/error, color del texto escrito, alto del campo (`input_size`), ancho del
  widget (`widget_size`), botón recargar (fondo, icono, hover, borde) y botón
  Verificar (fondo al pasar el ratón, texto).
- **Selector de color propio** integrado en el panel: cuadrado HSV + tono +
  hex manual, sin depender del selector del sistema, con vista previa al
  instante en las dos páginas de ajustes.
- **Marca de agua corregida**: el logo se regeneró (era un cuadrado blanco
  sólido) y ahora se dibuja tintado al color de ruido, con alfa +30 y centrado —
  antes salía un recuadro blanco en lugar de la huella.
- `verify.php` se envía con `Content-Type: text/plain` para esquivar el
  preflight `OPTIONS` que ciertos hosts con nginx responden 405 (documentado).

## 1.4 — Colores transparentes y mensajes del widget (17/10/2026)

- **Transparencia real**: los campos de color que la admiten (fondo de la
  tarjeta, sombra, y botón recargar: fondo, hover y borde) incluyen una muestra
  «Transparente» con tablero de ajedrez. Las columnas pasan de `CHAR(7)` a
  `VARCHAR(16)` (migración `20261017_color_transparency`, mecanismo nuevo
  `alter_columns`).
- **Mensajes del widget con color propio**:
  - «Captcha superado» recibe la clase de éxito: el texto usa el color
    personalizado de mensaje (antes salía blanco).
  - «Respuesta incorrecta» permanece **3 segundos** antes de recargar el captcha
    (da tiempo a leer el aviso), con el botón Verificar bloqueado.
  - «Captcha superado» **no desaparece** hasta que el usuario recargue o
    verifique de nuevo.
- **Borde del widget** iluminado con el color de mensaje: verde al superar,
  rojo al fallar (con respaldo a los valores por defecto).
- Corrección: el campo de texto no queda en modo lectura tras «superado» +
  «recargar».

## 1.4b — Refinamiento de la interfaz de colores (17/10/2026)

- Se elimina el botón «Por defecto» individual; la muestra **«Transparente»**
  queda como color extra únicamente en los 5 campos donde tiene sentido (fondo
  de la tarjeta, sombra, recargar: fondo/hover/borde).
- `card_accent` se mueve a la sección «Botón Verificar» como *color de fondo
  del botón*.
- Los campos sin valor guardado muestran ahora su color por defecto real en
  lugar de un hex vacío (y el guardado conserva el `''` = default dinámico).

## 1.5 — Auditoría de errores completa (17/10/2026)

- **Cada intento queda auditado** con el máximo detalle:
  - **Motivo** del resultado: `correcto`, `respuesta_incorrecta`,
    `captcha_caducado`, `captcha_ya_usado`, `token_desconocido`,
    `limite_intentos`, `datos_incompletos`.
  - **Respuesta dada vs. respuesta esperada** (clave para detectar fuentes
    ambiguas como `0`/`O` o `1`/`l`).
  - **Edad del token** en segundos, **IP**, **sitio de origen** (referer) y
    **navegador**.
- **Errores de la API registrados**: clave inválida, origen no permitido,
  dominio bloqueado, rate-limit… pasan a Actividad con acción `api.error`.
- El bloqueo 429 se registra como `limite_intentos` y queda excluido del
  contador de rate-limit (no se perpetúa a sí mismo).
- **Panel**:
  - «Fallos recientes» del Dashboard enriquecido (motivo, respuestas, edad,
    sitio, navegador).
  - Nueva tarjeta **«Motivos de fallo (7 días)** con enlaces de filtrado.
  - Nueva página **Auditoría** en el menú lateral: listado paginado con filtros
    por clave, resultado (aciertos/fallos), motivo y periodo (7/30/90/180 días
    o todo).
- **Actualización de emergencia en `install.php`**: si tras subir los archivos
  el captcha del login falla («El servidor del captcha devolvió una respuesta no
  válida» = bloqueo circular entre captcha y migración pendiente), abre
  `install.php` en el navegador y aplica la migración con tu usuario y
  contraseña del panel, sin necesidad del captcha.
- Documentación: tabla de motivos en `API.md`, sección «Auditoría de errores»
  en `INTEGRACION.md` y el bloqueo circular en la tabla de problemas de
  `INSTALACION.md`.

---

## Cómo actualizar

1. Sube los archivos nuevos sin borrar `config/config.php` ni
   `config/install.lock` (o usa el zip de `Backups/release/`).
2. Entra al panel: el Dashboard aplicará las migraciones pendientes con un
   clic; si el captcha del login no funciona, usa la vía de emergencia de
   `install.php` (descrita en la v1.5).
3. Comprueba que `app_version` en `config/config.php` coincida con la última
   versión (lo hace la migración automáticamente desde la 1.2b).
