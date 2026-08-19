# P76 V1.3 — build limpia

PWA offline para seguimiento personal de alimentación, ansiedad, sueño, peso y hábitos.

## Publicar en GitHub Pages
1. Subir los cinco archivos de esta carpeta a la raíz del repositorio.
2. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
3. Esperar a que GitHub Pages publique la nueva versión.

## Importante
Esta versión usa un service worker con caché `p76-clean-v1-3` y prioriza la red para los archivos de la aplicación, evitando que una actualización de GitHub quede atrapada detrás de una versión vieja.

El registro de peso acepta tanto `80,5` como `80.5`.

Los datos se guardan localmente y pueden exportarse mediante el backup de P76.
