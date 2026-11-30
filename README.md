# Lector QR

App web instalable (PWA) para leer códigos QR con la cámara del móvil.

- Escaneo en vivo con la cámara trasera, o desde una foto
- Reconoce enlaces, redes wifi, teléfonos, correos, contactos y ubicaciones
- Historial de los últimos 50 códigos (guardado solo en el dispositivo)
- Funciona sin conexión una vez instalada
- Todo se procesa en el móvil: ninguna imagen sale del dispositivo

## Instalar en el móvil

Abre la web de GitHub Pages del repositorio en el móvil y:

- **Android (Chrome):** menú ⋮ → *Instalar app*
- **iPhone (Safari):** Compartir → *Añadir a pantalla de inicio*

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app |
| `jsQR.js` | Librería que decodifica los QR ([jsQR](https://github.com/cozmo/jsQR), licencia Apache 2.0) |
| `manifest.webmanifest` | Nombre, icono y colores de la app instalada |
| `sw.js` | Guarda la app para que funcione sin conexión |
| `icon-*.png`, `apple-touch-icon.png` | Iconos |

## Actualizar

Si cambias algún archivo, sube también una versión nueva de `sw.js` cambiando `lector-qr-v1` por `lector-qr-v2` (y así sucesivamente) para que los móviles descarguen la versión nueva.
