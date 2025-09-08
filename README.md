# Red Vecinal Digital Puebla – Sitio para GitHub Pages

Este repositorio contiene un sitio estático listo para publicar en **GitHub Pages**.

## Cómo usar
1. Edita `index.html` y en la parte superior cambia los valores de `CONFIG`:
   ```js
   const CONFIG = {
     siteTitle: "Red Vecinal Digital Puebla",
     subtitle: "Reporte y seguimiento comunitario de incidentes",
     formsURL: "https://TU_FORM_LINK",      // pega tu Google Forms
     whatsappURL: "https://chat.whatsapp.com/TU_ENLACE", // opcional
     youtubeID: "VIDEO_ID",                  // solo el ID de YouTube
     contactEmail: "tu-correo@ejemplo.com"
   };
   ```
2. (Opcional) Reemplaza `assets/gantt.png` por tu imagen real del Gantt.
3. Sube todo a un repositorio público en GitHub.
4. Activa **GitHub Pages**: Settings → Pages → Source: `main` / root → Save.
5. Abre la URL que te indique (ej.: `https://TU_USUARIO.github.io/NOMBRE_REPO/`).

## Botones
- **Inicio**: ancla al principio de la página.
- **Reportar incidente**: si `formsURL` está definido, abre el formulario en una pestaña nueva; y además lo incrusta en la sección “Formulario”.
- **Unirte a WhatsApp**: aparece solo si defines `whatsappURL`.

## Estructura
```
/
  index.html
  /assets
    banner.png
    favicon.png
    gantt.png
```

¡Éxitos con la publicación!
