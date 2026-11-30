# Espectrómetro USB4000 — control por WebUSB

Página para operar un Ocean Optics USB4000 desde Chrome (Mac, Windows, Linux o tablet Android), sin drivers ni instalación.

## Publicar en GitHub Pages
1. En github.com, crea un repositorio público (por ejemplo `espectrometro`).
2. *Add file → Upload files* y sube los 6 archivos de esta carpeta.
3. *Settings → Pages → Build and deployment → Source: Deploy from a branch*, rama `main`, carpeta `/ (root)` → *Save*.
4. En 1–2 minutos queda en `https://<tu-usuario>.github.io/espectrometro/`.

## Usar en una tablet Android
- Abre la dirección en **Chrome** (Samsung Internet no tiene WebUSB).
- Conecta el USB4000 con un cable/adaptador **OTG** (USB‑C a mini‑USB).
- Acepta el aviso de Android que pide acceso al dispositivo USB y luego elige el equipo en la página.
- Menú ⋮ → *Agregar a pantalla principal*: queda como app y funciona sin internet tras la primera visita.

## Archivos
- `index.html` — la aplicación completa
- `sw.js` — guarda la página para uso sin conexión
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` — instalación como app
