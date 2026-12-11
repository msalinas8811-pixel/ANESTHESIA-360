# ANESTHESIA 360

App web instalable (PWA) para anestesiólogos y CRNAs: agenda de casos, ficha preanestésica con alertas automáticas, calculadoras para niños y adultos, y cronómetro con unidades de facturación. Interfaz en inglés y español.

## Archivos
- `index.html`: toda la app (HTML, CSS y JS en un archivo)
- `manifest.webmanifest`: nombre, colores e íconos para instalarla
- `sw.js`: service worker, para que funcione sin internet
- `icons/`: íconos 192, 512, maskable y Apple

## Publicar en GitHub Pages
1. Crea un repositorio nuevo (por ejemplo `anesthesia360`) y sube todos estos archivos a la raíz.
2. Ve a Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
3. Abre `https://TU-USUARIO.github.io/anesthesia360/` en el teléfono y elige "Instalar app" / "Agregar a pantalla de inicio".

## Probar en tu computadora
El service worker solo funciona con `https://` o `localhost`:
```
python3 -m http.server 8080
```
y abre http://localhost:8080

## Publicar una nueva versión
Cuando cambies archivos, sube el número de `CACHE` en `sw.js` (`a360-v1` → `a360-v2`) para que los teléfonos reciban la actualización.

## Para la Play Store
Empaqueta la URL de GitHub Pages como TWA con PWABuilder (pwabuilder.com) o Bubblewrap. Necesitarás el archivo `.well-known/assetlinks.json` que esas herramientas generan.

## Importante antes de usarla con pacientes
- Los datos se guardan solo en el navegador del teléfono (localStorage). No hay nube ni respaldo.
- Para datos de pacientes reales en EE.UU. hace falta un backend que cumpla HIPAA (hosting con BAA y cifrado).
- Las dosis de anestésicos locales y los factores de volumen sanguíneo son valores comunes de ejemplo: el grupo médico debe verificarlos en Ajustes.
- Los datos que trae son de ejemplo; "Restaurar datos de ejemplo" en Ajustes los vuelve a cargar.
