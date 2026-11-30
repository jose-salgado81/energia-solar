# Energía Solar

Landing page estática para promover paneles solares. No requiere dependencias ni proceso de compilación.

## Publicar en Cloudflare Pages

1. Importa el repositorio `jose-salgado81/energia-solar` en Cloudflare Pages.
2. Selecciona **None** como framework preset.
3. Deja vacío el comando de compilación y usa `.` como directorio de salida.
4. Guarda y despliega.

La página de entrada es `index.html`; `products.html` enlaza a tres páginas individuales (`producto-panel.html`, `producto-hogar.html` y `producto-negocio.html`). `about.html` presenta la distribuidora y al fabricante Tonalli, y `envios.html` describe envíos y garantía.

Los botones **Buy now** llevan al checkout de demostración en `checkout.html`; no abren WhatsApp ni procesan pagos. Para aceptar compras reales, confirma precios y disponibilidad y conecta una pasarela de pago antes de publicar la tienda como funcional.
