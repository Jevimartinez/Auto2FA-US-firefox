# Auto2FA-US-firefox

**Auto2FA-US-firefox** es una extensión para **Firefox** que autocompleta el segundo factor de autenticación (TOTP) en la página de login multifactor de la Universidad de Sevilla, evitando tener que teclear el código manualmente cada vez.

***
**Nota:** Puedes acceder a la versión original de esta extensión para Chrome aquí: [Auto2FA-US-chrome](https://github.com/Jevimartinez/Auto2FA-US-chrome).
***

---

## Características

- **Genera automáticamente** el código TOTP (sha1, 6 dígitos, 30s).
- **Detecta** y **Rellena** automáticamente el campo de 2FA en la página de login de la US.
- **Hace click** en el botón de `Aceptar`, enviando el formulario.
- **Almacena** el secret en el almacenamiento local del navegador para que no tengas que introducirlo de nuevo en el futuro.

## Instalación del Add-on

### Opción 1: (Fácil) Instalación desde Firefox Add-ons

1. Visita [la página de Auto2FA-US en el Mozilla Add-ons Store](https://addons.mozilla.org/es-ES/firefox/addon/auto2fa-us/).
2. Haz click en **"Añadir a Firefox"**.
3. Confirma la instalación cuando te lo solicite el navegador.
4. La extensión aparecerá instalada automáticamente en tu navegador.

### Opción 2: (Complicada) Instalación manual en modo desarrollador

1. **Clonar** este repositorio o descargar los archivos en tu equipo.
2. Ve a `about:debugging#/runtime/this-firefox` en Firefox (o escribe `about:debugging` y haz click en "Este Firefox").
3. Haz click en **"Cargar complemento temporal..."**.
4. Selecciona el archivo **`manifest.json`** que se encuentra dentro de la carpeta del proyecto.
5. La extensión aparecerá listada con el nombre **Auto2FA-US-firefox**.

---

## Configuración del Secret

Para que la extensión pueda generar tu TOTP, necesita el **secret (en Base32)** asociado a tu usuario de la Universidad de Sevilla.

1. **Obtener el secret desde [2FA.US.ES](https://2fa.us.es/)**
    - Inicia sesión y ve a la sección **"Gestionar"**.
    - Pulsa en **"Añadir nuevo dispositivo"**.
    - Localiza y pulsa la opción para **"Mostrar"**, y luego, **"Mostrar parámetros de configuración"**. 
    - Verás tu **secret en Base32** (junto con un QR). 
    - **Copia** el secret.

2. **Introducir el secret en la extensión**
    - En Firefox, haz **click** sobre el icono de la extensión **Auto2FA-US-firefox**.
    - En la ventana (popup) que se abre, pega tu **secret** en el campo de texto y pulsa **"Guardar"**.

Eso es todo, a partir de ahora, cuando inicies sesión en cualquier página de la US, tu segundo factor de autentificación se rellenará solo.

---

## Configuración extra

- Haz **click** sobre el **icono de configuración** de la extensión **Auto2FA-US-firefox**.
- Selecciona **"Gestionar Extensión"**.
- Haz **click** en los 3 puntitos, y dale a **Opciones**.
- En la página de opciones, podrás acceder a tu **secret** y cambiar opciones de configuración como el **autocompletado** del código.

## Funcionamiento

1. Cuando accedas a la **página de login** multifactor de la US, la extensión:
    - **Detectará** si existe el campo `#input2factor`.
    - **Generará** el código TOTP con la librería [otplib](https://github.com/yeojz/otplib).
    - **Rellenará** el campo y **hará click** automáticamente en el botón de `Aceptar`.

2. Si el código es correcto, continuarás con el login normalmente. 
3. Si el código es rechazado, la extensión **no** reintentará indefinidamente (evitando bucles).

---

## Riesgos y Advertencias

1. **Auto2FA y la seguridad** - Con **Auto2FA-US-firefox**, tu **doble factor** se vuelve más automático. 
    - Esto **reduce** la seguridad inherente al 2FA (pues no necesitas tu móvil o app externa para generar el código). 
    - Si alguien obtiene acceso a tu sesión de Firefox o a tu ordenador, podrá autenticarse sin necesitar tu móvil.

2. **Almacenamiento del secret** - El secret se guarda de forma segura en el **almacenamiento local del navegador**. 
    - Cualquiera con acceso a tu perfil de Firefox (en el mismo equipo) podría extraer el secret. 
    - Se recomienda **no** usar esta extensión en equipos públicos o no confiables.

**Auto2FA-US-firefox** es una herramienta práctica para agilizar el login multifactor en la US, pero conlleva la responsabilidad de mantener tu navegador y tu equipo **bien protegidos**, pues el segundo factor ya no requerirá intervención manual.

---
**Licencia**: [MIT](./LICENSE)