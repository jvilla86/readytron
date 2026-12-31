# Readytron

Bitácora personal en formato PWA (Progressive Web App) para registrar películas, series, documentales y libros con fecha, nota y anotaciones críticas. Diseñada para desplegarse como sitio estático en **GitHub Pages** y funcionar sin conexión.

## Características

* **Registro cultural:** Guarda películas, series, documentales y libros con fecha, valoración y reseña/anotación.
* **PWA instalable:** Incluye `manifest.webmanifest`, service worker (`sw.js`) y conjuntos de iconos adaptativos (`any` y `maskable`).
* **Soporte offline:** Cachea los recursos principales en la primera carga para consultar la bitácora sin conexión.
* **Identidad visual sólida:** Iconos PNG en RGB (`#0e1017` de fondo, `#4349e6` como color de tema) para evitar artefactos de transparencia en visores o pantallas de inicio.

## Estructura del proyecto

```text
.
├── index.html                  # Aplicación web principal (20.7 KB)
├── manifest.webmanifest        # Metadatos PWA e iconos
├── sw.js                       # Service worker con caché readytron-v1
├── logo-r.png                  # Logotipo principal (512×512)
└── icons/
    ├── icon-192.png            # Icono PWA (192×192)
    ├── icon-512.png            # Icono PWA (512×512)
    └── icon-512-maskable.png   # Icono adaptativo con margen seguro (512×512)
```

## Instalar app en android o iOS
1. Abre desde Chrome la url https://jvilla86.github.io/readytron
2. Ve a opciones en tu navegador y selecciona instalar.

## Despliegue en GitHub Pages

1. Sube el contenido del ZIP (`readytron-github-pages-fixed.zip`) a la rama principal de tu repositorio (por ejemplo, `main`).
2. En GitHub, ve a **Settings → Pages**.
3. Selecciona la rama y carpeta raíz (`/ (root)`) y guarda.
4. Tras unos minutos, la app estará disponible en `https://<usuario>.github.io/<repositorio>/`.

## Desarrollo y pruebas en local

Como el service worker requiere un contexto seguro (`http://localhost` o `https://`), sirve la carpeta con un servidor estático:

```bash
python3 -m http.server 8080
```

Después abre `http://localhost:8080/` en el navegador.

## Notas de mantenimiento

* **Actualizar caché:** Al modificar `index.html`, estilos o iconos, incrementa `CACHE_NAME` en `sw.js` (por ejemplo, de `readytron-v1` a `readytron-v2`) para forzar la renovación de activos.
* **Iconos:** Si sustituyes los PNG, mantén las rutas relativas (`./logo-r.png`, `./icons/icon-192.png`, `./icons/icon-512.png`, `./icons/icon-512-maskable.png`) alineadas con `manifest.webmanifest` y `sw.js`.
