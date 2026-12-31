# Readytron

Bitácora personal en el navegador para registrar **películas, series, documentales y libros** con fecha, nota (0–10), breve crítica y anotaciones críticas.

## Características
- Alta rápida y tarjetas desplegables (acordeón) con autoguardado.
- Filtros por tipo, umbral de nota para resaltar, ordenación y búsqueda por texto.
- Accesos directos de consulta (FilmAffinity, IMDb y JustWatch; Goodreads, Open Library y Casa del Libro para libros).
- Soporte PWA / caché offline mediante `sw.js`.
- Copias de seguridad en JSON desde **Crear Backup** y **Cargar Backup**.

## Privacidad y datos
Todo se almacena localmente en `localStorage`. No hay servidor ni sincronización en la nube, por lo que conviene hacer backups periódicos si cambias de navegador o limpias datos del sitio.

## Despliegue en GitHub Pages
1. Sube los archivos a la raíz del repositorio.
2. En **Settings → Pages**, selecciona la rama y carpeta correspondientes (`/`).

## Estructura
- `index.html` — Aplicación completa (UI, estilos y lógica).
- `manifest.webmanifest` — Metadatos de PWA.
- `sw.js` — Service Worker para caché offline.
- `logo-r.png` e `icons/` — Identidad visual e iconos.
- `LICENSE` — Licencia del proyecto.

## Instalar en smartphones (PWA)

Puedes usar Readytron como una app en el móvil (con icono propio y caché offline):

- **Android (Chrome / Edge / Brave):**
  1. Abre la URL de Readytron en GitHub Pages.
  2. Toca el menú de tres puntos (`⋮`) y elige **Instalar aplicación** o **Añadir a pantalla de inicio**.
- **iPhone / iPad (Safari):**
  1. Abre la URL de Readytron en Safari.
  2. Toca el botón **Compartir** y selecciona **Añadir a pantalla de inicio**.

> Nota: los datos se guardan en `localStorage` dentro de cada navegador/instalación, así que si quieres pasar tu bitácora del PC al móvil (o viceversa), usa **Crear Backup** y **Cargar Backup**.


## Licencia
Distribuido bajo licencia **MIT**. Consulta el archivo [LICENSE](./LICENSE).
