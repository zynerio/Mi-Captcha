# Integración de Mi Captcha

Hay tres formas de integrar Mi Captcha en tus proyectos:

1. **Widget JavaScript** (cualquier web o CMS) — recomendado
2. **Librería SDK PHP** — validación server-to-server en proyectos PHP
3. **API REST directa** — cualquier lenguaje

---

## 1. Widget JavaScript (web / CMS)

### Cómo funciona

1. El widget pide un captcha al servidor (`api/captcha.php`) y lo muestra.
2. El usuario escribe el texto y pulsa **Verificar**.
3. Si es correcto, el widget guarda un `passed_token` firmado en un campo oculto
   `mic_passed_token` dentro de tu formulario.
4. Al enviar el formulario, tu backend valida ese token (paso 2 de esta guía).

### Uso básico

Copia esto en tu formulario (HTML, WordPress, Joomla, etc.):

```html
<form action="/tu-endpoint" method="post">
  <!-- tus campos normales -->

  <div class="mic-captcha" data-key="mk_TU_CLAVE_PUBLICA"></div>
  <script src="https://captcha.tudominio.com/api/widget.js" defer></script>

  <button type="submit">Enviar</button>
</form>
```

- `data-key`: tu clave pública (la del panel, empieza por `mk_`).
- El script inyecta automáticamente su CSS; no necesitas incluirlo aparte.
- El script intercepta el envío del formulario y avisa si falta el captcha.

### Varios captchas en una página

```html
<div class="mic-captcha" data-key="mk_CLAVE_A"></div>
<div class="mic-captcha" data-key="mk_CLAVE_B"></div>
<script src="https://captcha.tudominio.com/api/widget.js" defer></script>
```

### Eventos JavaScript

```js
document.querySelectorAll('.mic-captcha').forEach(function (el) {
  el.addEventListener('mic:success', function (e) {
    console.log('Captcha superado', e.detail.passed_token);
  });
  el.addEventListener('mic:error', function (e) {
    console.log('Error', e.detail.message);
  });
});
```

### API pública del widget

- `window.Micaptcha.init()` — inicializa widgets añadidos dinámicamente.
- `window.Micaptcha.verifyForm(form)` — devuelve `true` si el formulario tiene todos
  sus captchas superados (el script ya lo hace automáticamente al enviar).

### WordPress (ejemplo)

En un plugin o en el tema, dentro del formulario del shortcode/plugin de contacto:

1. Pega el `<div class="mic-captcha">` antes del botón de envío.
2. Pega el `<script src=".../api/widget.js">` justo antes de `</form>` o en
   **Ajustes → Pegatinas** (con un plugin como "Insert Headers and Footers").
3. En el hook de validación del formulario (por ejemplo
   `wpcf7_spam` o la validación de Gravity Forms), valida el `passed_token` con el SDK.

```php
add_filter('wpcf7_spam', function ($spam) {
    if ($spam) {
        return $spam;
    }
    require_once '/ruta/a/micaptcha/sdk/micaptcha.php';
    $captcha = new MiCaptcha\Sdk\Client(
        'https://captcha.tudominio.com',
        'mk_TU_CLAVE_PUBLICA',
        'TU_SECRETO'
    );
    return !$captcha->validateFromRequest();
}, 10, 1);
```

---

## 2. SDK PHP (validación en tu servidor)

Copia `sdk/micaptcha.php` a tu proyecto (o inclúyelo por ruta).

```php
require_once __DIR__ . '/micaptcha/sdk/micaptcha.php';

$captcha = new MiCaptcha\Sdk\Client(
    'https://captcha.tudominio.com',   // URL base de Mi Captcha (hasta /public)
    'mk_TU_CLAVE_PUBLICA',
    'TU_SECRETO'                        // opcional si solo validas en remoto
);

// En tu endpoint de envío de formulario:
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!$captcha->validateFromRequest()) {
        die('Captcha incorrecto o no completado.');
    }
    // ... continuar con el registro / envío ...
}
```

