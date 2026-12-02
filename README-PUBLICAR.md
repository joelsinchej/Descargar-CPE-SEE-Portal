# Publicar ayuda y privacidad con GitHub Pages

Esta carpeta contiene una web estática con tres páginas: portada, política de privacidad y tutorial de uso. No requiere build, JavaScript ni dependencias.

## Antes de publicar

1. En `privacidad.html`, reemplaza `[COMPLETAR NOMBRE LEGAL O IDENTIFICABLE DEL DESARROLLADOR]` y `[COMPLETAR CORREO DE SOPORTE]` por datos reales.
2. En `index.html`, reemplaza `[COMPLETAR NOMBRE]` en el pie.
3. Confirma que la política refleja el código que vas a publicar. La versión y las prácticas de datos deben coincidir con las declaraciones de Chrome Web Store.

## Activar GitHub Pages

1. En el repositorio de la extensión, crea una carpeta `docs` en la rama `main` (o usa la carpeta `docs` que ya exista).
2. Copia a `docs` los archivos `index.html`, `privacidad.html`, `tutorial.html` y `styles.css` de esta carpeta.
3. Sube y confirma esos cambios en GitHub.
4. En el repositorio, abre **Settings → Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/docs`, y pulsa **Save**.
6. Espera a que GitHub Pages publique el sitio. Comprueba que la portada, privacidad y tutorial abran sin iniciar sesión.

Para un repositorio llamado `mi-extension`, la dirección suele ser `https://TU-USUARIO.github.io/mi-extension/`. La política quedaría en `https://TU-USUARIO.github.io/mi-extension/privacidad.html` y el tutorial en `https://TU-USUARIO.github.io/mi-extension/tutorial.html`.

En Chrome Web Store, pega la dirección `.../privacidad.html` en el campo específico **Política de privacidad**. El campo de sitio web/URL oficial es diferente y puede quedar vacío si no tienes un dominio propio verificado.

## Contenido

- `index.html`: portada y navegación.
- `privacidad.html`: datos tratados, finalidad, almacenamiento, transferencias, eliminación y uso limitado.
- `tutorial.html`: creación de clave maestra, configuración, acceso SUNAT, descargas, cierre de sesión y copias.
- `styles.css`: estilo adaptable a teléfonos y computadoras.
