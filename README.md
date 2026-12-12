# ANESTHESIA 360

App web instalable (PWA) para anestesiólogos y CRNAs: agenda de casos, ficha preanestésica con alertas automáticas, calculadoras para niños y adultos, y cronómetro con unidades de facturación. Interfaz en inglés y español.

## Archivos
- `index.html`: toda la app (HTML, CSS y JS en un archivo)
- `manifest.webmanifest`: nombre, colores e íconos para instalarla
- `sw.js`: service worker, para que funcione sin internet
- `icon-192.png`, `icon-512.png`, `maskable-512.png` (Android), `apple-touch-icon.png` (iPhone)
- `logo.svg` y `logo-1024.png`: el logo en vector y en PNG para la tienda y redes

Todos los archivos van en la raíz del repositorio, sin carpetas, así se pueden subir arrastrándolos en GitHub.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo (por ejemplo `anesthesia360`) y sube todos estos archivos a la raíz.
2. Ve a Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
3. Abre `https://TU-USUARIO.github.io/anesthesia360/` en el teléfono y elige "Instalar app" / "Agregar a pantalla de inicio".

## Instalar en el teléfono
La app trae un botón **Instalar** arriba con estos pasos en inglés y español.

**iPhone (Safari)**
1. Abre el enlace de la app en Safari.
2. Toca el botón Compartir (cuadro con flecha hacia arriba).
3. Toca "Agregar a inicio" y luego "Agregar".

**Android (Chrome)**
1. Abre el enlace de la app en Chrome.
2. Toca "Instalar app" si aparece, o el botón "Instalar ahora" dentro de la app.
3. Si no aparece: menú ⋮ → "Instalar app" o "Agregar a la pantalla principal" → "Instalar".

## Probar en tu computadora
El service worker solo funciona con `https://` o `localhost`:
```
python3 -m http.server 8080
```
y abre http://localhost:8080

## Publicar una nueva versión
Cuando cambies archivos, sube el número de `CACHE` en `sw.js` (ahora `a360-v4` → `a360-v5`) para que los teléfonos reciban la actualización.

## Para la Play Store
Empaqueta la URL de GitHub Pages como TWA con PWABuilder (pwabuilder.com) o Bubblewrap. Necesitarás el archivo `.well-known/assetlinks.json` que esas herramientas generan.

## Importante antes de usarla con pacientes
- Los datos se guardan solo en el navegador del teléfono (localStorage). No hay nube ni respaldo.
- Para datos de pacientes reales en EE.UU. hace falta un backend que cumpla HIPAA (hosting con BAA y cifrado).
- Las dosis de anestésicos locales y los factores de volumen sanguíneo son valores comunes de ejemplo: el grupo médico debe verificarlos en Ajustes.
- Los datos que trae son de ejemplo; "Restaurar datos de ejemplo" en Ajustes los vuelve a cargar.
