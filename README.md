# Espresso Lab

Aplicación web personal para registrar extracciones de espresso.

## Publicar gratis con GitHub Pages

1. Entra en https://github.com e inicia sesión.
2. Pulsa **New repository**.
3. Ponle como nombre `espresso-lab`.
4. Selecciona **Public** y crea el repositorio.
5. En el repositorio, pulsa **Add file → Upload files**.
6. Sube el contenido de esta carpeta, manteniendo esta estructura:
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - carpeta `icons` con `icon-192.png` e `icon-512.png`
7. Pulsa **Commit changes**.
8. Entra en **Settings → Pages**.
9. En **Build and deployment**, selecciona **Deploy from a branch**.
10. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
11. Espera un minuto o dos. GitHub mostrará una URL parecida a:
    `https://TUUSUARIO.github.io/espresso-lab/`

## Añadirla al iPhone

1. Abre esa URL en **Safari**.
2. Pulsa el botón **Compartir**.
3. Elige **Añadir a pantalla de inicio**.
4. Si aparece la opción, activa **Abrir como app web** y pulsa **Añadir**.

La app incluye manifest, iconos y service worker para poder instalarse y cargar su interfaz sin conexión después de la primera visita.

## Importante: tus datos

El historial sigue guardándose en el almacenamiento local del navegador (`localStorage`). No se sube a GitHub ni se sincroniza automáticamente entre dispositivos. Si borras los datos del navegador, puedes perder el historial. Usa **Crear copia de seguridad** en la pestaña Historial y guarda el JSON en un lugar seguro.

## Actualizar la app

Cuando cambies archivos, vuelve a subirlos al mismo repositorio y confirma los cambios. Si una versión anterior sigue apareciendo, cierra la app y vuelve a abrirla con conexión para que el service worker descargue la actualización.
