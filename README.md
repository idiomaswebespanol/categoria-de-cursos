# Idiomas Web · Categoría de cursos

Página móvil (un solo archivo, sin dependencias externas) con cursos de español y francés de Jonathan Mendoza.
Dirección final: https://idiomaswebespanol.github.io/categoria-de-cursos/

## Publicar en GitHub Pages
1. Sube `index.html`, `og.jpg` y este `README.md` a la raíz del repositorio `idiomaswebespanol/categoria-de-cursos`.
2. Settings → Pages → "Deploy from a branch" → rama `main`, carpeta `/ (root)` → Save.
3. Espera 1–2 minutos.

## Qué editar (todo está en `CONFIG`, al inicio del `<script>` de `index.html`)
- **Enlaces de Hotmart:** en `products`, cada curso (p1, p2, p3) tiene un enlace por idioma (`es` y `fr`).
  Reemplaza solo el texto que contiene `REEMPLAZAR` por el enlace real. Mientras lo contenga, el botón muestra "Próximamente".
- **Videos:** reemplaza `REEMPLAZAR_ID_VIDEO_n` por el ID de YouTube (lo que va después de `watch?v=`).
- **Precios:** se escriben en reales (`brl`) y se muestran en dólares: `brl ÷ brlPerUsd × markup`, redondeado.
  Actualiza `fx.brlPerUsd` cuando cambie la cotización. `markup: 1.5` = 50 % más. Para mostrar reales en un idioma: `showBRLin: ["pt"]`.
- **WhatsApp, correos y redes:** `whatsapp`, `emails` y `social`.
- Al abrir la página, la consola del navegador (F12) lista lo que falta por completar.

## Enlaces con parámetros
- `?src=instagram` → el mensaje de WhatsApp llega con `[instagram]`.
- `?lang=pt` → idioma de la página (`es`, `en`, `pt`, `fr`).
- `?curso=fr` → abre con francés seleccionado (`es` o `fr`; nunca los dos).
Se pueden combinar: `?lang=pt&curso=es&src=tiktok`

## LGPD (resumen, no es asesoría legal)
- El formulario exige consentimiento y abre WhatsApp con el mensaje; la página no guarda datos ni usa cookies de seguimiento.
- El aviso de privacidad está en el pie (4 idiomas). Revisa que cada frase sea cierta para tu caso y, si puedes, valídalo con un abogado.
- GitHub Pages puede registrar datos técnicos de acceso (como la IP); el aviso lo menciona.
