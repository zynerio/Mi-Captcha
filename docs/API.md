# API REST de Mi Captcha

Base URL: `https://tu-servidor.com` (la URL donde se sirve la carpeta `public/`).

Todas las respuestas son JSON. Las respuestas de error incluyen `success: false` y un
campo `error` con el mensaje.

| Código HTTP | Significado |
|---|---|
| 200 | OK |
| 400 | Datos de entrada incompletos |
| 401 | Clave API ausente, no válida o inactiva |
| 403 | Origen (dominio) no permitido para esta clave |
| 422 | Respuesta incorrecta, token inválido o caducado |
| 429 | Demasiadas peticiones (rate limit) |

---

## `GET /api/captcha.php`

Genera un captcha nuevo.

### Parámetros

| Parámetro | Tipo | Descripción |
|---|---|---|
| `key` | string | Clave pública (query string) |

### Cabeceras

- Si la petición incluye `Origin`, se valida contra los dominios permitidos de la clave.

### Respuesta 200

```json
{
  "success": true,
  "token": "a1b2c3...hex",
  "image": "data:image/png;base64,iVBORw0KGgo...",
  "expires_in": 300,
  "theme": {
    "panel": "#243d54",
    "border": "#596f62",
    "text": "#e8eef2",
    "accent": "#7ea16b"
  }
}
```

- `token`: identificador del captcha (único, caduca en `expires_in` segundos).
- `image`: imagen PNG en data-URL lista para `<img src="...">`.
- `theme`: colores configurados para la tarjeta del widget (fondo, borde, texto y botón). El widget los aplica solo; si integras la API a mano, úsalos como quieras.

### Ejemplo (JavaScript)

```js
const res = await fetch('/api/captcha.php?key=mk_TU_CLAVE');
const data = await res.json();
if (data.success) {
  document.querySelector('#captcha').src = data.image;
}
```

---

## `POST /api/verify.php`

Verifica la respuesta del usuario.

### Cuerpo (JSON)

```json
{
  "key": "mk_TU_CLAVE",
  "token": "a1b2c3...",
  "answer": "ABCDE"
}
```

### Respuesta 200

```json
{
  "success": true,
  "passed_token": "eyJrIjoib...",
  "expires_in": 600
}
```

- `passed_token`: token firmado (HMAC-SHA256) que tu backend debe validar.
  Cada verificación consume el captcha: no se puede reutilizar.

### Respuesta 422

```json
{ "success": false, "error": "La respuesta no es correcta." }
```

### Motivos de fallo (auditoría, desde v1.5)

Cada intento queda registrado en el panel con un motivo (`reason`):

| Motivo | Significado |
|---|---|
| `correcto` | Verificación OK |
| `respuesta_incorrecta` | El hash no coincide |
| `captcha_caducado` | El token superó `token_ttl` |
| `captcha_ya_usado` | Token ya consumido (doble submit, replay) |
| `token_desconocido` | El token no existe o es de otra clave |
| `limite_intentos` | Bloqueo 429 por intentos fallidos repetidos |
| `datos_incompletos` | Faltaba `token` o `answer` en la petición |

El bloqueo 429 se registra como `limite_intentos` y **no** alimenta el contador
de rate-limit (evita que el propio bloqueo se perpetúe).

---

## `POST /api/validate.php`

Valida un `passed_token`. Pensado para llamadas **server-to-server**.

### Cuerpo (JSON)

```json
{
  "key": "mk_TU_CLAVE",
  "passed_token": "eyJrIjoib..."
}
```

### Respuesta 200

```json
{
  "success": true,
  "valid": true
}
```

Si `valid` es `false`, el token es incorrecto, no pertenece a esa clave o ha caducado.

> Alternativa: valida el `passed_token` **en local** con el secreto de la clave usando
> el SDK PHP, sin llamar a este endpoint.

---

## `GET /api/widget.js`

Script embebible que añade el widget de captcha a cualquier página. No requiere parámetros.

Incluye automáticamente `/assets/css/widget.css`.

---

## Firma del `passed_token`

Formato: `base64url(payload) + "." + base64url(firma)`

Payload (JSON):

```json
{
  "k": "mk_TU_CLAVE",
  "i": 1,
  "t": 1730000000,
  "e": 1730000600,
  "n": "9f8a..."
}
```

| Campo | Descripción |
|---|---|
| `k` | Clave pública emisora |
| `i` | ID interno de la clave |
| `t` | Timestamp de emisión |
| `e` | Expiración (unix) |
| `n` | Nonce aleatorio |

Firma: `HMAC-SHA256(payload, secreto_de_la_clave)` en binario, codificado base64url.

---

## Rate limiting

| Acción | Límite por IP |
|---|---|
| Generación | 30/min por clave |
| Fallos de verificación | 10/min |

Superarlo devuelve `429`. Los límites se pueden ajustar editando los valores por
defecto en `src/TokenRepository.php`.

---

## Ejemplo completo en PHP con cURL

```php
function micaptcha_verify(string $baseUrl, string $key, string $token, string $answer): bool
{
    $ch = curl_init(rtrim($baseUrl, '/') . '/api/verify.php');
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_POST => true,
        CURLOPT_HTTPHEADER => ['Content-Type: application/json'],
        CURLOPT_POSTFIELDS => json_encode([
            'key' => $key,
            'token' => $token,
            'answer' => $answer,
        ]),
        CURLOPT_TIMEOUT => 10,
    ]);
    $body = curl_exec($ch);
    curl_close($ch);

    $data = json_decode((string) $body, true);
    return is_array($data) && ($data['success'] ?? false) === true;
}
```

Para validar el resultado en el servidor receptor usa el SDK (`docs/INTEGRACION.md`).