### Métodos disponibles

| Método | Descripción |
|---|---|
| `validateFromRequest($field = 'mic_passed_token')` | Lee `$_POST` y valida (local si hay secreto, si no remota) |
| `validateLocal($token)` | Valida el HMAC en local con el secreto (sin llamadas HTTP) |
| `validateRemote($token)` | Valida contra `api/validate.php` |
| `widgetHtml()` | Devuelve el HTML del widget listo para imprimir |

### Validación en remoto (sin secreto)

Si prefieres no guardar el secreto en tu app:

```php
$captcha = new MiCaptcha\Sdk\Client('https://captcha.tudominio.com', 'mk_TU_CLAVE');
$captcha->validateRemote($passedToken);
```

---

## 3. API REST (cualquier lenguaje)

Ver la referencia completa en [API.md](API.md). Ejemplo con cURL:

```bash
# 1. Generar
curl "https://captcha.tudominio.com/api/captcha.php?key=mk_TU_CLAVE"

# 2. Verificar
curl -X POST "https://captcha.tudominio.com/api/verify.php" \
  -H "Content-Type: application/json" \
  -d '{"key":"mk_TU_CLAVE","token":"...","answer":"ABCDE"}'

# 3. Validar el passed_token (server-to-server)
curl -X POST "https://captcha.tudominio.com/api/validate.php" \
  -H "Content-Type: application/json" \
  -d '{"key":"mk_TU_CLAVE","passed_token":"..."}'
```

---

## Restricción de dominios

En el panel, sección **Dominios**, puedes limitar cada clave a tus propios dominios:

- Añade `tutienda.com` → se aceptan `tutienda.com` y `blog.tutienda.com`.
- Si la lista está vacía, cualquier web puede usar la clave (no recomendado en producción).

Si tu app valida en local con el secreto, el dominio solo protege el consumo de la
API de generación/verificación.

---

## Personalización del captcha

En **Panel → Claves API → Ajustes** puedes cambiar:

- Longitud del texto (3–8 caracteres).
- Juego de caracteres (evita O/0, I/1; sensible a mayúsculas/minúsculas).
- Dificultad (baja / media / alta): más ruido y distorsión.
- Colores de la imagen (fondo, texto, ruido) con selector propio (cuadrado HSV +
  tono + hex manual, sin depender del selector del sistema) y paleta Mi Captcha.
- Colores de la tarjeta del widget (fondo, borde y texto; el fondo admite la
  muestra «Transparente»).
- Sombra de la tarjeta y colores de los mensajes de éxito/error (ese mismo color
  se usa en el borde del widget: al superar se enciende con el color de éxito y
  al fallar con el de error; sin personalizar, respaldan a los valores por
  defecto del widget).
- Color del texto escrito en el campo, alto del campo en px (0 = automático)
  y ancho del widget en px o % (vacío = 360px).
- Botón recargar: fondo, icono, color al pasar el ratón y borde (fondo, hover y
  borde admiten la muestra «Transparente»).
- Botón Verificar: color de fondo, del texto y del fondo al pasar el ratón.
- Caducidad del captcha y del token superado.
- Marca de agua con el logo.

Los cambios afectan inmediatamente a todas las webs que usen esa clave. El widget
recibe los colores en la respuesta de `captcha.php` (`theme`) y los aplica solo;
si usas la API a mano, puedes aplicarlos como quieras. Algunos campos incluyen
una muestra extra **«Transparente»** (tablero de ajedrez) entre los colores
predeterminados: fondo de la tarjeta, sombra (la desactiva) y botón recargar
(fondo, hover y borde). Para volver a los valores por defecto existe el botón
general «Restaurar colores». La vista previa del panel refleja todo al instante.

Los avisos del widget se comportan así: «Respuesta incorrecta» permanece
**3 segundos** antes de cargar un captcha nuevo (da tiempo a leer el color de
error y el mensaje), y «Captcha superado» **no desaparece** hasta que el usuario
recargue el captcha o verifique de nuevo.

