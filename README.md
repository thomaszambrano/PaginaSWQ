# Página de SWQ Solutions

Sitio estático de [swqsolutions.dev](https://swqsolutions.dev). HTML, CSS y JavaScript, sin paso de compilación.

- `public/`: la página (`index.html`, imágenes y tipografías).
- `wrangler.jsonc`: configuración para publicarla en Cloudflare Workers.

Para verla en tu computador, abre `public/index.html` en el navegador.

En Cloudflare: rama `main`, sin comando de compilación y comando de despliegue `npx wrangler deploy`.
