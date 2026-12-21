# Nexo

Sitio web de Nexo: una sola página estática (`index.html`), sin build ni dependencias.
Las tipografías se cargan desde Google Fonts.

## Ver en local

Abrir `index.html` en el navegador, o servirlo con cualquier servidor estático:

```
npx serve .
```

## Publicar

Es un sitio estático: sirve cualquier hosting (Netlify, Vercel, Cloudflare Pages, GitHub Pages, un VPS con Nginx).
No hay carpeta de build: el directorio a publicar es la raíz del repo y el archivo de entrada es `index.html`.

## Cosas a cambiar más adelante

- Email de contacto: hoy `corradi.gonzalo@gmail.com` (aparece en el formulario y en el pie de página).
- WhatsApp: número `5493541525751`, en los enlaces `https://wa.me/...` y en la variable `WA_NUMBER` del script del formulario.
"# nexo-web" 