## Alojamiento, HTTP y HTTPS

**Regla de oro: usa el mismo protocolo en tu web y en Mi Captcha.**

El widget deriva la URL de la API a partir del `<script src>`:

| Tu web | Mi Captcha | Resultado |
|---|---|---|
| `http://` | `http://` | Funciona |
| `https://` | `https://` con certificado válido | Funciona |
| `https://` | `http://` | El navegador **bloquea** el widget (mixed content) |
| `http://` | `https://` con cert caducado/inválido | El navegador **bloquea** el TLS |

Notas importantes:

- No hace falta certificado SSL si **toda** la cadena (web + captcha) va por HTTP.
  Es válido para desarrollo y para muchos entornos internos.
- Si tu web es HTTPS, Mi Captcha **también** debe estar en HTTPS con un certificado
  válido. El navegador no permite saltárselo: si el cert caduca, los scripts y las
  peticiones `fetch` se bloquean.
- El navegador **no avisa dentro del widget**: mira la consola (F12 → Console).
  `Blocked: mixed content` = distinto protocolo; `ERR_CERT_DATE_INVALID` = certificado caducado.
- Si el servidor está bien pero la red falla, el widget muestra un aviso con botón
  **Reintentar** (no borra lo escrito). Timeout automático: 15 segundos.
- El widget envía `verify.php` con `Content-Type: text/plain` a propósito: los
  hosts con nginx que responden 405 al preflight `OPTIONS` (común en hosting
  compartido) bloquearían los POST con `application/json`. Si llamas a la API a
  mano desde JavaScript en el navegador, usa también `text/plain` (el servidor
  acepta JSON en el cuerpo sin importar el Content-Type) o configura nginx para
  permitir `OPTIONS`. Las llamadas servidor-a-servidor (PHP, curl, Node…) no
  tienen ese problema.

### Diagnóstico rápido

1. Abre `http://TU-SERVidor/public/api/widget.js` en el navegador: debe verse el
   código JavaScript (status 200). Si da 404, la URL base es incorrecta.
2. En tu web, F12 → Network: al cargar la página, `widget.js` y `captcha.php` deben
   estar en verde. Al verificar, `verify.php` debe responder JSON en < 15 s.
3. Si `verify.php` falla con error de red, comprueba que la URL base del widget
   coincide con el dominio/puerto/protocolo donde está realmente Mi Captcha.

## Auditoría de errores (desde v1.5)

Cada verificación queda registrada en la base de datos con el máximo detalle para
poder investigar por qué un captcha falla:

- **Motivo** del resultado: correcto, respuesta incorrecta, captcha caducado,
  captcha ya usado, token desconocido, límite de intentos o datos incompletos.
- **Respuesta dada** por el usuario vs. **respuesta esperada** (solo en fallos).
  Si la gente falla siempre con la misma letra, revisa el charset: puede que la
  fuente sea ambigua (p. ej. `0`/`O`, `1`/`l`).
- **Edad del token**: segundos entre generación y verificación. Valores altos
  junto a `captcha_caducado` indican que el usuario tardó demasiado o que el
  `token_ttl` es corto.
- **IP, sitio de origen (referer) y navegador** (User-Agent resumido).
- Los errores de la propia API (clave inválida, origen no permitido, dominio
  bloqueado…) se registran en **Actividad** con acción `api.error`.

Dónde mirarlo en el panel:

- **Dashboard**: tabla «Fallos recientes» enriquecida y tarjeta «Motivos de fallo
  (7 días)» con enlaces de filtrado.
- **Auditoría** (menú lateral): listado completo con filtros por clave, resultado
  (aciertos/fallos), motivo y periodo (7/30/90/180 días o todo), paginado.

Tras migrar a esta versión, los registros antiguos muestran el motivo como
«Sin detalle».
