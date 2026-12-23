# Instalación de Mi Captcha

## 1. Requisitos

| Requisito | Mínimo | Comprobación |
|---|---|---|
| PHP | 8.1 | `php -v` |
| Extensión pdo_mysql | — | `php -m` |
| Extensión GD | — | `php -m` |
| MySQL | 5.7+ / 8.x | `mysql --version` o phpMyAdmin |

En WAMP, comprueba que la extensión **gd** esté activada (icono verde de WAMP →
PHP → Extensiones → `php_gd`).

## 2. Copiar el proyecto

Copia la carpeta `micaptcha` dentro de la raíz de tu servidor web:

- **WAMP**: `C:\wamp64\www\micaptcha`
- **XAMPP**: `C:\xampp\htdocs\micaptcha`
- **LAMP**: `/var/www/html/micaptcha`

## 3. Ejecutar el instalador

Abre en el navegador:

```
http://localhost/micaptcha/install.php
```

El asistente:

1. Comprueba los requisitos de PHP.
2. Crea la base de datos (si no existe) y las tablas con prefijo `mic_`.
3. Crea tu usuario del panel.
4. Escribe `config/config.php` y el archivo de bloqueo `config/install.lock`.

Rellena:

- **Datos MySQL**: normalmente `127.0.0.1`, puerto `3306`, usuario `root`, y el nombre
  de la BD (ej. `micaptcha`).
- **URL base**: la URL donde se sirve `public/` (ej. `http://localhost/micaptcha/public`).
  Déjala vacía para autodetectarla.
- **Usuario y contraseña del panel**: mínimo 8 caracteres de contraseña.

## 4. Acceder al panel

```
http://localhost/micaptcha/public/panel/login.php
```

Tras entrar:

1. **Claves API** → crea una clave para tu web o proyecto.
2. Copia la **clave pública** y el **secreto** (el secreto solo se muestra una vez).
3. **Dominios** (opcional) → restringe la clave a tus dominios.
4. **Ajustes** → personaliza longitud, dificultad y colores con vista previa en vivo.

## 5. Captcha en el login del panel

El login del panel incluye por defecto el propio captcha de Mi Captcha, usando una
clave interna `_panel_login` que se crea sola y no aparece en el listado de claves
(no se puede editar ni borrar desde el panel).

Para desactivarlo, edita `config/config.php`:

```php
'login_captcha' => false,
```

Su apariencia (longitud, dificultad, colores, marca de agua) se configura en
**Captcha del login** en el menú del panel.

### Fuentes TTF en servidores Linux

Si los captchas se ven poco nítidos en producción, instala una fuente TTF en el
servidor (ej. `fonts-dejavu`) o copia un `.ttf` a `public/assets/fonts/`.
También puedes fijar la ruta en `config.php` con `'captcha_font' => '/ruta/font.ttf'`.

## 6. Contraseña del panel y caducidad

- Entra en **Mi cuenta** (barra lateral) para cambiar tu contraseña.
- Por defecto la contraseña caduca cada **90 días** (`password_max_days` en
  `config/config.php`). Al caducar, el panel obliga a cambiarla antes de continuar.
- Pon `'password_max_days' => 0` para desactivar la caducidad.

## 7. Dominios: catálogo, asignación y lista negra

Hay dos secciones independientes en el menú:

- **Catálogo de dominios**: crea y gestiona los dominios del sistema como entidades
  propias. Eliminar un dominio del catálogo lo quita también de todas las claves.
- **Lista negra**: dominios bloqueados para todas las claves. El captcha no se
  genera ni verifica desde ellos.

**Asignación a claves**: se hace en **Claves API → Ajustes → Dominios de esa clave**.
Puedes elegir un dominio del catálogo (botón "Existente…") o escribir uno nuevo
(se crea en el catálogo y se asigna). Si una clave no tiene dominios asignados,
puede usarse en cualquier web (salvo dominios de la lista negra).

## 8. Documentación integrada

El panel incluye **Documentación** con pestañas: Resumen, Instalación, Integración y
API REST, generadas desde los archivos Markdown del proyecto.

## 9. Virtual host (recomendado en producción)

Para servir Mi Captcha en su propio dominio, apunta el VirtualHost directamente a
`public/`:

```apache
<VirtualHost *:80>
    ServerName captcha.tudominio.com
    DocumentRoot "C:/wamp64/www/micaptcha/public"
    <Directory "C:/wamp64/www/micaptcha/public">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Así `src/`, `config/`, `database/` y `sdk/` quedan fuera del alcance web.

Si prefieres acceder por subcarpeta (`http://localhost/micaptcha/`), los `.htaccess`
incluidos ya bloquean las carpetas sensibles.

## 10. HTTPS en producción

Sirve siempre la API por HTTPS. El widget usa la URL del `<script src>`, así que basta
con incluirlo con `https://`.

## 11. Actualizar una instalación existente

Copia los archivos nuevos sobre los antiguos (sin borrar `config/config.php` ni
`config/install.lock`) y comprueba `app_version` en `config/config.php`.

**Más fácil**: entra al panel. Si la BD no coincide con el código, el Dashboard
muestra la tarjeta «Base de datos desactualizada» con un botón que aplica los
cambios automáticamente: columnas nuevas **y** `app_version` en `config/config.php`
(queda registrado en Actividad como `db.migrate`).

**Si el login del panel no funciona tras actualizar** (el captcha muestra «El
servidor del captcha devolvió una respuesta no válida»), es un bloqueo circular:
el captcha necesita las columnas nuevas que aún no se han creado. Rompe el bloqueo
abriendo `install.php` directamente en el navegador: detecta las migraciones
pendientes y ofrece un formulario «Aplicar actualización de la base de datos»
pidiendo tu usuario y contraseña del panel (no necesita el captcha). Aplicada la
actualización, vuelve al panel y entrarás con normalidad.

Opción manual (equivalente para la 1.2):

```sql
ALTER TABLE `mic_api_keys`
  ADD COLUMN `card_bg` CHAR(7) NOT NULL DEFAULT '#243d54',
  ADD COLUMN `card_border` CHAR(7) NOT NULL DEFAULT '#596f62',
  ADD COLUMN `card_text` CHAR(7) NOT NULL DEFAULT '#e8eef2',
  ADD COLUMN `card_accent` CHAR(7) NOT NULL DEFAULT '#7ea16b';
```

Las instalaciones nuevas no necesitan nada: `database/schema.sql` ya las incluye.

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| "Extensión GD" marcada como ausente | GD deshabilitada en PHP | Actívala en `php.ini` (`extension=gd`) y reinicia Apache |
| Imagen del captcha sale en blanco | GD sin soporte TTF | Instala fuentes o el captcha usará fuente interna |
| Error 401 "Clave API no válida" | Clave incorrecta o desactivada | Revisa la clave en el panel |
| "Origen no permitido" | Dominio añadido a la clave | Añade tu dominio en **Dominios** o vacía la lista |
| Panel en blanco | Error de PHP | Revisa el log de errores de Apache/WAMP |
| Captcha del login: "respuesta no válida" tras actualizar | BD desactualizada (bloqueo circular) | Abre `install.php` y aplica la actualización con tu usuario y contraseña del panel |
| Instalador dice "ya se completó" | Existe `config/install.lock` | Borra `config/install.lock` y `config/config.php` para reinstalar |

## Desinstalar

1. Borra la base de datos `micaptcha` (o las tablas `mic_*`).
2. Borra la carpeta del proyecto.
